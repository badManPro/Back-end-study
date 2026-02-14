# Week2 可执行清单（HTTP/API 设计）

> 日期：2026-02-12  
> 目标：产出可落地的 API 设计文档、错误码规范、统一响应协议，并接入 Swagger。  
> 预计耗时：12-16 小时

## 0. 开始前检查

```bash
cd /Users/casper/Documents/back-end-test/starter-template/backend
pnpm -v
node -v
```

## 1. 周一：定义业务模型与边界

```bash
mkdir -p agent-doc
cat > agent-doc/week2-业务模型.md <<'EOF'
# Week2 业务模型

## 实体
- User
- Post
- Comment

## 核心关系
- User 1:N Post
- User 1:N Comment
- Post 1:N Comment
EOF
```

## 2. 周二：设计 API 路由与状态码

```bash
cat > agent-doc/week2-api-route-map.md <<'EOF'
# Week2 API 路由图

## User
- GET /users
- GET /users/:id
- POST /users
- PATCH /users/:id
- DELETE /users/:id

## Post
- GET /posts
- GET /posts/:id
- POST /posts
- PATCH /posts/:id
- DELETE /posts/:id

## Comment
- GET /posts/:postId/comments
- POST /posts/:postId/comments
- DELETE /posts/:postId/comments/:id

## 状态码约定
- 200 查询成功
- 201 创建成功
- 204 删除成功
- 400 参数错误
- 401 未登录
- 403 无权限
- 404 资源不存在
- 409 资源冲突
- 500 服务异常
EOF
```

## 3. 周三：定义错误码与统一响应结构

```bash
cat > agent-doc/week2-error-code.md <<'EOF'
# Week2 错误码规范

## 业务错误
- USER_NOT_FOUND
- POST_NOT_FOUND
- COMMENT_NOT_FOUND
- INVALID_PAGINATION

## 系统错误
- INTERNAL_ERROR
- DATABASE_ERROR
- REDIS_ERROR
EOF

cat > agent-doc/week2-response-contract.md <<'EOF'
# Week2 统一响应协议

```json
{
  "code": "OK",
  "message": "success",
  "data": {},
  "traceId": "req-xxxx"
}
```
EOF
```

## 4. 周四：接入 Swagger（OpenAPI）

安装依赖：

```bash
pnpm add @nestjs/swagger swagger-ui-express
```

在 `src/main.ts` 中接入 Swagger（手动修改后运行）：

```bash
pnpm start:dev
```

验证文档页面：

```bash
curl -I http://localhost:3000/api-docs
```

## 5. 周五：输出 API 草案（YAML）

```bash
cat > agent-doc/week2-openapi-draft.yaml <<'EOF'
openapi: 3.0.0
info:
  title: Starter Template API
  version: 0.1.0
paths:
  /users:
    get:
      summary: List users
      responses:
        '200':
          description: OK
    post:
      summary: Create user
      responses:
        '201':
          description: Created
  /posts:
    get:
      summary: List posts
      responses:
        '200':
          description: OK
EOF
```

## 6. 周末：沉淀规范模板

```bash
mkdir -p docs/api
cp agent-doc/week2-response-contract.md docs/api/response-contract.md
cp agent-doc/week2-error-code.md docs/api/error-code.md
```

## 7. 本周完成标准（打勾）

- [ ] API 路由图文档完成
- [ ] 统一响应协议文档完成
- [ ] 错误码文档完成
- [ ] Swagger 页面可访问
- [ ] OpenAPI 草案文件已生成

## 8. 常见故障排查

Swagger 页面 404：

```bash
rg -n "SwaggerModule|DocumentBuilder|api-docs" src/main.ts
```

端口冲突：

```bash
lsof -i :3000
```
