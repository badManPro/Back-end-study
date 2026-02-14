# Task Plan: 扩展后端学习计划粗版为详细执行方案

## Goal
基于 `agent-doc/后端学习计划粗版.md` 产出一份可直接执行的详细学习方案，适配“前端 0 基础转后端”的学习路径，并落地到项目文档中。

## Current Phase
Complete

## Phases

### Phase 1: 需求确认与输入读取
- [x] 理解用户目标与约束（0 基础、当前项目、需要详细版）
- [x] 读取粗版计划完整内容
- [x] 记录关键信息到 findings.md
- **Status:** complete

### Phase 2: 详细方案结构设计
- [x] 确定详细方案章节与粒度（周目标、日安排、作业、验收）
- [x] 确定文档输出位置和命名
- [x] 明确与粗版的一致性与扩展点
- **Status:** complete

### Phase 3: 文档落地编写
- [x] 创建详细版学习计划文件
- [x] 补充执行模板（每周复盘、每日打卡、风险处理）
- [x] 检查内容完整性和可执行性
- **Status:** complete

### Phase 4: 校对与交付
- [x] 自检是否覆盖 10 周主线与 Capstone
- [x] 更新 progress.md 记录本次产出
- [x] 向用户说明新增文件与后续使用方式
- **Status:** complete

### Phase 5: Week 0 命令级清单补充
- [x] 读取本机环境信息（node/pnpm/docker/git）
- [x] 产出“今天可执行”的命令级清单文档
- [x] 在详细版 Week 0 增加清单入口
- **Status:** complete

### Phase 6: Week 1-4 命令级清单扩展
- [x] 产出 `Week1-可执行清单.md`
- [x] 产出 `Week2-可执行清单.md`
- [x] 产出 `Week3-可执行清单.md`
- [x] 产出 `Week4-可执行清单.md`
- [x] 在详细版文档 Week1-Week4 增加入口
- **Status:** complete

## Key Questions
1. 如何让 0 基础也能每周完成并获得正反馈？
2. 如何把“学知识”转换成“可交付产物”？
3. 如何在学习期间同步沉淀 `starter-template` 复用能力？

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| 新建详细版文档而非覆盖粗版 | 保留粗版作为高层路线，详细版作为执行手册 |
| 继续使用粗版既定技术栈（Node.js + TS + Nest + PG + Redis + Docker） | 与用户已有规划一致，减少切换成本 |
| 每周提供“目标-任务-验收-产物-常见坑”结构 | 便于 0 基础用户按清单执行 |

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| 无 | 1 | - |

## Notes
- 交付后可继续在详细版基础上，按每周完成度迭代更新。
