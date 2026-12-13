**Sala de Espera Virtual (Waiting Room / FIFO Queue):** Garante ordem de chegada (FIFO). Quem entra antes recebe um token de posição, evitando que conexões mais rápidas passem na frente.

**Reserva Temporária (Redis com TTL):** Trava o ingresso no carrinho por X minutos usando lock distribuído, impedindo venda duplicada (overselling).

**Processamento Assíncrono (Message Broker - RabbitMQ/Kafka):** Desacopla a geração do pedido do gateway de pagamento para não derrubar o sistema no pico.

**Banco Relacional (PostgreSQL):** Garante consistência forte (ACID) na baixa definitiva do estoque.
