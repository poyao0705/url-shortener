# Learning Resources

- [Redis Node.js Client](https://redis.io/docs/latest/develop/clients/nodejs/)
- [Redis Cache-aside Pattern](https://redis.io/tutorials/howtos/solutions/microservices/caching/)
- [Redis Key Eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Awilix Container - Dependency Injection](https://github.com/jeffijoe/awilix)
- [Zod Documentation](https://zod.dev/)
- [Fastify Documentation](https://fastify.dev/docs/latest/)
- [BullMQ Documentation](https://docs.bullmq.io/)
- [System Design School](https://systemdesignschool.io/)


Using the following Master Template:
```mermaid
flowchart LR
    C[Clients] --> LB[Load balancer]

    subgraph WP["Write path"]
        WS[Write service] --> MQ[Message queue]
        MQ --> CU[Cache updater]
        MQ --> DU[Database updater]
    end

    subgraph RP["Read path"]
        RS[Read service]
    end

    subgraph ST["Storage"]
        Cache[Cache]
        DB[("Database<br/>source of truth")]
    end

    LB -->|write| WS
    LB -->|read| RS
    CU --> Cache
    DU --> DB
    RS --> Cache
    RS -.->|miss| DB

    classDef client fill:#1f90d4,stroke:none,color:#ffffff
    classDef lb fill:#e6e8ec,stroke:#cbd5e1,color:#1f2937
    classDef service fill:#f2950e,stroke:none,color:#ffffff
    classDef queue fill:#9c4eb8,stroke:none,color:#ffffff
    classDef cache fill:#e6f2fc,stroke:#cbd5e1,color:#000000
    classDef db fill:#1da856,stroke:#178a46,color:#ffffff

    class C client
    class LB lb
    class WS,CU,DU,RS service
    class MQ queue
    class Cache cache
    class DB db

    style WP fill:#f8fafc,stroke:#cbd5e1,color:#1f2937
    style RP fill:#f8fafc,stroke:#cbd5e1,color:#1f2937
    style ST fill:#f8fafc,stroke:#cbd5e1,color:#1f2937
```
