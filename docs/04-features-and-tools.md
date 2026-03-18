# Slack MCP Server — 功能与工具说明

本文档描述 Slack MCP Server 提供的工具（Tools）与资源（Resources），便于在 Cursor 或其他 MCP 客户端中使用。

---

## 一、Tools（工具）

### 消息与频道


| 工具名                               | 说明                                                                                       |
| --------------------------------- | ---------------------------------------------------------------------------------------- |
| **conversations_history**         | 按频道或 DM 拉取历史消息。支持 `#channel`、`@某人` 写法，可按时间范围（如 1d、7d、30d）或条数、分页。                         |
| **conversations_replies**         | 按 `channel_id` 和 `thread_ts` 拉取某条消息的整条回复串（thread）。                                       |
| **conversations_search_messages** | 按关键词、频道、用户、时间等条件搜索消息。**注意**：使用 Bot Token（xoxb）时不可用。                                      |
| **conversations_unreads**         | 拉取所有未读消息。支持按类型（DM / 群组 DM / 内部频道等）过滤，可只查 @ 提及。使用 User Token 或浏览器会话时可用；Bot Token 不可用。     |
| **conversations_mark**            | 将某频道或 DM 标记为已读。需设置环境变量 `SLACK_MCP_MARK_TOOL=true` 或 `1` 后才会启用。                           |
| **conversations_add_message**     | 在指定频道、DM 或 thread 中发送消息。**默认关闭**，需通过环境变量 `SLACK_MCP_ADD_MESSAGE_TOOL` 开启；可限制仅在指定频道允许发消息。 |


### 频道与用户列表


| 工具名               | 说明                                        |
| ----------------- | ----------------------------------------- |
| **channels_list** | 列出频道：公开频道、私密频道、DM、群组 DM；支持按类型、排序与分页。      |
| **users_search**  | 按姓名、邮箱、显示名搜索用户，返回用户信息及 DM channel ID（如有）。 |


### 反应与附件


| 工具名                     | 说明                                                             |
| ----------------------- | -------------------------------------------------------------- |
| **reactions_add**       | 给某条消息添加 emoji 反应。与发消息共用开关（`SLACK_MCP_ADD_MESSAGE_TOOL`），可限制频道。 |
| **reactions_remove**    | 移除某条消息上的 emoji 反应。权限与 `reactions_add` 相同。                      |
| **attachment_get_data** | 获取消息附件的原始数据（如下载、预览等）。                                          |


### 用户组（User Groups）


| 工具名                         | 说明                                                                       |
| --------------------------- | ------------------------------------------------------------------------ |
| **usergroups_list**         | 列出工作区内所有用户组（子团队）。                                                        |
| **usergroups_create**       | 创建新用户组（名称、handle、描述等）。需 OAuth scope：`usergroups:write`。                  |
| **usergroups_update**       | 更新用户组元数据（名称、handle、描述、默认频道等）。需 OAuth scope：`usergroups:write`。           |
| **usergroups_users_update** | 更新用户组成员（替换为指定的一批 user id）。需 OAuth scope：`usergroups:write`。              |
| **usergroups_me**           | 查看当前用户所在的用户组，或加入/退出某个用户组。需 `usergroups:read`，加入/退出还需 `usergroups:write`。 |


---

## 二、Resources（资源）

MCP 资源通过 URI 访问，可获取工作区的频道与用户目录。


| 资源 URI                    | 格式  | 说明                                                |
| ------------------------- | --- | ------------------------------------------------- |
| **slack://****/channels** | CSV | 当前工作区频道目录，包含：id、name、topic、purpose、memberCount 等。 |
| **slack://****/users**    | CSV | 当前工作区用户目录，包含：userID、userName、realName 等。          |


将 `<workspace>` 替换为你的 Slack 工作区标识（如团队域名或配置中的 workspace 名）。

---

## 三、特性摘要

- **频道与用户写法**：支持 `#channel`、`@username` 等，无需记忆 channel/user ID。
- **Smart History**：按时间范围（1d、7d、30d、90d）或消息条数拉取历史，支持分页。
- **未读**：统一拉取未读、按类型过滤、可选仅 @ 提及；依赖 User/浏览器 token，Bot 不可用。
- **安全开关**：发消息、加反应、标记已读等写操作默认关闭，需通过环境变量显式开启。
- **覆盖范围**：支持公开/私密频道、DM、群组 DM、thread。
- **缓存**：用户与频道信息会缓存在本地，加快后续请求。

---

## 四、相关文档

- [01-authentication-setup.md](01-authentication-setup.md) — 认证与 Token 配置
- [02-installation.md](02-installation.md) — 安装方式
- [03-configuration-and-usage.md](03-configuration-and-usage.md) — 配置与使用（含环境变量）

