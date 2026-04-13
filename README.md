# Marathon Agent Skill

让 AI Agent 能长时间跑、断了能续、不丢状态的四大核心技能包。

## 四大核心技能

| 技能 | 核心作用 | 一句话 |
|------|---------|--------|
| **持久执行** | 状态外置到文件 | 断了能续 |
| **闭环测试** | 测试必须有证据 | 分阶段稳跑 |
| **架构约束** | 架构自动检查 | 违规即修 |
| **防卡死** | 不停、不卡、不绕圈 | 超长运行 |

## 触发词

激活此 skill 的关键词：
- `启动马拉松` / `马拉松模式`
- `run marathon` / `long-running task`
- `持久执行`
- 多文件复杂任务

## 目录结构

```
marathon-agent/
├── SKILL.md                           # 主文件（OpenCLAW skill 格式）
└── references/
    ├── architecture-guardrails.md     # 架构约束详细规则
    └── anti-doom-loop.md              # 防卡死策略详细规则
```

## 用于 OpenCLAW

将此 skill 添加到你的 OpenCLAW：

```bash
openclaw skill add marathon-agent
```

或直接将 `SKILL.md` 内容复制到你的 Agent 配置中。

## 参考

- [CLI-Anything](https://github.com/HKUDS/CLI-Anything) - Agent-native stateful CLI interfaces
- [OpenCLAW](https://github.com/HKUDS/openclaw) - Agent execution framework

## License

MIT
