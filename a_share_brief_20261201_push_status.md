# 本次飞书推送记录

- 报告：`a_share_brief_20261201.md`，生成日期2026-12-01，盘前，信息截至北京时间08:37。
- 目标：汪剑锋，`ou_f051f2542035a8735e327c5ec7fc9ec9`；指定应用`cli_ab878280c2f85bf8`；要求机器人身份。
- 结果：未发送。应用身份核验及发送预检均在本地配置阶段失败，不是接收人拒收或网络不可达；未获得消息ID或接口成功确认。
- 身份核验：`lark-cli whoami --as bot`退出码3，`error.type=config`，`error.subtype=not_configured`。
- 发送预检：`lark-cli im +messages-send --as bot --user-id ou_f051f2542035a8735e327c5ec7fc9ec9 --markdown @a_share_brief_20261201.md --idempotency-key a20261201-003037-f051f254-01 --dry-run`。
- 预检返回：`ok=false`、`identity=bot`、退出码3、`not configured`。
- 本次固定幂等键：`a20261201-003037-f051f254-01`。如恢复配置后重试本次发送，沿用此键；CLI文档只保证1小时内去重，超过该期限须先核对是否已有成功记录。
- 因无法确认指定应用，未调用真正发送；未改用用户身份，未发送给其他个人或群，未新建应用或自动化任务。
- 后续条件：当前执行环境需恢复或绑定指定应用的有效机器人配置。此前连接测试成功不代表本环境已加载该配置。无需重新确认同一接收人及报告类型。
