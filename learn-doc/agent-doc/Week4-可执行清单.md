# Week4 可执行清单（PostgreSQL + Prisma + 数据建模）

> 日期：2026-02-12  
> 目标：完成 Prisma 接入、users/posts/comments 建模、迁移、分页查询、事务示例。  
> 预计耗时：14-18 小时

## 0. 开始前检查

```bash
cd /Users/casper/Documents/back-end-test/starter-template/backend
docker compose ps
pnpm start:dev
```

## 1. 周一：安装 Prisma 并初始化

```bash
pnpm add prisma @prisma/client
pnpm dlx prisma init
```

检查 `.env` 中数据库地址（按你 Week0 配置）：

```bash
rg -n "DATABASE_URL|DB_HOST|DB_PORT|DB_USER|DB_PASSWORD|DB_NAME" .env
```

建议在 `.env` 增加：

```bash
echo 'DATABASE_URL="postgresql://postgres:postgres@127.0.0.1:5432/starter_template?schema=public"' >> .env
```

## 2. 周二：定义 schema（users/posts/comments/audit_logs）

用下面内容覆盖 `prisma/schema.prisma`：

```bash
cat > prisma/schema.prisma <<'EOF'
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String    @id @default(cuid())
  email     String    @unique
  name      String
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  posts     Post[]
  comments  Comment[]
}

model Post {
  id        String    @id @default(cuid())
  title     String
  content   String
  authorId  String
  createdAt DateTime  @default(now())
  updatedAt DateTime  @updatedAt
  author    User      @relation(fields: [authorId], references: [id])
  comments  Comment[]

  @@index([authorId, createdAt])
}

model Comment {
  id        String    @id @default(cuid())
  content   String
  postId    String
  userId    String
  createdAt DateTime  @default(now())
  post      Post      @relation(fields: [postId], references: [id])
  user      User      @relation(fields: [userId], references: [id])

  @@index([postId, createdAt])
}

model AuditLog {
  id        String   @id @default(cuid())
  action    String
  entity    String
  entityId  String
  payload   Json?
  createdAt DateTime @default(now())
}
EOF
```

## 3. 周三：执行迁移并生成客户端

```bash
pnpm dlx prisma migrate dev --name init_core_models
pnpm dlx prisma generate
pnpm dlx prisma studio
```

`prisma studio` 用来确认表结构是否符合预期。

## 4. 周四：接入 Nest PrismaService + users 落库

创建服务：

```bash
mkdir -p src/common/prisma
cat > src/common/prisma/prisma.service.ts <<'EOF'
import { INestApplication, Injectable, OnModuleInit } from "@nestjs/common";
import { PrismaClient } from "@prisma/client";

@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  async onModuleInit() {
    await this.$connect();
  }

  async enableShutdownHooks(app: INestApplication) {
    process.on("beforeExit", async () => {
      await app.close();
    });
  }
}
EOF
```

把 `users service` 改为走 Prisma 后，验证：

```bash
pnpm start:dev
curl -X POST http://localhost:3000/users -H "content-type: application/json" -d '{"email":"db@test.com","name":"DB User"}'
curl http://localhost:3000/users
```

## 5. 周五：实现 posts/comments + 事务写审计日志

事务示例（伪步骤，按你项目结构实现）：

```bash
cat > agent-doc/week4-事务示例.md <<'EOF'
# Week4 事务示例

目标：创建 Post 的同时写入 AuditLog，保证原子性。

Prisma 事务伪代码：

await prisma.$transaction(async (tx) => {
  const post = await tx.post.create({ data: {...} });
  await tx.auditLog.create({
    data: {
      action: "CREATE",
      entity: "Post",
      entityId: post.id
    }
  });
});
EOF
```

分页查询验证建议：

```bash
curl "http://localhost:3000/posts?cursor=&take=10"
```

## 6. 周末：索引与慢查询复盘

```bash
cat > agent-doc/week4-索引与查询复盘.md <<'EOF'
# Week4 索引与查询复盘

- 已添加索引：
  - Post(authorId, createdAt)
  - Comment(postId, createdAt)
- 分页策略：
  - 按 createdAt + id 稳定排序
- 后续优化方向：
  - 关注高频筛选字段索引
EOF
```

## 7. 本周完成标准（打勾）

- [ ] Prisma 初始化与迁移成功
- [ ] users/posts/comments/audit_logs 表落地
- [ ] users CRUD 已落库
- [ ] post 创建 + audit log 事务实现
- [ ] posts 分页接口可用

## 8. 常见故障排查

迁移失败：

```bash
pnpm dlx prisma validate
pnpm dlx prisma migrate status
```

数据库连接失败：

```bash
docker compose ps
docker compose logs postgres --tail=100
```
