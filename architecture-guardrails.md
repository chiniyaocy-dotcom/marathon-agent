# 架构约束 (Architecture Guardrails)

强制架构规范，不靠自觉，靠机械检查。

## 核心原则

1. **零容忍**：新代码必须 100% 0 Error
2. **自动修复**：遇错必须立刻修复，严禁带着警告结束任务
3. **棘轮策略**：只严不放，逐步清理存量

## 分层约束规则

### 强制检查项

| 层级 | 约束 | 检查方式 |
|------|------|---------|
| 入口层 | 只做路由和参数解析 | ESLint / 人工审查 |
| 业务层 | 无直接数据库访问 | 结构测试 |
| 数据层 | 只做 CRUD，不含业务逻辑 | 单元测试 |
| 工具层 | 无状态、纯函数 | linter 规则 |

### 禁止模式

```text
❌ 业务代码直接调用数据库（绕过数据层）
❌ 工具函数包含副作用
❌ 入口层包含业务逻辑
❌ 跨层直接调用（必须通过定义接口）
```

## Linter 规则示例

```json
{
  "rules": {
    "no-direct-db-access": "error",
    "no-side-effects-in-utils": "error",
    "layer-boundary": "error"
  }
}
```

## 报错信息格式

当违规发生时，错误信息必须包含：

1. **违规类型**：`[ARCHITECTURE VIOLATION]`
2. **违规位置**：文件:行号
3. **违规内容**：具体违规描述
4. **修复指引**：如何修复（直接可执行）

```text
[ARCHITECTURE VIOLATION]
File: src/services/UserService.ts:15
Violation: Business layer directly accesses database
Fix: Move database call to data/UserRepository.ts
```

## 棘轮策略执行流程

1. **新代码**：必须 100% 通过架构检查
2. **存量问题**：加入白名单（`whitelist.json`），标注清理时间
3. **定期清理**：每季度检查白名单，逐步消除

```json
// whitelist.json 示例
{
  "whitelist": [
    {
      "file": "legacy/old_module.ts",
      "violation": "no-direct-db-access",
      "reason": "待重构，计划 Q3 清理",
      "expires": "2026-07-01"
    }
  ]
}
```

## 验证命令

```bash
# 运行架构检查
npm run lint
npm run type-check

# 架构测试
npm run test:architecture
```

## 修复优先级

| 优先级 | 场景 | 处理方式 |
|--------|------|---------|
| P0 | 新代码违规 | 立即修复，不允许提交 |
| P1 | 高风险存量违规 | 加入白名单，7天内修复 |
| P2 | 中风险存量违规 | 加入白名单，30天内修复 |
| P3 | 低风险存量违规 | 加入白名单，下季度清理 |
