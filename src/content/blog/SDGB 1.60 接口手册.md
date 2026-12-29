---
title: "某游戏的神秘API和服务器校验"
description: "SDGB"
pubDate: 2025-12-09
categories: ["折腾笔记"]
tags: ["逆向", "舞萌DX"]
---

# SDGB 1.60 接口手册

对接 SDGB 1.60 的 Title Server 时，没有官方文档，服务端还存在大量「软校验」：返回 HTTP 200 甚至 `returnCode=1` 却静默回滚整包数据，或者漏传一个分页上限字段就直接给空列表。本文基于 `Assembly-CSharp.dll` 核验与实服抓包记录，按职责梳理核心 API 的用途、请求/响应要点与服务端硬限制。

---

## 一、通用传输层规则

所有业务接口共用同一套封装与会话机制：

| 要素 | 1.60 规则 |
| --- | --- |
| 路由 `<hash>` | `MD5(apiName + "MaimaiChn" + obfuscateParam)` |
| 请求体编码 | JSON -> UTF-8 -> `zlib/deflate` 压缩 -> `AES-CBC-PKCS7` 加密（响应反向解码） |
| 关键请求头 | `User-Agent: <hash>#<userId 或 clientId>`、`Content-Type: application/json`、`Mai-Encoding: <apiVersion>`、`Accept-Encoding: ""`、`Charset: UTF-8`、`Content-Encoding: deflate` |
| 会话维持 | 从响应 `Set-Cookie` 提取 `JSESSIONID=<value>`，后续请求通过 `Cookie` 头带回 |
| 时间戳偏移 | `UserLoginApi`、`UserLogoutApi`、`UpsertUserAllApi` 的 `dateTime` 统一取 `now + 3600`（JST 偏移，旧实现 `now - 600` 会被判过期） |
| `returnCode` 语义 | `1` 受理；`0` 拒绝；部分 fire-and-forget 接口可能省略该字段（仅有值且不为 `1` 才视为失败） |

---

## 二、核心 API 全景清单

### 1. 会话与生命周期接口

| API 名称 | 用途 | 关键请求字段 | 限制与实测坑 |
| --- | --- | --- | --- |
| `GetUserPreviewApi` | 登录前读取玩家预览与在线状态 | `userId`, `segaIdAuthKey: ""`, `token`, `clientId` | 若响应 `isLogin=true`，切勿强行继续登录，否则容易撞 `returnCode=100` 触发约 15 分钟登录锁 |
| `UserLoginApi` | 正式登录，建立会话 | `userId`, `accessCode: ""`, `regionId`, `placeId`, `clientId`, `dateTime: now+3600`, `loginDateTime: now`, `isContinue: false`, `genericFlag: 0`, `token` | 返回 `returnCode=1` 后带出 `loginId` / `lastLoginDate` / 新 `token` 与 `JSESSIONID`；**登录后 60 秒内发 `UpsertUserAllApi` 会被拒** |
| `UserLogoutApi` | 登出并释放服务端登录态 | `userId`, `accessCode: ""`, `regionId`, `placeId`, `clientId`, `loginDateTime`, `dateTime: now+3600`, `type: 4` | **`type` 必须是 `4`**。实测发 `type=1` 服务端也回 `{"returnCode":1}`，但不会释放 Cookie/登录态，再次登录会撞 `returnCode=100`；正常登出时可能返回 HTTP 200 空响应体，不能按空包报错 |

### 2. 只读资料与配置接口（不等冷却、不消耗写会话）

这组接口全部只需要 `{ "userId": <id> }`，不分页，用于只读导出或拼装 `UpsertUserAllApi` 快照：

