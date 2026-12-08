# 一趟存几样，第二下补截屏

存入的客户端（现在是 iPhone 上那颗键）一趟可以带上两样：看着的网页，和剪贴板里另有的一段字。同样的东西 10 分钟内再按一下，不重复存，截一张当前的屏补进刚才那一条。这一页把 [`openapi.yaml`](openapi.yaml) 里分在几处的规矩排成一趟的先后；字段和答复以 `openapi.yaml` 为准。

都是加的：已有的字段、码、句子一个不改。不带新字段的请求，答复和以前一样（重复时最多多一个 `attach_to`，不认识的客户端不读它）。

## 1. 先发指纹，没见过才发字

- 存入请求（`POST /v1/items`，`kind: link`）不带那段字，只带它的指纹 `clip_key`。算法和样例在 `x-shared-rules.clip_key`：对「随后会当 `clip_text` 发上来的那个字符串」的 UTF-8 字节算 SHA-256，64 位小写十六进制。算的和发的是同一串，一字不差；核心收到字以后对收到的那一串原样再算，不去空白、不归一。
- 答复多一项 `clip`：`already`＝这个指纹核心见过，它当时记着的那一条还在世，不用发；`wanted`＝不是这样，请发上来。指纹什么时候记下，见第 3 节和 `openapi.yaml` 里补字那一段。`wanted` 不等于「没有哪一条带着这段字」：指纹开始记之前存的文字条目、只差空白的同一段字，第一次答 `wanted`，到补字那一步才答 `already`（什么都不多存）。`status`、`item_id`、`message_key`、`message` 照链接那一样的结果给。

| 链接 | 指纹 | 存入的答复 | 客户端接着 |
|---|---|---|---|
| 新的 | 没见过 | 201 `saved`、`clip: wanted` | 发字（第 3 节）→ 进这一条的 `clip_text` |
| 新的 | 见过 | 201 `saved`、`clip: already` | 不发 |
| 存过 | 见过 | 200 `duplicate`、`clip: already`，够条件时带 `attach_to` | 不发字；有 `attach_to` 就补图 |
| 存过 | 没见过 | 200 `duplicate`、`clip: wanted`，不带 `attach_to` | 发字 → 那一条存进来不到 10 分钟、还没带字，就进那一条；否则存成它自己的一条文字，答复带 `clip_item_id` |

- **没换过的旧剪贴板，字最多出设备一次。** 包括「先单独存成过一条文字、后来和网页一起按」：存文字条目时指纹就记下了。带着那段字的条目删掉或到期之后不再算「见过」，同一段字会再发一次。
- 剪贴板里是一个网址时，按一段字认，不和链接条目互认。
- 剪贴板是这一趟唯一的东西：照原来的做，`kind: text`／`link` 直接存，不带 `clip_key`。存一条文字，它的字已经是某条在世条目的 `clip_text` → `duplicate`，`item_id` 是带着它的那一条。
- 客户端先拦两种，拦下的连指纹也不发，链接照存：像密码、验证码的（`x-shared-rules.secret_like`）；超过 `clip_text_max_chars` 的（不截断，整段不存）。
- `clip_key`、`clip_text` 不进日志，不出现在报错的句子里。

## 2. 核心怎么说「这是重复，可以补进上一条」（`attach_to`）

答复是 `duplicate`、这一趟没有新东西要存（`clip` 不是 `wanted`）、那一条是链接或文字，并且它正是这台设备上一趟终局答复指的那一条（`Device.last_save.item_id`）、上一趟的结果是 `saved`／`duplicate`／`attached`、离上一趟不超过 `attach_window_minutes` → 答复里加 `attach_to`，值是那一条的 id。

- 钟是核心的。每一趟终局答复都把这台设备的「上一趟」改成这一趟。所以隔了 10 分钟以上再按同一样：这一下没有 `attach_to`，紧接着再按一下才有。
- 答了 `clip: wanted` 的那一趟不给 `attach_to`：这一趟还在存新东西。字补上之后，设备上记的仍是链接那一条，再按一下补图补到它上面。
- 客户端拿到 `attach_to` 才截屏 → `POST /v1/assets` → `PUT` → `complete` → `POST /v1/items/{id}/attachments`。

## 3. 补一张图，或补那段字（`POST /v1/items/{id}/attachments`）

请求体恰好一项：`{asset_id}` 补图，`{clip_text}` 补字。

**谁能补、补到哪一条**（图和字同一条规矩）：任何档位的设备，只能补到这台设备上一趟终局答复指的那一条，而且在 `attach_window_minutes` 之内。那个 id 就是同一趟存入答复里的 `attach_to`（补图）或 `item_id`（补字）。别的 id（别人的、不存在的、过了时限的、不是上一趟的）、那一条已经不在世、往不是链接或文字的条目上补图、往不是链接的条目上补字 → 一律 403 `forbidden`，同一句话，不透露那一条在不在。

**补图**

| 情形 | 答复 |
|---|---|
| 补上了 | 201 `added`，带 `asset_id` 和这一条的 `attachment_ids`；设备的 `last_save` 记成 `attached` |
| 同一张图再补一次（新的 key） | 200 `already`，什么都不多写 |
| 图不在了／还在传／放不下 | 400，句子是 `POST /v1/items` 对这三种现成的那三句 |
| 不是图片四种类型之一 | 400 |
| 这一条已有 `item_attachments_max` 张 | 200 `full`：不算错，什么都不加，不改设备的 `last_save`。同一个 `asset_id` 可以直接拿去另存一条（`POST /v1/items`，`kind: image`） |

附图在它的条目在世时算进存储额度，一张图不管被几处引用只算一次。

这个接口自己不答 409。带 `Idempotency-Key` 的请求上 409 `conflict` 只有一个意思：同一把 key 的那一次还在处理中；不是「满了」，也不是「这次没成」。

存入时直接带图（`POST /v1/items` 的 `attachment_ids`）遇上 `duplicate`：和重复时别的一样，什么都不加，图也不加；要补走 `attach_to`。

**补字**

1. 去掉首尾空白后是空的、或超过 `clip_text_max_chars` → 400。
2. 这个人在世的条目里，已有一条文字的正文、或一条的 `clip_text` 和它是同样的字（判重和存文字一样，不计空白的差别）→ 200 `already`，什么都不存，只记指纹。
3. 否则存下，201 `added`：那一条是存进来不到 `attach_window_minutes` 的、还没有 `clip_text` → 进它的 `clip_text`；不然存成它自己的一条文字（和 `POST /v1/items` 存文字是同一回事），答复带 `clip_item_id`。
4. 补字是同一趟的后半：成败都不改 `last_save`。
5. 这个请求没成（断网、超时、报错）：链接那一条已经在，字没进，指纹没记。再按一下：链接答 `duplicate`、`clip: wanted`，字这回发上来，照第 3 条落位。

## 4. 读的一边

- `Item.attachment_ids`：先补的在前，没有时是 `[]`；每张图用 `GET /v1/assets/{id}` 换下载地址。
- `ItemDetail.clip_text`：和 `body` 分开显示，它不是网页的字。
- 导出里条目带 `clip_text` 和 `attachment_ids`，图在 `files` 里；指纹不导出。
- 给助手的上下文（`ItemContext.item`）带 `clip_text` 和 `attachments`。

## 5. 设备上记什么

见 [`last-save.md`](last-save.md)：`LastSave.result` 多一个 `attached`；`Device.last_failed` 单留最近一次没存成的。
