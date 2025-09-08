High-Level Architecture Design --> 

```
    Client[Client (Web/Mobile App)] --> Gateway[API Gateway / Load Balancer]
    Gateway --> RateLimiter[Rate Limiter]
    RateLimiter --> PaymentService[Payment Service]

    subgraph Payment Service
        Orchestrator[Payment Orchestrator]
        TenantConfig[Tenant Config Manager]
        Adapters[Provider Adapters<br/>(Stripe, Razorpay, PayPal)]
    end

    PaymentService --> Orchestrator
    PaymentService --> TenantConfig
    Orchestrator --> Adapters
    Adapters --> ProviderAPIs[External Payment Provider APIs]

    ProviderAPIs -. Webhooks .-> WebhookHandler[Webhook Handler]
    WebhookHandler --> MQ[Message Queue (Kafka/SQS/RabbitMQ)]
    MQ --> Worker[Worker / Consumer]
    Worker --> Postgres[(Postgres DB)]
    Worker --> Redis[(Redis Cache / Idempotency Keys)]

    PaymentService --> Postgres
    PaymentService --> Redis

    subgraph Batch Jobs
        Reconciliation[Reconciliation Service]
        Settlement[Settlement Service]
    end

    Batch Jobs --> Postgres
    Batch Jobs --> ProviderAPIs

    Observability[Observability<br/>(Prometheus/Grafana/Sentry)] --> PaymentService
    Secrets[Secrets Manager<br/>(API Keys, Credentials)] --> PaymentService
