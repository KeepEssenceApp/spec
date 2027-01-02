# contract：接口契约

[`openapi.yaml`](openapi.yaml) 是接口的唯一来源，手写的 OpenAPI 3.1。核心和各客户端都照它做；接口不在别处定。

## 里面有什么

| 部分 | 内容 |
|---|---|
| `paths` | 三组接口：攒存、读、助手。另有授权服务器（`/oauth/*`、`/.well-known/*`）、助手端点（`/mcp`）、公开的月历图（`/c/*`） |
| `x-tier` | 客户端接口需要的权限档：`save`（只存入）、`read`（读）、`manage`（管理） |
| `x-mcp-tool` | 标了它的助手接口同时是 MCP 工具，输入输出相同。`x-mcp-readonly` 是只读工具 |
| `x-key` | 标了它的接口也认钥匙：`writer`（两种钥匙都能调）或 `analyzer`（只有解读钥匙）。没标的，钥匙一律 403。`x-key-switch` 是还得开着的那个开关；`x-key-action` 是这次调用在钥匙的使用记录里记成什么；`x-mcp-description` 是这个接口作工具时给来者看的说明 |
| `x-switches` | 三个开关和各自的缺省：复制钥匙、解读钥匙可以删一条、用钥匙删的留标题。缺省都是关，各占一行 |
| `x-error-codes` | 全部错误码 |
| `x-limits` | 全部数字：寿命、认领期限、大小上限、合并通知的等待时间等 |
| `x-shared-rules` | 各客户端共用的规则，只有这一份：像密码的内容怎么识别、剪贴板那段字的指纹怎么算、存入完的那一句话、判定的叫法、通知的措辞、开场话。核心经 `GET /v1/meta` 发给客户端 |

## 版本

契约的大版本号就是路径里的 `/v1`。各模块（core、web、extension、agents、ios）的大版本号和它对齐。有破坏性改动时出 `/v2`，所有模块一起升大版本；旧版本一直认，直到走完弃用步骤（规则 C4）。

## 和规格的出入

写契约时定下的，规格里没有或不一样的地方：

