# 第3章：龙虾（OpenClaw）实战案例

## 1. 案例来源

- 官方 Showcase：<https://docs.openclaw.ai/start/showcase>
- 社区用例：<https://github.com/hesamsheikh/awesome-openclaw-usecases>

## 2. 典型场景（精选）

1. PR 自动评审并回传 Telegram
2. 本地库存/酒窖 CSV 智能管理
3. 电商下单自动化（Browser）
4. Slack 自动客服 + 告警转发
5. 电话语音助手（Voice Bridge）
6. 多源技术资讯日报
7. 会议纪要自动分发到 Jira/Linear/Todoist
8. 家庭日历与家务协同
9. Second Brain 知识库
10. 本地 CRM 自动化

## 3. 落地模板

- 目标定义（成功标准）
- 输入源定义（数据来源）
- 动作链路定义（抓取→处理→输出）
- 安全边界定义（人工确认点）
- 指标定义（准确率/节省时间）

## 4. 安全提醒

!!! warning "第三方技能先审计"
    社区技能是“可用资源”，不是“默认可信”。
    涉及支付、删除、外发、系统控制的动作必须人工确认。

## 5. 实操案例：给视频验收会话配置单个查回工具

内容团队已提交视频生成，验收员只有原任务 ID，负责核对成片。把工具范围放在 OpenClaw 的 MCP 配置里，再用探测结果核对可见工具。下面用 Maestro MCP 演示这一做法。

使用 OpenClaw `2026.6.8` 和 Maestro MCP `2026.12.15.0`。按连接文档装好 MCP 包，把示例中的命令路径改成已安装的 `mcp-maestro` 可执行文件。让启动 OpenClaw 的进程能解析 `ACEDATACLOUD_API_TOKEN` 环境变量。配置保留变量引用，验收消息只需要原任务 ID。

```bash
openclaw mcp set maestro-review '{"command":"/absolute/path/to/mcp-maestro","env":{"ACEDATACLOUD_API_TOKEN":"${ACEDATACLOUD_API_TOKEN}"},"toolFilter":{"include":["maestro_get_task"]}}'
openclaw mcp probe maestro-review --json
```

查看返回中的 `tools` 数组，它应只含 `maestro-review__maestro_get_task`。在这个版本也可以直接用 jq 判断。

```bash
openclaw mcp probe maestro-review --json |
  jq -e '.tools == ["maestro-review__maestro_get_task"]'
```

| 探测结果 | 接下来检查什么 |
| --- | --- |
| 一项且名称正确 | 开一个验收会话，按原任务 ID 查询 |
| 空数组或探测失败 | 检查 CLI 与 Gateway 是否读取同一份配置，以及 MCP 命令路径和环境变量引用 |
| 多出生成工具 | 先确认会话使用的服务器别名，再检查 `toolFilter.include` 是否只保留查询工具 |

验收时，运行中的任务沿用同一个 ID 查询。失败时记录状态，由制作人员判断是否重试。成功时核对返回的成片链接，再人工检查字幕、画幅和内容。团队可用自己的任务 ID 和工具探测结果复核整个交接。

在隔离配置中，探测只返回一个名称。用本机模拟接口检查了同一 ID 的运行中、成功和失败三种回执。本例供稿方是维护 Maestro MCP 的 Ace Data Cloud 团队，实际媒体处理通过按量计费的 API 完成。

[OpenClaw MCP CLI](https://docs.openclaw.ai/cli/mcp) · [Maestro 连接文档](https://docs.acedata.cloud/en/mcp/maestro)
