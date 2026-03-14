# URL Shortener — Architecture Diagram
```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│  Client   │────▶│ Load Balancer│────▶│  App Server  │
│ (Browser) │     └──────────────┘     └──────┬───────┘
└──────────┘                                  │
                                              ▼
                                   ┌─────────────────┐
                                   │   Redis Cache    │
                                   │  (hot URLs)      │
                                   └────────┬────────┘
                                            │ cache miss
                                            ▼
                                   ┌─────────────────┐
                                   │   Database       │
                                   │  (MySQL/Postgres)│
                                   └─────────────────┘
```

## Flow: Creating a Short URL
1. Client sends POST /shorten with long URL
2. App server generates Base62 short code
3. Stores mapping in database
4. Returns short URL to client

## Flow: Redirecting
1. Client visits bit.ly/abc123
2. Load balancer routes to app server
3. App server checks Redis cache first
4. If cache miss → query database
5. Return 302 redirect to original URL