| API 名称 | 用途 | 备注 |
| --- | --- | --- |
| `GetUserDataApi` | 玩家基础资料、外观装备、5 槽出战编组、`total*` 累计统计、`lastPlayDate` / `lastLoginDate` | 写前写后比对它，可以判断 `UpsertUserAllApi` 是真落库还是整包回滚 |
| `GetUserExtendApi` | 玩家扩展设置 | 组装 `UpsertUserAllApi` 必拉项之一 |
| `GetUserOptionApi` | 游戏设置（流速、延迟偏移、判定显示、音效等） | 组装 `UpsertUserAllApi` 必拉项之一 |
| `GetUserRatingApi` | Rating 与 B50 四张表（`ratingList` / `newRatingList` / `nextRatingList` / `nextNewRatingList`） | 覆盖或清零成绩时需同步更新/移除对应条目 |
| `GetUserChargeApi` | 当前持有的功能票列表（`userChargeList`） | **写入前必查**：只要存在 `stock > 0` 的未消费票，后续 `UpsertUserAllApi` 会被服务端整包拒绝 |
| `GetUserActivityApi` | 活动进度 | 组装 `UpsertUserAllApi` 必拉项之一 |
| `GetUserMissionDataApi` | 任务数据 | 组装 `UpsertUserAllApi` 必拉项之一 |
| `GetUserCharacterApi` | 全部旅行伙伴（角色）列表（`userCharacterList`） | 不分页，一次拿全 |
| `GetUserKaleidxScopeApi` | 万花筒宿命之门进度 | `UserKaleidxScopeRequestVO` 只有 `userId`，不分页，一次拿全 |

### 3. 分页查询接口（漏传参数会静默返回空）

| API 名称 | 用途 | 关键请求字段 | 分页规则与限制 |
| --- | --- | --- | --- |
| `GetUserMusicApi` | 查单曲或全量乐曲成绩明细 | `userId`, `nextIndex`, `maxCount` | 查单曲：`nextIndex = musicId`, `maxCount = 1`；全量拉取：`nextIndex` 从 `0` 起、`maxCount = 50`，按响应 `nextIndex` 续拉直到 `0`（防死循环建议加 `next == nextIndex` 退出）。返回结构里要注意宴谱 `level=10` 映射及服务端私有只读字段 `extNum2` |
| `GetUserMapApi` | 查区域进度列表（`userMapList`） | `userId`, `nextIndex`, **`maxCount: 1000`** | **必填 `maxCount`**（客户端默认 `1000`）。漏传时服务端按 `0` 条返回，不会报错 |
| `GetUserItemApi` | 按类型查道具持有与歌曲/谱面解锁 | `userId`, `nextIndex`, **`maxCount: 100`** | 两个硬坑：1）**`nextIndex` 首次必须传 `itemKind * 10000000000`**（`ConstParameter.ItemKindConvert = 1e10`），发 `0` 只会拿空页；2）**必填 `maxCount: 100`**，漏传同样返回空页 |
| `GetUserFavoriteItemApi` | 查某分类下已收藏条目 | `userId`, `kind`, `nextIndex: 0`, `maxCount: 100`, `isAllFavoriteItem: false` | 按 `kind` 分别查询 |

常用 `itemKind` 对照：

- `1` 姓名框 / `2` 称号 / `3` 头像 / `10` 搭档 / `11` 背景板 / `12` 功能票 / `14` 亲密度道具
- `5` 歌曲解锁 / `6` Master 谱面解锁 / `7` Re:Master 谱面解锁

### 4. Circle 与 Festa 相关接口

| API 名称 | 用途 | 关键请求字段 | 主要返回字段 |
| --- | --- | --- | --- |
| `GetUserCircleDataApi` | 玩家所属 Circle 基本信息 | `userId` | `circleId`（未加入为 `0`）, `circleName`, `isPlace`, `circleClass`, `lastLoginDate`, `circlePointRankingList` |
| `GetUserCirclePointDataApi` | 当前聚合周期 Circle PT | `userId`, `circleId` | `userId`, `aggrDate`, `userCirclePointDataList`（每行含 `circleId`, `userName`, `aggrDate`, `point`, `recordDate`, `rewardGet`） |
| `GetUserCirclePointRankingApi` | 上月 Circle 排名与积分 | `userId`, `circleId` | `circleId`, `circleName`, `aggrDate`, `lastMonthCircleRank`, `lastMonthPoint` |
| `GetPlaceCircleDataApi` | 机厅临时 Circle 信息 | `placeId`（UA 后缀可传 `0`） | `returnCode`, `circleId`, `aggrDate`（未加入正式 Circle 时客户端用它作临时圈） |
| `GetUserFestaApi` | Festa 当前活动状态 | `userId` | `userFestaData`, `userResultFestaData` |

