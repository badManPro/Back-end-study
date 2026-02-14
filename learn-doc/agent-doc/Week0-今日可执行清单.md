# Week0 今日可执行清单（命令级）

> 日期：2026-02-12  
> 目标：今天把后端基础工程跑起来，并验证能连通 PostgreSQL 和 Redis。  
> 预计耗时：90-120 分钟

## 0. 当前机器状态（已确认）

- `node`：v24.1.0
- `pnpm`：10.11.0
- `docker`：28.1.1
- `docker compose`：v2.35.1
- `git`：2.39.5
- `brew`：4.6.18
- `nest-cli`：未安装（会用 `pnpm dlx` 临时执行）

## 1. 创建 Nest 项目

在项目根目录执行：

```bash
cd /Users/casper/Documents/back-end-test/starter-template
pnpm dlx @nestjs/cli@latest new backend --package-manager pnpm --strict --skip-git
cd backend
```

如果命令过程中出现交互提示，直接选默认项即可。

## 2. 安装 Week0 需要的依赖

```bash
pnpm add @nestjs/config class-validator class-transformer pg ioredis
```

## 3. 配置环境变量

```bash
cat > .env <<'EOF'
PORT=3000
DB_HOST=127.0.0.1
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=starter_template
REDIS_HOST=127.0.0.1
REDIS_PORT=6379
EOF

cp .env .env.example
```

## 4. 启动 PostgreSQL 和 Redis

在 `backend` 目录执行：

```bash
cat > docker-compose.yml <<'EOF'
services:
  postgres:
    image: postgres:16
    container_name: starter_pg
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
      POSTGRES_DB: starter_template
    ports:
      - "5432:5432"
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d starter_template"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis:
    image: redis:7-alpine
    container_name: starter_redis
    ports:
      - "6379:6379"
    command: redis-server --appendonly yes
    volumes:
      - redis_data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  pg_data:
  redis_data:
EOF

docker compose up -d
docker compose ps
```

## 5. 快速连通性验证（不改业务代码）

```bash
set -a
source .env
set +a

node -e "const { Client } = require('pg'); const c = new Client({ host: process.env.DB_HOST, port: Number(process.env.DB_PORT), user: process.env.DB_USER, password: process.env.DB_PASSWORD, database: process.env.DB_NAME }); c.connect().then(() => { console.log('PostgreSQL OK'); return c.end(); }).catch((e) => { console.error('PostgreSQL FAIL', e.message); process.exit(1); });"

node -e "const Redis = require('ioredis'); const r = new Redis({ host: process.env.REDIS_HOST, port: Number(process.env.REDIS_PORT) }); r.ping().then((res) => { console.log('Redis OK', res); return r.quit(); }).catch((e) => { console.error('Redis FAIL', e.message); process.exit(1); });"
```

## 6. 启动 Nest 服务

```bash
pnpm start:dev
```

另开一个终端验证：

```bash
curl http://localhost:3000
```

返回 `Hello World!` 就表示基础启动成功。

## 7. 今日完成标准（打勾）

- [ ] `backend` Nest 项目创建成功
- [ ] `.env` 和 `.env.example` 已建立
- [ ] `docker compose up -d` 成功拉起 PG/Redis
- [ ] 连通性命令输出 `PostgreSQL OK`
- [ ] 连通性命令输出 `Redis OK`
- [ ] `pnpm start:dev` 正常启动
- [ ] `curl http://localhost:3000` 返回正常

## 8. 常见故障与一键排查

端口占用：

```bash
lsof -i :3000 -i :5432 -i :6379
```

容器健康异常：

```bash
docker compose logs postgres --tail=100
docker compose logs redis --tail=100
```

重启依赖：

```bash
docker compose down
docker compose up -d
```
