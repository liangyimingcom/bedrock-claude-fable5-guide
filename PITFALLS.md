# Claude Fable 5 使用避坑指南

> 基于真实 API 实测验证，每一条都有对应的报错特征，照着排查不会卡住。  
> 来源：[把 Claude Code 切到 Fable 5：实测验证的 Bedrock 配置全流程](https://mp.weixin.qq.com/s/8Rga2rirXLVF2sK1vKFxig)（大卫AI，2026-06-10）

---

## 坑 1：必须走 inference profile，裸 ID 不可用

**报错特征：**
```
Invocation of model ID anthropic.claude-fable-5 with on-demand throughput
isn't supported. Retry your request with the ID or ARN of an inference profile.
```

**原因：** Fable 5 没有区域内裸 ID（如 `anthropic.claude-fable-5`），必须用 inference profile。

**可用 profile 实测结果：**

| Profile ID | 结果 |
|------------|------|
| `global.anthropic.claude-fable-5` | ✅ 可用 |
| `eu.anthropic.claude-fable-5` | ✅ 可用（仅从欧区接入点调用，需在欧区单独设置数据保留） |
| `us.anthropic.claude-fable-5` | ❌ 不存在 |
| `apac.anthropic.claude-fable-5` | ❌ 不存在 |

**结论：** 美区和亚太用户走 `global.`；有欧盟地理边界要求的可以考虑 `eu.`。

---

## 坑 2：global. 前缀 ≠ 数据驻留在你的区域

**关键认知：** `global.` 是全球跨区域推理（global cross-Region inference）：

- 你的请求从 `us-east-1` 接入，但实际推理可能被路由到全球任意支持的商业区域
- AWS 官方承诺：数据不会**存储**在目标区域，调用日志/监控留在源区域
- 但 AWS 同时建议：**有严格数据驻留要求的组织应慎重评估跨区域推理**

**影响：** 如果你的合规要求是"推理不出某个地理范围"，`global.` profile 满足不了——Fable 5 目前没有 `us.` 区域版本。

---

## 坑 3：provider_data_share 只影响特定模型

`provider_data_share` 是一个**授权开关**，不是行为开关：

| 模型的 allowed_modes | 实际行为 |
|---------------------|---------|
| 包含 `none` | 什么都不保留 |
| 包含 `default`（无 none） | AWS 为滥用检测保留，提供方拿不到 |
| **仅 `provider_data_share`**（目前只有 Fable 5 / Mythos 5） | 数据共享给提供方 |

**影响范围：**
- ✅ **Fable 5 / Mythos 5**：prompt 和输出共享给 Anthropic，保留最多 30 天，可能被人工审查
- ✅ **其他所有模型**（Opus 4.8、Nova、Llama 等）：行为完全不变

---

## 坑 4：采样参数全部"弃用"，传了就 400

**报错特征：**
```
`temperature` is deprecated for this model.
`top_p` is deprecated for this model.
`top_k` is deprecated for this model.
```

**规则：**
- `temperature`、`top_p`、`top_k` **传了就报 400**
- 唯一例外：显式传 `temperature: 1.0` 可以通过（等于不传）
- 迁移老代码时把这三个字段**全部删掉**
- 想要输出多样性，改用 prompt 引导

---

## 坑 5：[1m] 后缀只属于 Claude Code，别写进 API 调用

**两件事别搞混：**
- **1M 上下文是 Fable 5 的默认规格**，API 调用不需要任何 flag 就是 1M
- **`[1m]` 是 Claude Code 的配置语法**（告诉 Claude Code 按 1M 窗口做上下文管理）

**正确用法：**
| 场景 | Model ID |
|------|----------|
| `~/.claude/settings.json` 的 `env.ANTHROPIC_MODEL` | `global.anthropic.claude-fable-5[1m]` |
| `settings.json` 的 `modelOverrides` 值 | `global.anthropic.claude-fable-5`（**不带 [1m]**） |
| 裸 API / SDK 调用 | `global.anthropic.claude-fable-5`（**不带 [1m]**） |

---

## 坑 6：thinking 无法关闭，只能 adaptive

**报错特征：**
```
"thinking.type.disabled" is not supported for this model.
Thinking defaults to adaptive mode when not specified.
```

**规则：**
- Fable 5 上 thinking **始终开启**，模式为 adaptive
- 省略 `thinking` 字段 ≠ 关闭思考，而是默认 adaptive
- 显式传 `thinking: {"type": "disabled"}` 会报 400
- 与 Opus 4.7/4.8 不同（那两个接受显式 disabled）
- 迁移老代码时把 `thinking` 相关字段**直接删掉**

**控制 thinking 深度：** 使用 `output_config.effort` 参数：
- `low` / `medium` / `high` / `xhigh` / `max` 五档

---

## 坑 7：Claude Code 版本过低看不到 Fable 5

**要求：** Claude Code ≥ v2.1.170

**症状：** `/model` 列表里不显示 Fable 5 选项

**解决：**
```bash
claude update
```

---

## 坑 8：修改 settings.json 后必须完全重启

环境变量在**进程启动时读取**，只改文件不重启不会生效。

**正确流程：**
1. 修改 `~/.claude/settings.json`
2. **完全退出** Claude Code（不是新开 tab）
3. 重新启动
4. 执行 `/status` 确认显示 Fable 5 · Amazon Bedrock

---

## 坑 9：首次调用报 `thinking.type.enabled` 错误

**报错特征：**
```
"thinking.type.enabled" is not supported for this model.
Use "thinking.type.adaptive" and "output_config.effort" to control thinking behavior.
```

**原因：** Claude Code 低版本可能发送了 `thinking: {"type": "enabled", "budget_tokens": ...}` 这种旧格式。

**解决：** 升级 Claude Code 到最新版本，或在 `/config` 中调整 thinking 设置。

---

## 配置排查流程图

```
调用报错？
  │
  ├─ "data retention mode 'default' is not available"
  │    → 没做 opt-in，执行 put-account-data-retention
  │
  ├─ "Retry your request with an inference profile"
  │    → 没用 global. 前缀
  │
  ├─ "temperature/top_p/top_k is deprecated"
  │    → 删除采样参数
  │
  ├─ "thinking.type.disabled is not supported"
  │    → 删除 thinking 字段，让模型自行 adaptive
  │
  ├─ "thinking.type.enabled is not supported"
  │    → 升级 Claude Code 或改用 thinking.type.adaptive
  │
  └─ 调用成功但输出为空/只有 thinking
       → 正常，增大 max_tokens
```

---

## Fable 5 与 Mythos 5 的关系

| | Fable 5 | Mythos 5 |
|---|---|---|
| 定位 | 带内置安全护栏的通用版 | 无限制的完整版 |
| 开放范围 | 公开可用（需开通 provider_data_share） | 仅限经审核的客户（vetted customers） |
| 护栏机制 | 敏感领域（网络安全、生物、化学、健康）的高风险 prompt 会被路由到 Opus 4.8 处理 | 无此路由，面向漏洞挖掘、药物设计等双重用途场景 |
| 规格 | 相同：1M 上下文 / 128K 输出 / adaptive thinking |

**简单说：** 日常用 Fable 5 就是用上了 Mythos 级的能力，只在那几个敏感领域会触发降级路由。

---

## 定价对比

| 模型 | 输入（每百万 tokens） | 输出（每百万 tokens） |
|------|---------------------|---------------------|
| Fable 5 | $10 | $50 |
| Opus 4.8 | $5 | $25 |
| Sonnet 4.6 | - | - |

Fable 5 比 Opus 贵一倍，但能力层级高一档。

---

*最后更新：2026-06-11*
