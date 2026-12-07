# OmniRoute ❤️ OrangePi 5

I have Orange Pi 5 with 8 cores Rockchip RK3588S processor and 8GB RAM. This is a high-performance mini PC that allows you to deploy various services on it.

While exploring AI, I came across a service called [OmniRoute](https://github.com/cheaper-inference/OmniRoute) and absolutely fell in love with it. It’s a highly convenient and flexible router for working with various AI API providers.

When deploying OmniRoute on an Orange Pi, I encountered an issue: under high traffic loads - specifically when the context reached around 100_000 tokens - OmniRoute would freeze for several seconds (sometimes even tens of seconds), which caused significant disruption to the workflow. After spending a few days investigating the problem, i managed to optimize OmniRoute’s performance on the Orange Pi; the `docker-compose` configuration is provided below:

```yml
services:
  valkey:
    image: docker.io/valkey/valkey:8-alpine
    container_name: omniroute-valkey
    restart: unless-stopped
    init: true
    mem_limit: 384m
    cpuset: "0-3"                  # RK3588: cores 0-3 = Cortex-A55 (little). Keep Valkey off the big cores.
    volumes:
      - redis-data:/data           # keep the old volume name -> keeps existing data
    # OmniRoute uses Valkey only as rate-limiter/cache backend -> regenerable data.
    # No RDB forks (fork+CoW stalls small boards), bounded RAM with LRU eviction.
    command: >
      valkey-server
      --save ""
      --appendonly no
      --maxmemory 256mb
      --maxmemory-policy allkeys-lru
      --loglevel warning
    healthcheck:
      test: ["CMD", "valkey-cli", "ping"]
      interval: 10s
      timeout: 5s
      retries: 3
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

  omniroute:
    image: diegosouzapw/omniroute:latest-bun   # use bun build instead of node.js for orange pi
    container_name: omniroute
    restart: unless-stopped
    init: true
    stop_grace_period: 40s
    env_file: .env
    mem_limit: 6g

    cpuset: "4-7"                  # RK3588: cores 4-7 = Cortex-A76 (big).
    ulimits:
      nofile: { soft: 65536, hard: 65536 }
    environment:
      - DATA_DIR=/app/data
      - REDIS_URL=redis://valkey:6379
      - NODE_ENV=production
      - OMNIROUTE_MEMORY_MB=5120
      - OMNIROUTE_CHAT_MAX_INFLIGHT_BYTES=8388608
      - OMNIROUTE_CHAT_ADMISSION_QUEUE_MS=15000
      - RATE_LIMIT_MAX_WAIT_MS=30000
      - PROMPT_CACHE_MAX_BYTES=0
      - SEMANTIC_CACHE_MAX_BYTES=0
      - STREAM_HISTORY_MAX=0
      - OMNIROUTE_CGPT_WEB_IMAGE_CACHE_MAX_MB=64
      - ARENA_ELO_SYNC_ENABLED=false
      - APP_LOG_TO_FILE=false
    ports:
      - "${APP_BIND_HOST:-127.0.0.1}:${DASHBOARD_PORT:-20128}:${DASHBOARD_PORT:-20128}"
      - "${APP_BIND_HOST:-127.0.0.1}:${API_PORT:-20129}:${API_PORT:-20129}"
      - "${APP_BIND_HOST:-127.0.0.1}:${LIVE_WS_PORT:-20132}:${LIVE_WS_PORT:-20132}"
    volumes:
      - /tmp/omniroute/data:/app/data
    depends_on:
      valkey:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "bun", "healthcheck.mjs"]
      interval: 30s
      timeout: 30s
      retries: 5
      start_period: 120s
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }

volumes:
  redis-data:
```

The most significant optimization was the switch to an image based on [**Bun**](https://github.com/oven-sh/bun) instead of **Node.js**. Following this change, the Orange Pi was able to handle traffic with a context size exceeding 100_000 without any major issues (though the logs still occasionally show signs of the system "stalling," these instances never last longer than one second).

Also, OmniRoute data directory is mount to the `/tmp` (RAM), to reduce the load on the SD card (this optimization is not needed when using an NVMe drive), so i created a script to backup the data on SD card and added it to `cron`.

```bash
#!/bin/bash
set -euo pipefail

RAM_DIR="/tmp/omniroute/data"
SD_DIR="/home/orangepi/omniroute/backup"

# Only back up if the RAM database exists and is non-empty
if [ -s "$RAM_DIR/storage.sqlite" ]; then
    # 1. Atomic SQLite online backup to a temp file on the SD card
    sqlite3 "$RAM_DIR/storage.sqlite" ".backup '$SD_DIR/storage.sqlite.tmp'"
    sync "$SD_DIR/storage.sqlite.tmp"
    mv -f "$SD_DIR/storage.sqlite.tmp" "$SD_DIR/storage.sqlite"

    # 2. Sync any extra config/key files (excluding live SQLite WAL/SHM/DB files)
    rsync -a --exclude='storage.sqlite*' "$RAM_DIR/" "$SD_DIR/"
    sync
fi
```
