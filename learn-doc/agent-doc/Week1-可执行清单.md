# Week1 可执行清单（Node/TS 底层能力）

> 日期：2026-02-12  
> 目标：完成并发请求脚本 + 配置加载器，并具备基础异步错误排查能力。  
> 预计耗时：12-16 小时

## 0. 开始前检查

先确认 Week0 已完成，并且你在 `backend` 目录：

```bash
cd /Users/casper/Documents/back-end-test/starter-template/backend
pwd
pnpm -v
node -v
```

## 1. 周一：准备脚本运行环境

```bash
pnpm add -D tsx
mkdir -p scripts src/config agent-doc
pnpm pkg set scripts.week1:req="tsx scripts/request-batch.ts"
pnpm pkg set scripts.week1:env="tsx src/config/env.ts"
```

## 2. 周二：实现并发请求脚本（限制并发 + 超时）

创建 `scripts/request-batch.ts`：

```bash
cat > scripts/request-batch.ts <<'EOF'
type TaskResult = {
  url: string;
  ok: boolean;
  status?: number;
  durationMs: number;
  error?: string;
};

const URLS = [
  "https://httpbin.org/delay/1",
  "https://httpbin.org/status/200",
  "https://httpbin.org/status/500",
  "https://httpbin.org/delay/2",
];

const CONCURRENCY = 2;
const TIMEOUT_MS = 3000;

function withTimeout<T>(promise: Promise<T>, ms: number): Promise<T> {
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => reject(new Error("timeout")), ms);
    promise
      .then((res) => {
        clearTimeout(timer);
        resolve(res);
      })
      .catch((err) => {
        clearTimeout(timer);
        reject(err);
      });
  });
}

async function fetchOne(url: string): Promise<TaskResult> {
  const started = Date.now();
  try {
    const res = await withTimeout(fetch(url), TIMEOUT_MS);
    return {
      url,
      ok: res.ok,
      status: res.status,
      durationMs: Date.now() - started,
    };
  } catch (err) {
    return {
      url,
      ok: false,
      durationMs: Date.now() - started,
      error: err instanceof Error ? err.message : "unknown",
    };
  }
}

async function runPool(urls: string[], limit: number): Promise<TaskResult[]> {
  const results: TaskResult[] = [];
  let idx = 0;

  async function worker() {
    while (idx < urls.length) {
      const current = idx++;
      results[current] = await fetchOne(urls[current]);
    }
  }

  await Promise.all(Array.from({ length: limit }, () => worker()));
  return results;
}

async function main() {
  const started = Date.now();
  const results = await runPool(URLS, CONCURRENCY);

  const success = results.filter((r) => r.ok).length;
  const failed = results.length - success;

  console.table(results);
  console.log({
    total: results.length,
    success,
    failed,
    totalDurationMs: Date.now() - started,
  });
}

main().catch((err) => {
  console.error("fatal:", err);
  process.exit(1);
});
EOF
```

运行验证：

```bash
pnpm week1:req
```

## 3. 周三：给脚本增加重试能力

把 `fetchOne` 中调用逻辑升级为最多重试 2 次（你先手动改），改完再次验证：

```bash
pnpm week1:req
```

记录这次设计说明：

```bash
cat > agent-doc/week1-并发与重试说明.md <<'EOF'
# Week1 并发与重试说明

- 并发上限：2
- 超时阈值：3000ms
- 重试策略：失败后最多重试 2 次
- 不重试场景：4xx 参数错误
EOF
```

## 4. 周四：实现配置加载器（env 校验 + 类型转换）

创建 `src/config/env.ts`：

```bash
cat > src/config/env.ts <<'EOF'
import { config } from "dotenv";

config();

function required(key: string): string {
  const value = process.env[key];
  if (!value) {
    throw new Error(`Missing env: ${key}`);
  }
  return value;
}

function toNumber(key: string, fallback?: number): number {
  const raw = process.env[key];
  if (!raw) {
    if (fallback === undefined) throw new Error(`Missing env: ${key}`);
    return fallback;
  }
  const n = Number(raw);
  if (Number.isNaN(n)) throw new Error(`Invalid number env: ${key}`);
  return n;
}

function toBoolean(key: string, fallback = false): boolean {
  const raw = process.env[key];
  if (!raw) return fallback;
  return ["1", "true", "yes", "on"].includes(raw.toLowerCase());
}

const env = {
  NODE_ENV: process.env.NODE_ENV ?? "development",
  PORT: toNumber("PORT", 3000),
  DB_HOST: required("DB_HOST"),
  DB_PORT: toNumber("DB_PORT", 5432),
  DB_USER: required("DB_USER"),
  DB_PASSWORD: required("DB_PASSWORD"),
  DB_NAME: required("DB_NAME"),
  REDIS_HOST: required("REDIS_HOST"),
  REDIS_PORT: toNumber("REDIS_PORT", 6379),
  LOG_PRETTY: toBoolean("LOG_PRETTY", true),
};

console.log("env loaded:", {
  ...env,
  DB_PASSWORD: "***",
});
EOF
```

运行验证：

```bash
pnpm week1:env
```

## 5. 周五：沉淀排查清单

```bash
cat > agent-doc/week1-异步错误排查清单.md <<'EOF'
# Week1 异步错误排查清单

1. 是否设置了超时？
2. 是否限制并发？
3. 是否区分可重试错误和不可重试错误？
4. 是否保留错误上下文（URL、耗时、状态码）？
5. 是否有最终失败统计？
EOF
```

## 6. 周末：把 Week1 成果纳入模板

```bash
mkdir -p src/common/runtime
cp src/config/env.ts src/common/runtime/env.ts
```

## 7. 本周完成标准（打勾）

- [ ] `pnpm week1:req` 成功输出统计表
- [ ] 请求脚本支持并发限制 + 超时 + 重试
- [ ] `pnpm week1:env` 成功并完成 env 校验
- [ ] 产出两份文档：并发说明、排查清单

## 8. 常见故障排查

依赖安装失败：

```bash
pnpm store prune
pnpm install
```

脚本运行报错（ESM/CJS）：

```bash
pnpm exec tsx --version
cat package.json
```
