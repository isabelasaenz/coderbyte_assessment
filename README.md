```mermaid
flowchart TD
    Users([Usuários / Compradores]) --> CDN[CDN & WAF<br/>Absorve tráfego estático e bloqueia bots]
    CDN --> LB[Load Balancer]
    LB --> Queue[Sala de Espera Virtual - Fila FIFO<br/>Gera token por ordem de chegada]

    Queue -->|Libera em lotes controlados| API[API de Vendas<br/>Auto-scaling]

    API --> Redis[(Redis - Lock & TTL<br/>Reserva o ingresso por 10 min)]
    API --> Broker[[Fila de Mensagens - RabbitMQ / Kafka<br/>Processamento assíncrono de pedidos]]

    Broker --> Worker[Worker de Pagamento]
    Worker --> Gateway([Gateway de Pagamento])
    Worker --> DB[(PostgreSQL<br/>Baixa definitiva com transação ACID)]
    Redis -.->|Libera estoque se expirar| DB
```

**Sala de Espera Virtual (Waiting Room / FIFO Queue):** Garante ordem de chegada (FIFO). Quem entra antes recebe um token de posição, evitando que conexões mais rápidas passem na frente.

**Reserva Temporária (Redis com TTL):** Trava o ingresso no carrinho por X minutos usando lock distribuído, impedindo venda duplicada (overselling).

**Processamento Assíncrono (Message Broker - RabbitMQ/Kafka):** Desacopla a geração do pedido do gateway de pagamento para não derrubar o sistema no pico.

**Banco Relacional (PostgreSQL):** Garante consistência forte (ACID) na baixa definitiva do estoque.
