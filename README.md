# Redis for Easypanel

Redis 7 (Alpine) with persistence enabled.

## Config
- **Max Memory:** 256MB (LRU eviction)
- **Persistence:** AOF + RDB snapshots
- **Port:** 6379

## Deploy on Easypanel
1. Create a new app service linked to this repo
2. Build type: Dockerfile
3. Set internal port: 6379
4. No domain needed (internal service only)
