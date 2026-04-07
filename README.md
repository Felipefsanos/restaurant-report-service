# Report Service

Serviço analítico do sistema. Consome eventos do RabbitMQ para construir agregações de vendas em background, e expõe endpoints REST para o painel admin consultar relatórios, métricas e exportar dados.

---

## Responsabilidades

- Consumir eventos de pedido e pagamento para popular o banco analítico
- Expor endpoints de relatórios para o painel admin
- Calcular métricas: faturamento, ticket médio, itens mais vendidos, horários de pico
- Exportar relatórios em CSV e PDF
- Suportar filtros por período, categoria e item

---

## Stack

| Item | Tecnologia |
|------|------------|
| Framework | ASP.NET Core Minimal API (.NET 10) |
| Padrão | CQRS com MediatR |
| Banco | PostgreSQL (`report_db`) — esquema analítico (desnormalizado) |
| ORM | Dapper (queries analíticas complexas) + EF Core (writes) |
| Mensageria | RabbitMQ + MassTransit |
| Exportação | QuestPDF (PDF) / CsvHelper (CSV) |

> **Dapper** é usado nas queries analíticas por ser mais performático para SELECTs complexos com múltiplos JOINs e agregações.

---

## Endpoints

```mermaid
graph LR
    subgraph SALES["Vendas"]
        S1["GET /reports/sales\nRelatório de vendas por período"]
        S2["GET /reports/sales/daily\nAgregação diária"]
        S3["GET /reports/sales/hourly\nDistribuição por hora do dia"]
    end

    subgraph ITEMS["Itens"]
        I1["GET /reports/items/top\nItens mais vendidos"]
        I2["GET /reports/items/revenue\nFaturamento por item"]
        I3["GET /reports/categories/performance\nDesempenho por categoria"]
    end

    subgraph FINANCE["Financeiro"]
        F1["GET /reports/revenue\nFaturamento total por período"]
        F2["GET /reports/revenue/average-ticket\nTicket médio"]
        F3["GET /reports/payments/methods\nDistribuição por método de pagamento"]
    end

    subgraph EXPORT["Exportação"]
        E1["GET /reports/export?format=csv\nExporta dados em CSV"]
        E2["GET /reports/export?format=pdf\nExporta relatório em PDF"]
    end
```

### Tabela de Endpoints

| Método | Rota | Auth | Query Params | Descrição |
|--------|------|------|-------------|-----------|
| `GET` | `/reports/sales` | Admin | `from`, `to` | Total de pedidos, faturamento e ticket médio no período |
| `GET` | `/reports/sales/daily` | Admin | `from`, `to` | Vendas agrupadas por dia |
| `GET` | `/reports/sales/hourly` | Admin | `date` | Distribuição de pedidos por hora (identifica picos) |
| `GET` | `/reports/items/top` | Admin | `from`, `to`, `limit` | Itens mais vendidos em quantidade |
| `GET` | `/reports/items/revenue` | Admin | `from`, `to` | Faturamento por item individual |
| `GET` | `/reports/categories/performance` | Admin | `from`, `to` | Desempenho por categoria do cardápio |
| `GET` | `/reports/revenue` | Admin | `from`, `to` | Faturamento total bruto e líquido |
| `GET` | `/reports/revenue/average-ticket` | Admin | `from`, `to` | Ticket médio por pedido |
| `GET` | `/reports/payments/methods` | Admin | `from`, `to` | Distribuição por método (pix, cartão, dinheiro) |
| `GET` | `/reports/export` | Admin | `from`, `to`, `format` | Exporta relatório completo em CSV ou PDF |

---

## Fluxo de Ingestão de Eventos

```mermaid
sequenceDiagram
    participant MQ as RabbitMQ
    participant Consumer as Event Consumer
    participant DB as report_db

    Note over MQ,DB: Ingestão assíncrona — não bloqueia o fluxo principal

    MQ->>Consumer: order.created { orderId, items, createdAt }
    Consumer->>DB: INSERT sales_fact { orderId, itemId, quantity, unit_price, date }

    MQ->>Consumer: order.status_changed { orderId, status: "DELIVERED" }
    Consumer->>DB: UPDATE sales_fact SET delivered_at = now()

    MQ->>Consumer: payment.processed { orderId, amount, method, paidAt }
    Consumer->>DB: UPDATE sales_fact SET payment_amount, payment_method, paid_at
    Consumer->>DB: UPDATE daily_summary (upsert) — incrementa totais do dia
```

