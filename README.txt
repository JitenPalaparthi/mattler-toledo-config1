Standalone config repository for the Config Server.

                 ┌──────────────────────┐
                 │    Git Repository     │
                 │  ├ user-service.yml   │
                 │  ├ order-service.yml  │
                 │  └ application.yml    │
                 └──────────┬───────────┘
                            │
                            ▼
                  ┌────────────────────┐
                  │ Config Server      │
                  │ (Port 8888)        │
                  └─────────┬──────────┘
                            │
      ┌─────────────────────┼──────────────────────┐
      ▼                     ▼                      ▼
┌───────────────┐    ┌───────────────┐     ┌───────────────┐
│ User Service  │    │ Order Service │     │ Payment Svc   │
│ (Port 8081)   │    │ (Port 8082)   │     │ (Port 8083)   │
└───────────────┘    └───────────────┘     └───────────────┘
