# Day 1: URL Shortener System Design (Bitly)

## Problem
Convert long URLs into short ones (e.g., bit.ly/abc123) and redirect users.

## Core Design Decisions

### How to Generate Short URLs?
- **Base62 encoding** — uses [a-z, A-Z, 0-9] = 62 characters
- 7 characters = 62^7 = 3.5 trillion unique URLs
- Options: hash the URL (MD5/SHA256 + take first 7 chars) OR use auto-increment counter + Base62

### Database Schema
| Column | Type |
|--------|------|
| short_url | VARCHAR(7) PRIMARY KEY |
| original_url | TEXT |
| created_at | TIMESTAMP |
| expiry_date | TIMESTAMP |
| user_id | INT |

### Read vs Write
- This is a READ-HEAVY system (100:1 ratio)
- Millions of redirects vs thousands of new URLs created
- Use caching (Redis) for frequently accessed URLs

### Redirect: 301 vs 302
- 301 = permanent redirect (browser caches it, fewer hits to server)
- 302 = temporary redirect (every request hits server, better for analytics)
- Bitly uses 302 because they need click tracking

### Scaling
- Cache hot URLs in Redis
- Database sharding by first character of short URL
- Multiple app servers behind a load balancer

## Key Takeaways
- URL shortener is the most common interview question
- Know Base62 encoding
- Understand read-heavy vs write-heavy tradeoffs
- Caching is essential for read-heavy systems
