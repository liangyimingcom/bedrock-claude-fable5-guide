# Bedrock 开通 Claude Fable 5 — 完整配置指南

> 实测验证的配置流程，照着走 5 分钟跑通。

## 背景

Claude Fable 5 是 Anthropic 当前最强模型（Mythos 级），面向最难的推理和长程自主任务。在 Amazon Bedrock 上使用时，由于它强制要求 30 天数据保留（`provider_data_share`），与 Bedrock 默认的零数据保留（ZDR）模式冲突，直接调用会报 400 错误。

**必须先做账户级数据保留 opt-in 才能调用。**

## 快速开始

### 前置条件

- AWS CLI 已配置好凭证（IAM/SSO/Access Key）
- 有 `bedrock:InvokeModel`、`bedrock:InvokeModelWithResponseStream` 权限
- Claude Code ≥ v2.1.170（用 `claude update` 升级）

### Step 1：开启数据保留 opt-in（账户级，一次即可）

#### 方式一：AWS CLI

```bash
# 查看当前状态
aws bedrock get-account-data-retention --region us-east-1

# 开启 provider_data_share
aws bedrock put-account-data-retention --region us-east-1 --mode provider_data_share
```

#### 方式二：awscurl（SigV4 签名）

```bash
awscurl --service bedrock --region us-east-1 \
  -X PUT \
  -H "Content-Type: application/json" \
  -d '{"mode": "provider_data_share"}' \
  https://bedrock.us-east-1.amazonaws.com/data-retention
```

#### 方式三：Python + boto3 SigV4

```python
import boto3
from botocore.auth import SigV4Auth
from botocore.awsrequest import AWSRequest
import requests

session = boto3.Session(region_name='us-east-1')
credentials = session.get_credentials().get_frozen_credentials()

url = "https://bedrock.us-east-1.amazonaws.com/data-retention"
data = '{"mode": "provider_data_share"}'

request = AWSRequest(method='PUT', url=url, data=data, headers={'Content-Type': 'application/json'})
SigV4Auth(credentials, 'bedrock', 'us-east-1').add_auth(request)

response = requests.put(url, headers=dict(request.headers), data=data)
print(f"Status: {response.status_code}")
print(f"Response: {response.text}")
```

### Step 2：冒烟测试（验证模型可调用）

```bash
aws bedrock-runtime invoke-model --region us-east-1 \
  --model-id global.anthropic.claude-fable-5 \
  --cli-binary-format raw-in-base64-out \
  --body '{"anthropic_version":"bedrock-2023-05-31","messages":[{"role":"user","content":"hi"}],"max_tokens":16}' \
  /tmp/out.json && cat /tmp/out.json
```

或使用 `converse` API：

```bash
aws bedrock-runtime converse --region us-east-1 \
  --model-id "global.anthropic.claude-fable-5" \
  --messages '[{"role":"user","content":[{"text":"只回复OK"}]}]' \
  --inference-config '{"maxTokens":20}'
```

> ✅ 返回 JSON 中含 `"model":"claude-fable-5"` 即开通成功  
> ❌ 仍报 `data retention mode 'default' is not available` 即未生效

### Step 3：配置 Claude Code（~/.claude/settings.json）

```bash
# 先备份
cp ~/.claude/settings.json ~/.claude/settings.json.bak-$(date +%Y%m%d-%H%M%S)
```

**最小配置：**

```json
{
  "env": {
    "CLAUDE_CODE_USE_BEDROCK": "1",
    "AWS_REGION": "us-east-1",
    "ANTHROPIC_MODEL": "global.anthropic.claude-fable-5[1m]"
  },
  "modelOverrides": {
    "claude-fable-5": "global.anthropic.claude-fable-5",
    "claude-opus-4-8": "us.anthropic.claude-opus-4-8",
    "claude-sonnet-4-6": "us.anthropic.claude-sonnet-4-6"
  }
}
```

**用 jq 安全修改（不破坏其他字段）：**

```bash
cd ~/.claude
jq '.env.CLAUDE_CODE_USE_BEDROCK = "1"
  | .env.ANTHROPIC_MODEL = "global.anthropic.claude-fable-5[1m]"
  | .env.AWS_REGION = "us-east-1"' settings.json > tmp && mv tmp settings.json
jq empty settings.json && echo "JSON 合法"
```

### Step 4：认证方式（二选一）

| 方式 | 说明 |
|------|------|
| **Bedrock API Key**（最简单） | 在 Bedrock 控制台生成，设置环境变量 `AWS_BEARER_TOKEN_BEDROCK` |
| **标准 AWS 凭证** | IAM Access Key / IAM Role / SSO 均可，需 `bedrock:InvokeModel` + `bedrock:InvokeModelWithResponseStream` 权限 |

### Step 5：重启验证

环境变量在进程启动时读取，**必须完全退出再重启 Claude Code**。

```
# 重启后执行
/status    → 应显示 Fable 5 · Amazon Bedrock
/model     → 可切换各模型
```

## 关闭（回到零保留）

```bash
aws bedrock put-account-data-retention --region us-east-1 --mode none
```

或：

```bash
awscurl --service bedrock --region us-east-1 \
  -X PUT \
  -H "Content-Type: application/json" \
  -d '{"mode": "none"}' \
  https://bedrock.us-east-1.amazonaws.com/data-retention
```

> ⚠️ 关闭后 Fable 5 **立即不可用**（重新报 400）。若 Claude Code 默认模型是 Fable 5，先 `/model` 切到 Opus，否则会话卡住。  
> ⚠️ 关闭不追溯：已保留的数据仍按 30 天策略走完，不会被删除。

## 数据共享风险说明

| 维度 | 说明 |
|------|------|
| **保留什么** | 经 Fable 5 的全部输入 + 输出，最长保留 30 天 |
| **给谁、做什么** | 共享给 Anthropic 做滥用检测，**可能人工审阅** — prompt 中的代码、密钥、客户数据、PII 全部在范围内 |
| **作用域** | 整个 AWS 账户：账户下所有机器、所有用户的 Fable 5 流量都适用 |
| **跨区存储** | `global.` 推理配置全球路由，保留数据存储在请求落地的目的区域 |
| **不受影响的模型** | 仅 Fable 5（及 Mythos 级）受此约束；Opus 4.8 / Sonnet 4.6 / Haiku 4.5 仍是默认零保留 |

## 速查表

| 项目 | 值 |
|------|------|
| 模型 ID（Claude Code settings.json） | `global.anthropic.claude-fable-5[1m]` |
| 模型 ID（裸 API / SDK） | `global.anthropic.claude-fable-5` |
| 可用 inference profile | `global.` 和 `eu.`（无 `us.` / `apac.`） |
| 数据保留模式 | 必须 `provider_data_share` |
| 采样参数 | temperature / top_p / top_k **全部禁用** |
| 1M 上下文 | 默认开启，无需 flag；`[1m]` 仅用于 Claude Code 配置 |
| thinking（API） | 默认即 adaptive，无法关闭（显式 disabled 会 400） |
| Claude Code 最低版本 | ≥ v2.1.170 |

## 参考来源

- [飞书文档：Bedrock 开通 Claude Fable 5](https://amzn-chn.feishu.cn/wiki/ZVIRwXRpEiGWT8k0ONocyjBancb)（曹豹 caobao@ Gaming SA North）
- [微信公众号：把 Claude Code 切到 Fable 5：实测验证的 Bedrock 配置全流程](https://mp.weixin.qq.com/s/8Rga2rirXLVF2sK1vKFxig)（大卫AI，2026-06-10）

## License

MIT
