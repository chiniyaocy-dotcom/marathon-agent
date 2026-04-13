# 防卡死策略 (Anti-Doom-Loop)

让 Agent 不停、不卡、不绕圈、不烂尾。

## 核心原则

**只允许 Agent 停下来的 3 种原因：**

1. ✅ 工作做完了
2. ✅ 遇到无法处理的错误
3. ✅ 被强制停止

**所有会让 AI 卡住的坑提前填平。**

## Zero Decision Points

遇缺失参数优先查文档，勿频繁提问。

### 提前写入 Prompt 的内容

| 类型 | 内容 |
|------|------|
| 路径 | 所有文件路径、目录结构 |
| 密钥 | API keys、配置位置 |
| 已知 Bug | 已发现的 bug 和 workaround |
| 处理规则 | 异常处理逻辑 |

### 示例

```text
已知信息：
- 数据库连接：localhost:5432, 用户: admin
- API 密钥：环境变量 DB_SECRET
- 已知 Bug：userService.getUser() 在并发下返回 undefined
- 解决方式：使用 userService.getUserSafe() 替代
```

## Doom Loop 检测

### 阈值

| 次数 | 动作 |
|------|------|
| > 6 次同一文件修改 | 报警 |
| > 12 次同一文件修改 | 强提醒，强制停止 |

### 检测机制

```python
# 修改计数（伪代码）
file_mod_count = defaultdict(int)

def on_file_modified(filepath):
    file_mod_count[filepath] += 1
    if file_mod_count[filepath] > 12:
        doom_loop_alert(filepath)
        force_stop()
    elif file_mod_count[filepath] > 6:
        warning_alert(filepath)
```

### 恢复流程

当检测到 Doom Loop：

1. 在 `harness-progress.txt` 写入 `[DOOM_LOOP_DETECTED]`
2. 回退代码到上一个稳定版本
3. 向人类求助，说明：
   - 哪个文件被反复修改
   - 尝试过的解决方案
   - 当前状态

## 长任务自动拆分

保持上下文干净，防止退化。

### 拆分策略

| 任务长度 | 拆分方式 |
|----------|----------|
| < 1 小时 | 不拆分 |
| 1-4 小时 | 按功能模块拆分 |
| > 4 小时 | 按子任务拆分子目录 |

### 子任务结构

```
harness/
├── tasks/
│   ├── task-001.md   # 任务描述
│   ├── task-002.md
│   └── ...
├── state/
│   ├── task-001.json  # 执行状态
│   └── ...
└── evidence/
    ├── task-001/      # 证据包
    └── ...
```

## 决策避免策略

### 不允许出现的模式

```text
❌ "我需要更多信息才能继续"
❌ "请确认一下这个决定"
❌ "您想要 A 还是 B？"
```

### 替代方案

提前定义决策规则：

```text
决策规则：
- 数据库优先 PostgreSQL
- API 优先 REST
- 错误处理：fail fast
- 冲突解决：最后定义覆盖
```

## 状态报告

每完成一个子任务，必须报告：

```json
{
  "task": "实现用户认证",
  "status": "completed",
  "duration": "15min",
  "next": "实现权限管理",
  "blockers": []
}
```

## 致命红线

以下情况必须立即停止：

1. 同一文件修改 > 12 次
2. 同一报错重试 > 6 次仍失败
3. 上下文超过 80% 使用率
4. 运行时间超过预设上限 2 倍
