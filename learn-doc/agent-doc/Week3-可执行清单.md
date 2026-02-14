# Week3 可执行清单（Nest 核心骨架）

> 日期：2026-02-12  
> 目标：完成 `users` 模块、全局校验管道、全局异常过滤、响应拦截器。  
> 预计耗时：12-18 小时

## 0. 开始前检查

```bash
cd /Users/casper/Documents/back-end-test/starter-template/backend
pnpm -v
pnpm start:dev
```

另开终端确保服务可访问：

```bash
curl http://localhost:3000
```

## 1. 周一：生成 users 模块骨架

```bash
pnpm dlx @nestjs/cli g module modules/users
pnpm dlx @nestjs/cli g controller modules/users --no-spec
pnpm dlx @nestjs/cli g service modules/users --no-spec
mkdir -p src/modules/users/dto
```

## 2. 周二：实现 users CRUD（内存版）

创建 DTO：

```bash
cat > src/modules/users/dto/create-user.dto.ts <<'EOF'
import { IsEmail, IsString, MinLength } from "class-validator";

export class CreateUserDto {
  @IsEmail()
  email!: string;

  @IsString()
  @MinLength(2)
  name!: string;
}
EOF

cat > src/modules/users/dto/update-user.dto.ts <<'EOF'
import { PartialType } from "@nestjs/mapped-types";
import { CreateUserDto } from "./create-user.dto";

export class UpdateUserDto extends PartialType(CreateUserDto) {}
EOF
```

实现 CRUD 后，运行验证：

```bash
pnpm start:dev
curl -X POST http://localhost:3000/users -H "content-type: application/json" -d '{"email":"a@test.com","name":"Alex"}'
curl http://localhost:3000/users
```

## 3. 周三：启用全局 ValidationPipe

在 `src/main.ts` 增加全局 ValidationPipe（手动修改），然后验证：

```bash
curl -X POST http://localhost:3000/users -H "content-type: application/json" -d '{"email":"not-email","name":"a"}'
```

预期：返回 400 且包含校验错误信息。

## 4. 周四：实现全局异常过滤器

```bash
mkdir -p src/common/filters
cat > src/common/filters/http-exception.filter.ts <<'EOF'
import {
  ArgumentsHost,
  Catch,
  ExceptionFilter,
  HttpException,
  HttpStatus,
} from "@nestjs/common";
import { Request, Response } from "express";

@Catch()
export class HttpExceptionFilter implements ExceptionFilter {
  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status =
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message =
      exception instanceof HttpException
        ? exception.message
        : "Internal server error";

    response.status(status).json({
      code: status === 500 ? "INTERNAL_ERROR" : "HTTP_ERROR",
      message,
      data: null,
      traceId: request.headers["x-trace-id"] ?? "local-dev",
    });
  }
}
EOF
```

在 `main.ts` 注册 filter 后验证：

```bash
curl http://localhost:3000/not-found
```

## 5. 周五：实现全局响应拦截器（统一响应结构）

```bash
mkdir -p src/common/interceptors
cat > src/common/interceptors/response.interceptor.ts <<'EOF'
import {
  CallHandler,
  ExecutionContext,
  Injectable,
  NestInterceptor,
} from "@nestjs/common";
import { map, Observable } from "rxjs";

@Injectable()
export class ResponseInterceptor<T> implements NestInterceptor<T, any> {
  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const req = context.switchToHttp().getRequest();
    const traceId = req.headers["x-trace-id"] ?? "local-dev";
    return next.handle().pipe(
      map((data) => ({
        code: "OK",
        message: "success",
        data,
        traceId,
      })),
    );
  }
}
EOF
```

在 `main.ts` 注册 interceptor 后验证：

```bash
curl http://localhost:3000/users
```

## 6. 周末：沉淀 common 模块结构

```bash
mkdir -p src/common/{filters,interceptors,pipes,guards}
```

## 7. 本周完成标准（打勾）

- [ ] users CRUD 可用（内存版）
- [ ] 全局 ValidationPipe 已生效
- [ ] 全局异常过滤器已生效
- [ ] 全局响应拦截器已生效
- [ ] 返回结构统一为 `{ code, message, data, traceId }`

## 8. 常见故障排查

Nest CLI 生成失败：

```bash
pnpm dlx @nestjs/cli --version
```

类校验不生效：

```bash
pnpm ls class-validator class-transformer
rg -n "ValidationPipe" src/main.ts
```
