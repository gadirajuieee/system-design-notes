# Day 1: How Netflix Works

## Overview
Netflix serves 200M+ users globally with video streaming.

## Key Architecture Components

### CDN (Content Delivery Network)
- Netflix uses Open Connect (their own CDN)
- Video files are cached on servers close to users worldwide
- Reduces latency — users stream from nearby servers, not one central location

### Microservices
- Netflix moved from monolith to 1000+ microservices
- Each service handles one thing: user profiles, recommendations, billing, etc.
- If one service fails, others keep running

### Adaptive Streaming
- Videos are encoded in multiple qualities (240p to 4K)
- Client automatically switches quality based on internet speed
- You never notice — it just works

### Load Balancing
- Zuul (API Gateway) routes traffic to backend microservices
- Eureka handles service discovery (finding which server is alive)

### Chaos Engineering
- Netflix intentionally breaks production servers (Chaos Monkey)
- Forces engineers to build resilient systems

## Key Takeaways
- CDN is critical for any media-heavy application
- Microservices allow independent scaling and deployment
- Always design for failure — things WILL break