### 5. 写入类接口

| API 名称 | 用途 | 关键限制与实测行为 |
| --- | --- | --- |
| `UpsertUserAllApi` | 所有玩家数据的统一落库接口（资料、成绩、道具、解锁、伙伴、区域、Circle PT、Festa FP） | 一码一写、60 秒冷却、不能有未消费功能票、要求 playlog 与成绩行对齐；**没有物理删行能力**，所有列表靠 `isNew*List` 位串区分 `'0'`（UPDATE）和 `'1'`（INSERT） |
| `UpsertUserChargelogApi` | 购买倍率功能票 | 请求含 `userId`, `userChargelog`, `userCharge`（`stock` 固定 `1`）, `loginDateTime`；`price` 对应 2/3/5 倍票分别为 `1/2/4`；`validDate` 为 `(now - 4h + 90d)` 的日期加 ` 04:00:00`。**调用成功后不要再发 `UpsertUserAllApi`**，否则会把 `stock` 消费成 `0`；应立即 `UserLogoutApi(type=4)` |
| `UploadUserPlaylogApi` | 单条 playlog 上报 | 请求体 `{ "userId": <id>, "userPlaylog": {...} }`；常规业务写入随 `UpsertUserAllApi` 的 `userPlaylogList` 一起发 |

---

## 三、最容易踩的 5 个协议级限制

### 1. `UpsertUserAllApi` 的「一码一写」与「受理即消耗」

- 服务端返回 `returnCode=0`（拒绝）：会话**未消耗**，修正参数或等满冷却后可以重发。
- 服务端返回 `returnCode=1`（受理）：会话**立刻消耗**——即使服务端在校验阶段把整包数据静默回滚了，同一会话后续再发任何 `UpsertUserAllApi` 也只会返回 `returnCode=0`。
- 因此任何写入之后必须执行 `UserLogoutApi(type=4)`，换新二维码重新登录。

### 2. 成绩写入：没有物理删除、强制 playlog 对齐

核验 `Net.Packet.Mai2.Packet*` 全部 66 个类确认**不存在物理删除成绩的 API**。删除/清零只能针对已有 `(musicId, level)` 行发送 `isNewMusicDetailList = "0"` 的整行 UPDATE，把成绩字段全部置零。

同时服务端对 `UpsertUserAllApi` 有三条硬校验：

1. **playlog 曲目必须与成绩行逐首对齐**：`userPlaylogList` 放占位曲 `11538`、`userMusicDetailList` 放目标曲 `11655` 时，服务端会返回 `returnCode=1` 然后**整包静默回滚**。
2. **不允许空 playlog**：实测两种空 playlog 变体均被 `returnCode=0` 拒绝，因此无法做到「改成绩但不留游玩记录」。
3. **单局上限 4 首**：常规 `userPlaylogList` / `userMusicDetailList` 按 `trackNo` 1..N 对齐（`userGamePlaylogList[0].playTrack = N`），最多 4 首；这也是全量成绩迁移只能每批 4 首换码续传的根本原因。

三个容易忽略的字段级细节：