---

## Fluxo de Consulta de Relatório

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Report as Report Service
    participant DB as report_db

    Admin->>GW: GET /reports/sales?from=2026-04-01&to=2026-04-06
    GW->>Report: GetSalesReportQuery { from, to }
    Report->>DB: SELECT SUM(amount), COUNT(orders), AVG(amount)\nFROM sales_fact\nWHERE paid_at BETWEEN :from AND :to
    DB-->>Report: { totalRevenue, orderCount, avgTicket }
    Report-->>GW: 200 OK { totalRevenue, orderCount, avgTicket, breakdown: [...] }
    GW-->>Admin: Dados para o dashboard
```

---

## Fluxo de Exportação

```mermaid
sequenceDiagram
    actor Admin
    participant GW as API Gateway
    participant Report as Report Service
    participant DB as report_db

    Admin->>GW: GET /reports/export?from=2026-04-01&to=2026-04-06&format=pdf
    GW->>Report: ExportReportQuery { from, to, format: PDF }
    Report->>DB: Queries analíticas completas
    DB-->>Report: Conjunto de dados
    Report->>Report: Gera PDF com QuestPDF\n(sumário + gráficos + tabelas)
    Report-->>GW: 200 OK application/pdf (stream)
    GW-->>Admin: Download do arquivo
```

---

## Modelo de Dados (Esquema Analítico)

```mermaid
erDiagram
    SALES_FACT {
        uuid id PK
        uuid order_id
        uuid menu_item_id
        string item_name
        string category_name
        int quantity
        decimal unit_price
        decimal total_price
        string payment_method
        timestamp ordered_at
        timestamp delivered_at
        timestamp paid_at
    }

    DAILY_SUMMARY {
        date summary_date PK
        int total_orders
        decimal total_revenue
        decimal avg_ticket
        int total_items_sold
        timestamp updated_at
    }

    HOURLY_DISTRIBUTION {
        date summary_date PK
        int hour PK
        int order_count
        decimal revenue
    }
```

> O esquema analítico é **desnormalizado propositalmente** — dados como `item_name` e `category_name` são copiados no momento do evento para garantir relatórios históricos corretos mesmo que o cardápio mude.

---

## Eventos Consumidos

| Evento | Ação |
|--------|------|
| `order.created` | Cria registros em `sales_fact` para cada item do pedido |
| `order.status_changed` (→ DELIVERED) | Atualiza `delivered_at` na `sales_fact` |
| `order.cancelled` | Marca registros como cancelados (`is_cancelled = true`) |
| `payment.processed` | Atualiza `payment_method`, `paid_at` e atualiza `daily_summary` |

---

## Exemplo de Resposta — GET /reports/sales

```json
{
  "period": { "from": "2026-04-01", "to": "2026-04-06" },
  "summary": {
    "totalRevenue": 4820.50,
    "totalOrders": 142,
    "avgTicket": 33.95,
    "totalItemsSold": 387
  },
  "daily": [
    { "date": "2026-04-01", "orders": 24, "revenue": 798.40 },
    { "date": "2026-04-02", "orders": 31, "revenue": 1052.70 }
  ]
}
```

---

## Estrutura de Pastas (.NET)

```
ReportService/
├── ReportService.Api/
│   ├── Endpoints/
│   │   ├── SalesEndpoints.cs
│   │   ├── RevenueEndpoints.cs
│   │   ├── ItemsEndpoints.cs
│   │   └── ExportEndpoints.cs
│   └── Program.cs
├── ReportService.Application/
│   ├── Queries/
│   │   ├── GetSalesReportQuery.cs
│   │   ├── GetTopItemsQuery.cs
│   │   ├── GetRevenueQuery.cs
│   │   ├── GetAverageTicketQuery.cs
│   │   └── ExportReportQuery.cs
│   └── Consumers/
│       ├── OrderCreatedConsumer.cs
│       ├── OrderStatusChangedConsumer.cs
│       └── PaymentProcessedConsumer.cs
├── ReportService.Domain/
│   ├── SalesFact.cs
│   └── DailySummary.cs
└── ReportService.Infrastructure/
    ├── Persistence/
    │   ├── ReportDbContext.cs
    │   └── ReportDapperRepository.cs
    └── Export/
        ├── PdfReportGenerator.cs
        └── CsvReportGenerator.cs
```