| 项 | 契约的做法 | 原因 |
|---|---|---|
| 登录 | `POST /v1/auth/email-codes`、`POST /v1/auth/sessions`：受邀邮箱收验证码，登录的设备是管理档 | 规格只说「登录直接得到管理档」，没写怎么登录 |
| 短码轮询 | 建短码时另给一个 `poll_secret`，轮询时带上 | 短码会显示在屏幕上，不能凭它取到凭据 |
| 接入助手 | 没有 `POST /v1/assistants`。助手用钥匙接入（`POST /v1/keys`）。之前的两条路原样留着：经允许页（`/oauth/authorize` → `/v1/oauth/requests/*`），和 `POST /v1/assistants/credentials` 的接入凭据 | 规则 B8、D9：钥匙由用户自建，固定、可单独撤销；之前的路照常可用，不主推（规则 C4） |
| 钥匙 | `GET`、`POST /v1/keys`，`PATCH`、`DELETE /v1/keys/{id}`，`POST /v1/keys/{id}/copy`，`GET`、`DELETE /v1/keys/{id}/activity`，`DELETE /v1/keys/{id}/activity/{entry_id}`；安全方案 `key`；39 个接口标了 `x-key`，其中 27 个客户端接口因此也成了 MCP 工具；`Assistant` 加 `key_id`、`client_name`、`status`；`Device` 加 `key_id`；数据下载（`Export`）加 `keys`；`GET /llms.txt`；错误码 `key_revoked`（`x-error-codes`）；`KeyAction` 加两个取值 `blocked`、`tried_after_revoke`。规则见 [techspec](../product/techspec.md#12-固定钥匙) | spec#66。一把解读钥匙同时是一只助手，所以它的活照旧走助手那一套；每把能用的钥匙在 `GET /v1/devices` 里也有一项，老的客户端看得到、撤得了（规则 B9）；撤掉的钥匙留在 `GET /v1/keys` 里（`revoked_at`），到它的使用记录一行不剩为止。原先待定的几项都定了，记在 techspec 12.9。`key_revoked` 和 `KeyAction` 的那两个取值是 spec#119 加的：撤掉的钥匙再拿来连，401 的码单分出来；被挡住的和撤掉后还来连的，在使用记录里各留一行。什么时候回这个码、什么时候记这两行，见 techspec 12.5、12.7 |
| 设备分组 | `GET /v1/device-groups`、`PATCH`、`DELETE /v1/device-groups/{id}`、`POST /v1/device-groups/stale/revoke`；登录请求加可选的 `previous_credential` | 设备页要把同类型同名的并成一行、把很久没用的一次撤掉。`GET /v1/devices` 照旧一台一台列，已发出的客户端照旧用它；多出来的只有钥匙那几项（上一行） |
| 深挖队列 | 加了 `GET /v1/deep-read-queue`；另加只读的 `GET /v1/deep-read-queue/{item_id}`，读队列里的一条 | 笔记页要列出队列。列表不分页，只返回最新的一批；直达某一条时要能单独读到它的行和状态，而 `PUT` 会把不在队列里的条目加进去，不能拿来读 |
| 开场话先看 | 加了只读的 `GET /v1/deep-dive-requests/preview`（`previewDeepDive`）：给条目和助手，回的和 `POST /v1/deep-dive-requests`（`startDeepDive`）同一刻会回的一样（助手名、开场话、`open_url`、`entry`），只读：不记深挖登记，不动队列里那一条的 `went_at`、`went_to`，不算动静。`startDeepDive` 的形状没动，说明里写明它就是登记「去过」的那一下 | 页面要在用户真去之前先把开场话摆出来，去了才登记；原来只有 `startDeepDive` 一个调用，一调就登记。开场话只由核心拼，客户端不照 `x-shared-rules` 自己拼，同一条规则不在两处各拼各的（spec#111） |
| 条目的笔记 | `GET /v1/notes` 加了可选的 `item_id`，只返回这条条目交回的笔记；`NoteSummary` 每一篇都带 `item_id`（没有来源条目时是 `null`）；同一时间的笔记按 id 排，带不带 `q`、`item_id` 都一样 | 条目页和队列行要链到这条条目的笔记；原来只有 `GET /v1/notes/{id}` 的 `origin.item_id` 读得到这层关系，从条目找不到笔记 |
| 条目上的对话 | `GET`、`POST`、`DELETE /v1/items/{id}/thread`，`POST /v1/items/{id}/thread/{turn_id}`；`ItemDetail.can_chat`；上限 `ask_per_user_per_day`、`ask_question_max_chars`、`thread_history_max_turns`。提问这一个调用等模型，是「调用不等待模型」唯一的例外。规则见 [条目上的对话](../product/item-thread.md) | 用户在条目页上就这一条问内置助手，对话留在这一条上（规则 D6 的例外）。只有内置助手答，没有点名别的助手的参数，也没有不存对话的那条路 |
| 笔记是哪一问 | `NoteSummary` 和 `Note` 各加一项 `question`（字符串，可空、可没有）：这篇笔记是从条目上的对话里哪一问存下来的，换行压成一格，不带前缀。不是从对话里存的笔记没有这一项；旧的核心不发。正文不变，开头照旧是那一问 | 同一条上从对话存的几篇笔记，标题都是条目标题，列表上分不开。`excerpt` 是正文压成一行后的开头，问和答之间切不出边界；客户端不该去认正文的写法 |
| 删笔记 | 加了 `DELETE /v1/notes/{id}`（`deleteNote`）：用户删掉自己的一篇笔记，马上消失，不能恢复。管理档、回 204、不带 `Idempotency-Key`，照 `deleteItem` 的写法；没有这一篇（从没有过、是别人的、已经删过）回 404，所以同一篇删第二次是 404。只认设备凭据：没标 `x-key`，钥匙一律 403，也不是 MCP 工具。删了之后 `listNotes`、`getNote`、`exportData` 和助手的查找里都没有它，它带的文件不再算它的，存它时按 `Idempotency-Key` 留的那份回答跟着删（同一把钥匙重发，算新存一篇）。它出自的条目不动。各条目上的对话，问和答的字不动，指着这篇的两处拿掉：记下这篇的那一问 `note_id` 变回空，那一答可以再存成笔记；读过这篇的回答，`read.notes` 里它那一整项拿掉，编号和标题都不留。反过来，删条目、条目到期都不连带删笔记 | spec#125，对话和那份回答的几句照 spec#128 改过。原来 `/v1/notes/{id}` 只有读：条目删掉以后，从它记下的笔记还带着那一条的标题和地址，用户去不掉。助手能做的事以规则 D7 为准，那里没有删笔记，所以不给钥匙 |
| 状态行 | 加了 `GET /v1/status`：状态行和「设置」入口上的红「!」从它的答复算出来 | 规格把它和数量放在一起，这里分开 |
| 汇总的上下文 | `GET /v1/assistant/digests/{day}/context` | 汇总的活不是一个条目 |
| 助手查找 | `GET /v1/assistant/search`（工具 `search_digests_and_notes`） | 规格写了「助手可以在每日摘要和笔记里按文字查找」，没给接口 |
| 设备最近一次存入 | `Device` 加了 `last_save`：这台设备最近一次存入的终局答复（存了／存过／被拒和原因短词）。每个短词对人意味着什么见 [`last-save.md`](last-save.md) | 存入是在别处（分享面板、快捷指令）按下的，网页要能说出那一次的结果；原来只有 `last_used_at`，说不出成没成 |
| 最近一次没存成 | `Device` 加了 `last_failed`：这台设备最近一次被拒的存入（时刻、种类、原因短词）。后面的成功不盖它，后面的失败才盖 | `last_save` 只留最近一次，先没存成、接着又存成了另一样，前一次的失败就看不到了 |
| 改名的上限 | `Device` 加了 `name_max`（整数，每一项都有）：这一项的名字最多几个字，`PATCH /v1/devices/{id}` 超过它回 400。`POST /v1/keys` 建的钥匙那一项（存入钥匙自己那一项、解读钥匙的那只助手）是 `key_name_max_chars`，别的都是 60：设备（算作存入钥匙的也是），和不是钥匙的助手。两个上限都是原来就有的，这里只是说出来。`GET /v1/devices` 的回应带一个例子，三种各一项 | `POST /v1/keys` 建的存入钥匙那一项和之前接入的只存入档设备那一项，从别的字段分不开，上限却不一样。页面的改名框照这个数限，不自己认是哪一种；不读它的客户端照旧 |
| 一趟存几样、补截屏 | `SaveRequest` 加 `clip_key`、`attachment_ids`，`SaveResult` 加 `clip`、`attach_to`；新接口 `POST /v1/items/{id}/attachments`；`Item.attachment_ids`、`ItemDetail.clip_text`。一趟的先后见 [`save-several.md`](save-several.md) | 一趟要能带上网页和剪贴板里的字，存成一条；同样的东西再按一下不重复存，补一张截屏。剪贴板的字先发指纹，核心没见过才发字 |
| 上传地址 | `upload_url` 指向核心自己，带签名和期限 | 效果同预签名地址；不需要另配 R2 的访问密钥 |
| 月历图 | 只有 SVG | PNG 还没做 |
| 提醒 | 没有「有活了」的接收地址 | 规则 D2 写的是「可以」，v1.0 先不做 |
| 用词 | 字段里叫 `credential`，不叫 token；钥匙叫 `key` | 词表的「不用的词」 |

## 校验

```
npx @redocly/cli lint contract/openapi.yaml
```

契约里的例子（`examples`）也照它的 schema 校验，但不合只出一条警告（`no-invalid-media-type-examples`），退出码照样是 0，CI 也照样绿。改了例子或例子用到的 schema，要读输出：末尾没有「You have N warning」才算过。