- **宴谱编码**：`musicId >= 100000` 时，`UserMusicDetail.level` 上行固定写 `10`（下行映射回 `0`）。
- **`playCount` 自增**：服务端会对上传后的 `playCount` 自行累加，回读校验时应同时允许 `expected` 和 `expected + 1`（清零同样如此，否则会误报失败）。
- **私有只读字段 `extNum2`**：`GetUserMusicApi` 返回的成绩行可能包含 `extNum2`，但 `UserMusicDetail` 上行协议只有 9 个标准字段，原样透传前必须剔除。

### 3. 32 位有符号整数陷阱（`playSpecial`）

`UserGamePlaylog.playSpecial` 等字段在 C# 服务端声明为 signed `int32`。原版 C# `calcRandom()` 里 `<<=` 溢出按二进制补码环绕，结果可能是负数；如果在 64 位整数语言（如 Dart）里直接移植而不做 `.toSigned(32)`，会产出大于 `2^31 - 1` 的正数，触发服务端反序列化失败并返回 **HTTP 500**。

### 4. `userItemList` 单包批量解锁容量

`UpsertUserAllApi` 一次塞进上千条 `userItemList` 会失败；但按版本窗口收敛到 2024 后的三个版本（`AddVersion >= 23`：`PRiSM` / `PRiSMPLUS` / `CiRCLE`，共 Master `252` 首 + 真白谱 Re:Master `17` 首 = `269` 条）后，在零解锁新号上实测单包一次提交 **269/269 全部真实落库**。写后应逐条回读 `GetUserItemApi` 核对，不要只看 `GetUserDataApi` 时间戳。

### 5. 服务端覆盖与国服业务限制

- **总 Rating 覆写**：即使通过 `UpsertUserAllApi` 改了 `userData.playerRating`，下次在机台登录时客户端 `RestoreRating` 仍会按 B50 成绩重算并覆盖回去。
- **国服昵称**：虽然 `userData` 里带有 `userName` 字段，但国服昵称需通过公众号提交审核下发，客户端不应擅自改动，否则可能被忽略或触发校验拒包。

---

## 四、标准调用时序与排障顺序

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as Title Server
    C->>S: GetUserPreviewApi(userId, token)
    S-->>C: isLogin=false
    C->>S: UserLoginApi(dateTime=now+3600)
    S-->>C: returnCode=1, Set-Cookie: JSESSIONID
    C->>S: GetUserChargeApi / GetUserDataApi / GetUserMusicApi / GetUserItemApi / GetUserMapApi
    S-->>C: 预检无 stock>0 票，保存写前快照
    Note over C,S: 写入操作等待登录满 60 秒冷却
    C->>S: UpsertUserAllApi(aligned playlog + isNew*List)
    S-->>C: returnCode=1 (会话已消耗)
    C->>S: 回读 GetUserDataApi + 目标 GetUserMusicApi / GetUserItemApi
    S-->>C: 对比快照确认落库或静默回滚
    C->>S: UserLogoutApi(type=4, dateTime=now+3600)
    S-->>C: HTTP 200 (空体或 returnCode=1)，释放会话
```

遇到异常时按以下顺序排查：

1. **`returnCode=0`**：先查 `GetUserChargeApi` 是否有 `stock > 0` 的未消费票；再查是否未满 60 秒冷却；最后查当前会话是否已经消耗过一次 `returnCode=1`。
2. **`returnCode=1` 但数据没变**：先用只读多次探测排除网络或读缓存，再对比 `GetUserDataApi` 前后快照确认是否整包回滚；重点检查 `userPlaylogList` 与 `userMusicDetailList` 是否逐首对齐、有无越界字段或私有字段 `extNum2`。
3. **查询接口返回空列表无报错**：优先核对分页请求是否漏传 `maxCount`（`GetUserMapApi` `1000`、`GetUserItemApi` `100`），以及 `GetUserItemApi` 首页 `nextIndex` 是否按 `itemKind * 10000000000` 编码。
4. **再次登录报 `returnCode=100`**：检查上次登出是否真的传了 `type=4` 且带上了 `JSESSIONID` Cookie；若已触发锁，等待约 15 分钟后再试。