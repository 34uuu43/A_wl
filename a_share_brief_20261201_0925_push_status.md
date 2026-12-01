# 本次飞书推送记录

- 执行开始：2026-12-01北京时间09:25:32；报告为盘中版，行情截至09:31:47。
- 实际报告：`a_share_brief_20261201_0925.md`。
- 唯一接收人：汪剑锋，`ou_f051f2542035a8735e327c5ec7fc9ec9`。
- 指定应用：`cli_ab878280c2f85bf8`；指定身份：机器人。
- 本次结果：未发送，失败发生在本地配置核验及发送预检阶段。
- `lark-cli whoami --as bot`返回退出码3，`error.type=config`、`error.subtype=not_configured`，不能确认指定应用。
- 以实际报告内容执行发送预检：`lark-cli im +messages-send --as bot --user-id ou_f051f2542035a8735e327c5ec7fc9ec9 --markdown @a_share_brief_20261201_0925.md --idempotency-key a20261201-012532-f051f254-01 --dry-run`。
- 预检返回退出码3、`ok=false`、`identity=bot`、`error.type=config`、`error.subtype=not_configured`、`message=not configured`。
- 未获得消息ID或接口成功确认；因未确认指定应用，未调用真正发送。不是已经验证的网络故障或收件人拒收。
- 本次重试固定使用幂等键`a20261201-012532-f051f254-01`，与上一执行不同。CLI文档去重有效期为1小时，超过期限需先检查是否有成功记录。
- 未改用用户身份，未发送给其他个人或群，未创建新应用或额外自动化任务。
- 恢复条件：当前执行环境加载或绑定指定应用的有效机器人配置；此前连接测试成功不能证明本环境已有配置。保留既有接收人、报告类型及机器人发送授权，无需重新确认这些内容。
