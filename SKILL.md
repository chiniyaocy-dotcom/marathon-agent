---
name: marathon-agent
description: Use when user says "启动马拉松", "马拉松模式", "run marathon", "long-running task", "持久执行", or needs to handle multi-file complex tasks without losing context. Enables state persistence, evidence-based testing, architecture guardrails, and anti-doom-loop protection.
version: 1.0.0
---

# Marathon Agent Skill

持久执行技能包，让 AI Agent 能长时间跑、断了能续、不丢状态。

## 核心价值

| 痛点 | 解决方案 |
|------|---------|
| 上下文重置、会话断开 | 状态外置到文件，断电也能接着干 |
| 测试不可靠、假成功 | 证据闭环，必须有业务副作用证据 |
| 代码乱、分层乱、AI乱写 | 架构自动检查，违规立刻拦 |
| 跑一半停、决策犹豫、死循环 | 提前填坑，永不卡死 |

## 四大核心技能

### 技能 1：持久执行 (State Management)

**核心：把"大脑"存在文件里**

- `harness-tasks.json`：任务清单
- `harness-progress.txt`：执行日志
- Git Log：版本记录

**工作流程：**
1. 开工前读取 `~/.claude/harness/` 下的状态文件
2. 每完成子步骤立即更新两个文件
3. Agent 重启后 10 秒内恢复状态

### 技能 2：闭环测试 (Evidence-Based Testing)

**核心：测试要有证据，不是"跑完就算过"**

- `verdict.json`：测试结论 + 关键返回数据
- 请求/响应记录
- 数据库快照
- 过滤后的日志

**判定依据：** 业务不变式，不是脚本退出码

**三阶段稳跑：**
1. V1：测内部可控路径（成功率接近 100%）
2. V2：加入外部回调，外部挂了可切回放
3. V3：输出完整证据包

### 技能 3：架构约束 (Architecture Guardrails)

**核心：架构规则写成"自动警察"，AI 违规立刻拦并教它改**

- 自定义 linter + 结构测试强制执行分层约束
- 报错信息直接带修复指引

**棘轮策略 (Ratchet)：**
- 旧问题加入白名单
- 新代码必须 100% 通过
- 逐步清理存量问题

### 技能 4：防卡死策略 (Anti-Doom-Loop)

**核心：所有会让 AI 卡住的坑提前填平**

**只允许停下来的 3 种原因：**
1. 工作做完了
2. 遇到无法处理的错误
3. 被强制停止

**Zero Decision Points：**
- 提前把所有依赖写进 Prompt：路径、密钥、已知 Bug、处理规则

**Doom Loop 检测：**
- 同一文件修改 > 6 次报警
- > 12 次强提醒，强制停止

## 快速对照

| Skill | 核心作用 | 一句话 |
|-------|---------|-------|
| harness | 断了能续 | 状态存在文件里 |
| closed-loop-testing | 测试要有证据 | 分阶段稳跑 |
| architecture-guardrails | 架构自动检查 | 违规即修 |
| harness-marathon | 不停、不卡、不绕圈 | 超长运行 |

## 参考文档

- `references/architecture-guardrails.md` - 架构约束详细规则
- `references/anti-doom-loop.md` - 防卡死策略详细规则

## 使用示例

```
用户: 启动马拉松，帮我重构整个项目的前端代码
Agent: [激活 marathon-agent skill]
  1. 读取 ~/.claude/harness/harness-tasks.json
  2. 创建任务清单和进度文件
  3. 按四大技能协议执行
  4. 每个步骤更新进度
  5. 测试必须有 verdict.json 证据
  6. 架构检查 0 Error 才能继续
  7. 检测 doom-loop，超限立刻停止
```
