# TikTok 数据接口（TikTok API）：视频搜索、评论、达人、话题、字幕、广告库、TikTok Shop

**TikTok API · TikTok video search · TikTok comments · TikTok transcripts · TikTok ads · TikTok Shop products**

这个仓库是 [DataXAPI](https://dataxapi.com/zh/?ref=gh-tiktok-api) 的TikTok接口说明和能直接跑的脚本：39 个接口，一把 Key，按次付费，$0.001 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：试用最多 333 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-tiktok-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-tiktok-api) · [接进 AI（MCP）](#接进-aimcp) · [English](#english)

最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 全部 39 个接口

### 广告

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 广告库搜索](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-tiktok-api) | 按关键词或广告主名字搜 TikTok 公开广告库（欧洲地区投放的广告）：广告主、标题、视频和图片素材、首次和最近一次展示的时间、触达人数档位；最新的在前，一页 12 条。这是广告透明度记录，和创意中心的热门广告是两份数据。 | $0.002 一次 | `tiktok.ads.search` |
| [TikTok 广告库按国家搜索](https://dataxapi.com/zh/apis/tiktok/ads/region/search/?ref=gh-tiktok-api) | 按关键词或广告主名称搜索指定国家的 TikTok 广告库。覆盖欧盟和欧洲经济区各国、英国、巴西和土耳其，返回广告标题、广告主、展示日期和触达人数档位。 | $0.002 一次 | `tiktok.ads.region.search` |
| [TikTok 广告库广告详情](https://dataxapi.com/zh/apis/tiktok/ads/get/?ref=gh-tiktok-api) | 按编号或链接取 TikTok 公开广告库里的一条广告：广告主、标题、视频和图片素材、落地页、首次和最近一次展示的时间、投放的国家、投放目标。 | $0.002 一次 | `tiktok.ads.get` |

### 评论

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 评论回复](https://dataxapi.com/zh/apis/tiktok/comments/replies/list/?ref=gh-tiktok-api) | 按评论编号和它所在的视频编号取一页回复，每页 20 条：正文、回复者、点赞数、发布时间、回复的是哪一条。 | $0.002 一次 | `tiktok.comments.replies.list` |

### 创意中心

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 创意中心热门广告详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/get/?ref=gh-tiktok-api) | 按编号取 TikTok 创意中心的一条热门广告（Top Ads）：广告视频、文案、品牌名、落地页、点赞数、评论数、分享数、时长、投放目标、行业代号、投放的国家。 | $0.002 一次 | `tiktok.creative_center.ads.get` |
| [TikTok 创意中心热门广告逐秒表现](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/metrics/?ref=gh-tiktok-api) | 按编号取 TikTok 创意中心一条热门广告的逐秒表现（素材页上的“互动时间分析”）：视频每一秒的点击率、转化率、点击数、转化数或观众留存（五选一），创意中心标出的高光秒数，以及这条素材在同行业里的百分位。 | $0.002 一次 | `tiktok.creative_center.ads.metrics` |
| [TikTok 创意中心热门广告素材详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/get/?ref=gh-tiktok-api) | 按素材编号查 TikTok 创意中心热门广告详情，包括实际投放国家、落地页、预算档、点击率排名、投放目标和互动数。返回创意中心提供的关键词、创意模式标签和配音标记。 | $0.002 一次 | `tiktok.creative_center.ads.top.get` |
| [TikTok 创意中心按国家查热门广告](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/list/?ref=gh-tiktok-api) | 查指定国家或地区的 TikTok 创意中心热门广告，返回视频、文案、点赞数、点击率排名、预算档、投放目标，以及落地页和落地页域名、实际投放的国家。可按行业、目标和语言筛选。一次要 10–25 秒。 | $0.07 一次 | `tiktok.creative_center.ads.top.list` |
| [TikTok 热门广告搜索（关键词与投放国家）](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/search/?ref=gh-tiktok-api) | 按关键词查在指定国家或地区投放过的 TikTok 创意中心热门广告，每次最多返回 20 条；加 view=full 才带视频地址、点赞评论分享数和素材记录里的投放国家或地区（有值时）。 | $0.12 一次 | `tiktok.creative_center.ads.top.search` |
| [TikTok 创意中心热门广告搜索](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/search/?ref=gh-tiktok-api) | 按关键词搜 TikTok 创意中心的热门广告（Top Ads）：广告视频、文案、品牌名、点赞数、时长、投放目标；一次看一个国家，可选统计周期，按推荐或点赞数排序。一页 20 条。这是表现好的广告素材展示，不是广告库：没有投放时间。 | $0.002 一次 | `tiktok.creative_center.ads.search` |

### 话题标签

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 话题作品](https://dataxapi.com/zh/apis/tiktok/hashtags/videos/list/?ref=gh-tiktok-api) | 按话题名取一页带这个话题的 TikTok 视频，每页约 20 条：文案、作者、互动数、封面和播放地址。 | $0.002 一次 | `tiktok.hashtags.videos.list` |

### 账号

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 用户资料](https://dataxapi.com/zh/apis/tiktok/users/get/?ref=gh-tiktok-api) | 按账号名或编号取 TikTok 用户资料：显示名、简介、粉丝数、关注数、作品数、获赞数、是否认证。 | $0.002 一次 | `tiktok.users.get` |
| [TikTok 用户搜索](https://dataxapi.com/zh/apis/tiktok/users/search/?ref=gh-tiktok-api) | 按关键词搜索 TikTok 账号，每页 30 个：账号名、显示名、粉丝数、关注数、作品数、获赞数。 | $0.002 一次 | `tiktok.users.search` |
| [TikTok 用户作品](https://dataxapi.com/zh/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | 按账号名取一页 TikTok 用户发布的视频，每页 10 条：文案、互动数、发布时间、封面和播放地址，可按最新或最热排。 | $0.002 一次 | `tiktok.users.videos.list` |
| [TikTok 用户粉丝列表](https://dataxapi.com/zh/apis/tiktok/users/followers/list/?ref=gh-tiktok-api) | 按账号名取一页关注该 TikTok 用户的账号，每页 50 个，从最新关注的开始：账号名、显示名、简介、粉丝数、关注数、作品数、获赞数，以及账号的国家或地区和语言，可看粉丝分布。 | $0.002 一次 | `tiktok.users.followers.list` |
| [TikTok 用户关注列表](https://dataxapi.com/zh/apis/tiktok/users/following/list/?ref=gh-tiktok-api) | 按账号名取一页这个 TikTok 用户关注的账号，每页 20 个，可往后翻：账号名、显示名、头像、注册时间、粉丝数、关注数、作品数、获赞数、账号的国家或地区。 | $0.002 一次 | `tiktok.users.following.list` |
| [TikTok 达人粉丝国家分布](https://dataxapi.com/zh/apis/tiktok/users/audience/metrics/?ref=gh-tiktok-api) | 用账号名查一个 TikTok 达人的受众分布在哪些国家、各占多少。 | $0.035 一次 | `tiktok.users.audience.metrics` |
| [TikTok 账号所属地区](https://dataxapi.com/zh/apis/tiktok/users/region/get/?ref=gh-tiktok-api) | 用账号名查 TikTok 上登记的账号地区代码。 | $0.0025 一次 | `tiktok.users.region.get` |

### 视频

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 视频评论](https://dataxapi.com/zh/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | 按视频编号或链接取一页 TikTok 评论，每页 50 条：正文、评论者和评论者账号的国家或地区、点赞数、回复数、发布时间。 | $0.002 一次 | `tiktok.videos.comments.list` |
| [TikTok 视频详情](https://dataxapi.com/zh/apis/tiktok/videos/get/?ref=gh-tiktok-api) | 按视频编号或链接取一条 TikTok 视频：文案、作者、点赞评论分享收藏播放数、封面和播放地址。 | $0.002 一次 | `tiktok.videos.get` |
| [TikTok 视频搜索](https://dataxapi.com/zh/apis/tiktok/videos/search/?ref=gh-tiktok-api) | 按关键词搜索 TikTok 视频，每页 30 条，可按相关度、点赞数或发布时间排，可限定发布时间。 | $0.002 一次 | `tiktok.videos.search` |
| [TikTok 视频字幕](https://dataxapi.com/zh/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | 按视频编号或链接取 TikTok 视频里说的话：全文和带时间的分段，可用 lang 指定字幕语言。 | $0.002 一次 | `tiktok.videos.transcript.get` |
| [TikTok 推荐流视频](https://dataxapi.com/zh/apis/tiktok/videos/trending/?ref=gh-tiktok-api) | 按国家或地区取一批 TikTok“推荐”（For You）页上推给这个国家用户的视频，约 16 条，不翻页：文案、作者、播放点赞评论分享收藏数、发布时间、时长、话题标签、封面和视频地址。是推荐流的一次抽样，每次不同，不是排行榜。 | $0.0015 一次 | `tiktok.videos.trending` |
| [TikTok 无水印视频下载地址](https://dataxapi.com/zh/apis/tiktok/videos/media/get/?ref=gh-tiktok-api) | 给一条 TikTok 视频或图文的编号或链接，返回它的全部文件地址：无水印视频的各档清晰度（带宽高、编码、码率、大小和过期时间）、封面、背景音乐，图文另给每张图片。签名里写了过期时间的都给出 expires_at，过期了再调一次即可。 | $0.002 一次 | `tiktok.videos.media.get` |

### 商城商品

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok Shop 商品详情](https://dataxapi.com/zh/apis/tiktok/shop/products/get/?ref=gh-tiktok-api) | 按商品编号取 TikTok Shop 美国站的一件商品：标题、文字说明、图片、评分、评价数、已售件数，店铺和它的评分、粉丝数、在售商品数，商品页上显示的价格和运费。页面价比店铺列表和搜索里的价格高约一个运费，列表价用商品搜索取。 | $0.002 一次 | `tiktok.shop.products.get` |
| [TikTok Shop 商品评价](https://dataxapi.com/zh/apis/tiktok/shop/products/reviews/list/?ref=gh-tiktok-api) | 按商品编号取 TikTok Shop 美国站这件商品排在最前的 10 条买家评价：正文、评分、时间、买的规格、晒图。 | $0.002 一次 | `tiktok.shop.products.reviews.list` |
| [TikTok Shop 商品搜索](https://dataxapi.com/zh/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | 按搜索词取 TikTok Shop 美国站的商品：标题、现价和原价、评分、已售件数、店铺。 | $0.002 一次 | `tiktok.shop.products.search` |
| [TikTok Shop 店铺商品](https://dataxapi.com/zh/apis/tiktok/shop/sellers/products/list/?ref=gh-tiktok-api) | 按店铺编号取一页这家 TikTok Shop 美国站店铺在售的商品：标题、现价和原价、评分、评价数、已售件数。 | $0.002 一次 | `tiktok.shop.sellers.products.list` |
| [TikTok Shop 类目列表](https://dataxapi.com/zh/apis/tiktok/shop/categories/list/?ref=gh-tiktok-api) | 一次取某个站点的整棵 TikTok Shop 类目树：类目编号、名称和上级类目。 | $0.002 一次 | `tiktok.shop.categories.list` |
| [TikTok Shop 类目商品](https://dataxapi.com/zh/apis/tiktok/shop/categories/products/list/?ref=gh-tiktok-api) | 按站点和类目编号列出 TikTok Shop 商品：销量、价格、店铺和图片。 | $0.002 一次 | `tiktok.shop.categories.products.list` |
| [TikTok Shop 达人带货数据](https://dataxapi.com/zh/apis/tiktok/shop/creators/get/?ref=gh-tiktok-api) | 用账号名查一个 TikTok 达人的橱窗：粉丝数、带货商品数和累计售出件数。 | $0.0015 一次 | `tiktok.shop.creators.get` |
| [TikTok Shop 达人橱窗商品](https://dataxapi.com/zh/apis/tiktok/shop/creators/products/list/?ref=gh-tiktok-api) | 用账号名列出一个 TikTok 达人橱窗里的商品：标题、价格、图片和店铺编号。 | $0.0025 一次 | `tiktok.shop.creators.products.list` |
| [TikTok Shop 搜索联想词](https://dataxapi.com/zh/apis/tiktok/shop/keywords/related/?ref=gh-tiktok-api) | 输入一个词，取 TikTok Shop 美国站搜索框给出的联想词和顺序。 | $0.002 一次 | `tiktok.shop.keywords.related` |
| [TikTok Shop 商品规格价格](https://dataxapi.com/zh/apis/tiktok/shop/products/skus/list/?ref=gh-tiktok-api) | 用商品号列出 TikTok Shop 美国站商品的每个规格的编号、单价和币种。 | $0.002 一次 | `tiktok.shop.products.skus.list` |
| [TikTok Shop 热销榜](https://dataxapi.com/zh/apis/tiktok/shop/products/trending/?ref=gh-tiktok-api) | 按站点取 TikTok Shop 热销商品：销量、价格、店铺和图片，支持马来西亚、泰国、菲律宾、新加坡、越南。 | $0.002 一次 | `tiktok.shop.products.trending` |

### 热榜和趋势

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 热门话题标签](https://dataxapi.com/zh/apis/tiktok/trends/list/?ref=gh-tiktok-api) | 取 TikTok 某个国家最近 7 天或 30 天的热门话题标签前 20 名：名次、标签名、编号、播放数、发布的视频数。 | $0.002 一次 | `tiktok.trends.list` |
| [TikTok 话题榜历史快照](https://dataxapi.com/zh/apis/tiktok/trends/history/list/?ref=gh-tiktok-api) | 按国家和行业查每日话题榜，每份最多三个话题，名次可能不连续。存档始于 2026-12-03，部分日期或行业缺失。7、30、90 天是每份榜的统计周期。每页最多 50 份，空页不收费。 | $0.002 一次 | `tiktok.trends.history.list` |

### music

| 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|
| [TikTok 音乐详情](https://dataxapi.com/zh/apis/tiktok/music/get/?ref=gh-tiktok-api) | 按声音（音乐）编号或音乐页链接取一首 TikTok 声音：名字、作者、时长、专辑、封面，以及 TikTok 计的用它发布的视频数。可以是曲库里的歌，也可以是某条视频的原声。 | $0.001 一次 | `tiktok.music.get` |
| [TikTok 音乐下的视频](https://dataxapi.com/zh/apis/tiktok/music/videos/list/?ref=gh-tiktok-api) | 按声音（音乐）编号或音乐页链接取一页用这个声音发布的 TikTok 视频，即音乐页上列的视频，一页约 12 条，可往后翻：文案、作者、播放点赞评论分享收藏数、发布时间、时长、话题标签、封面和视频地址。 | $0.001 一次 | `tiktok.music.videos.list` |

## 真实返回长什么样

**TikTok 视频搜索**（`tiktok.videos.search`，参数 `{"query":"space station"}`），录下的真实返回，个人信息换成了 …：

```json
{
  "data": {
    "items": [
      {
        "id": "…",
        "url": "https://example.com/…",
        "type": "video",
        "text": "…",
        "lang": "en",
        "published_at": "2026-10-11T23:17:34.000Z",
        "author": {
          "id": "…",
          "username": "…",
          "name": "…",
          "avatar_url": "https://example.com/…",
          "followers": 92601
        },
        "metrics": {
          "likes": 353,
          "comments": 11,
          "shares": 19,
          "favorites": 40,
          "views": 7561
        },
        "hashtags": [
          "…",
          "…"
        ],
        "mentions": []
      }
    ]
  },
  "page": {
    "next_cursor": "example-cursor-1",
    "cursor_expires_at": "2026-10-12T20:17:24.000Z",
    "has_more": true,
    "returned": 30
  }
}
```

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 快速开始

1. [拿一把 Key](https://dataxapi.com/zh/signin/?button=gh-tiktok-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
curl -G "https://api.dataxapi.com/v1/tiktok/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=space station'
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'space station'` |

更完整的小工具：

- [data-x-api/social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 TikTok 账号、关键词和视频，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [data-x-api/bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把 TikTok 视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表

## 接进 AI（MCP）

Claude Code：

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor、Cherry Studio、WorkBuddy 等支持远程 MCP 的客户端：

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

接上以后直接用中文问，比如“帮我看看这个关键词最近一个月在抖音上的热度”。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

**要不要平台账号、Cookie 或扫码？**

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

**调用出错扣钱吗？**

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

**数据有多新？**

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

**怎么翻页？**

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## English

The TikTok API from DataXAPI searches TikTok videos by keyword and reads comments, transcripts, creators, followers, hashtags and sounds as JSON. It also covers TikTok Shop products, the TikTok Ads Library and Creative Center. There are 39 endpoints from $0.001 a call, and you need no TikTok account or developer app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-tiktok-api) (free trial of up to 333 calls, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-tiktok-api) · [Prices](https://dataxapi.com/prices.json?ref=gh-tiktok-api)

### All 39 endpoints

#### Videos

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok video comments](https://dataxapi.com/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | Get a page of comments on a TikTok video by ID or link, 50 a page: text, commenter, likes, reply count, time posted. Each comment also says the commenter account's country or region. | $0.002 a call | `tiktok.videos.comments.list` |
| [TikTok video detail](https://dataxapi.com/apis/tiktok/videos/get/?ref=gh-tiktok-api) | Get one TikTok video by ID or link: caption, author, like, comment, share, favorite and play counts, cover and play address. | $0.002 a call | `tiktok.videos.get` |
| [TikTok video search](https://dataxapi.com/apis/tiktok/videos/search/?ref=gh-tiktok-api) | Search TikTok videos by keyword, 30 a page; sort by relevance, likes or time posted, and limit how recently they were posted. | $0.002 a call | `tiktok.videos.search` |
| [TikTok video transcript](https://dataxapi.com/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | Get what is said in a TikTok video by ID or link: the whole text and timed segments. lang chooses the language of the captions. | $0.002 a call | `tiktok.videos.transcript.get` |
| [TikTok For You feed sample](https://dataxapi.com/apis/tiktok/videos/trending/?ref=gh-tiktok-api) | Get a batch of the videos TikTok's For You feed serves a viewer in one country, about 16, no further pages: caption, author, views, likes, comments, shares and saves, time posted, length, hashtags, cover and video address. It is a sample of the feed, different each time, not a ranked chart. | $0.0015 a call | `tiktok.videos.trending` |
| [TikTok video downloader, no watermark](https://dataxapi.com/apis/tiktok/videos/media/get/?ref=gh-tiktok-api) | Give a TikTok video or photo post by ID or link and get the address of every file it has: the video without watermark in each quality (with width, height, codec, bit rate, size and when it expires), the cover, the background music, and each picture of a photo post. Where a signature says when an address expires, expires_at says so; another call gives new ones. | $0.002 a call | `tiktok.videos.media.get` |

#### Ads

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok Ads Library search](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-tiktok-api) | Search TikTok's public Ads Library (ads shown in Europe) by keyword or by the advertiser's name: advertiser, headline, videos and images, when each was first and last shown, and a bracket of people reached; newest first, 12 ads a page. This is the transparency record of ads, a different set from the Creative Center's Top Ads. | $0.002 a call | `tiktok.ads.search` |
| [TikTok Ads Library search by country](https://dataxapi.com/apis/tiktok/ads/region/search/?ref=gh-tiktok-api) | Search a country's TikTok Ads Library by keyword or advertiser name. Covers the EU, EEA, United Kingdom, Brazil and Turkey, returning ad headlines, advertiser names, dates shown and reach brackets. | $0.002 a call | `tiktok.ads.region.search` |
| [TikTok Ads Library ad detail](https://dataxapi.com/apis/tiktok/ads/get/?ref=gh-tiktok-api) | Get one ad of TikTok's public Ads Library by its ID or link: advertiser, headline, videos and images, landing page, when it was first and last shown, the countries it was shown in and the campaign's objective. | $0.002 a call | `tiktok.ads.get` |

#### Accounts

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok user profile](https://dataxapi.com/apis/tiktok/users/get/?ref=gh-tiktok-api) | Get a TikTok user's profile by handle or ID: name, bio, follower, following and video counts, likes received, verification. | $0.002 a call | `tiktok.users.get` |
| [TikTok user search](https://dataxapi.com/apis/tiktok/users/search/?ref=gh-tiktok-api) | Search TikTok accounts by keyword, 30 a page: handle, name, follower, following and video counts, likes received. | $0.002 a call | `tiktok.users.search` |
| [TikTok user videos](https://dataxapi.com/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | Get a page of the videos a TikTok user posted, by handle, 10 a page: caption, engagement counts, time posted, cover and play address; newest or most popular first. | $0.002 a call | `tiktok.users.videos.list` |
| [TikTok user followers](https://dataxapi.com/apis/tiktok/users/followers/list/?ref=gh-tiktok-api) | Get a page of the accounts following a TikTok user, by handle, 50 a page, newest followers first: handle, name, bio, follower, following and video counts, likes received, and each account's country or region and language, for where the followers are. | $0.002 a call | `tiktok.users.followers.list` |
| [TikTok user following](https://dataxapi.com/apis/tiktok/users/following/list/?ref=gh-tiktok-api) | Get a page of the accounts a TikTok user follows, by handle, 20 a page with more pages behind a cursor: handle, name, avatar, when the account was made, follower, following and video counts, likes received, and the account's country or region. | $0.002 a call | `tiktok.users.following.list` |
| [TikTok audience by country](https://dataxapi.com/apis/tiktok/users/audience/metrics/?ref=gh-tiktok-api) | See which countries a TikTok creator's audience comes from and each country's share, by username. | $0.035 a call | `tiktok.users.audience.metrics` |
| [TikTok account region](https://dataxapi.com/apis/tiktok/users/region/get/?ref=gh-tiktok-api) | Look up the region code TikTok holds for an account, by username. | $0.0025 a call | `tiktok.users.region.get` |

#### Comments

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok comment replies](https://dataxapi.com/apis/tiktok/comments/replies/list/?ref=gh-tiktok-api) | Get a page of the replies to a TikTok comment, by the comment's ID and its video's ID, 20 a page: text, replier, likes, time posted, which reply it answers. | $0.002 a call | `tiktok.comments.replies.list` |

#### Hashtags

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok hashtag videos](https://dataxapi.com/apis/tiktok/hashtags/videos/list/?ref=gh-tiktok-api) | Get a page of the TikTok videos under a hashtag, by its name, about 20 a page: caption, author, engagement counts, cover and play address. | $0.002 a call | `tiktok.hashtags.videos.list` |

#### TikTok Creative Center

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok Creative Center Top Ad detail](https://dataxapi.com/apis/tiktok/creative_center/ads/get/?ref=gh-tiktok-api) | Get one Top Ad of TikTok's Creative Center by its ID: the ad's video, caption, brand name, landing page, likes, comments, shares, length, campaign objective, industry code and the countries it ran in. | $0.002 a call | `tiktok.creative_center.ads.get` |
| [TikTok Creative Center Top Ad second by second](https://dataxapi.com/apis/tiktok/creative_center/ads/metrics/?ref=gh-tiktok-api) | Get one Top Ad of TikTok's Creative Center second by second (its page's "Interactive time analysis"): the click-through rate, conversion rate, clicks, conversions or viewer retention at each second of the video (one of the five), the seconds the Creative Center marks as highlights, and where the material stands in its industry. | $0.002 a call | `tiktok.creative_center.ads.metrics` |
| [TikTok Creative Center Top Ads material detail](https://dataxapi.com/apis/tiktok/creative_center/ads/top/get/?ref=gh-tiktok-api) | Get TikTok Creative Center Top Ad details by material ID, including where it ran, its landing page, budget tier, click-through rank, campaign objectives and engagement counts. Includes Creative Center's keywords, creative pattern labels and voice-over flag when available. | $0.002 a call | `tiktok.creative_center.ads.top.get` |
| [TikTok Creative Center Top Ads by country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/list/?ref=gh-tiktok-api) | Get TikTok Creative Center Top Ads for a selected country, including video, caption, likes, click-through rank, budget tier, campaign objective, the landing page and its domain, and the countries each ad ran in. Filter by industry, objective and language. A call takes 10–25 seconds. | $0.07 a call | `tiktok.creative_center.ads.top.list` |
| [TikTok Top Ads search by keyword and country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/search/?ref=gh-tiktok-api) | Up to 20 TikTok Top Ads a call that ran in one country, by keyword; view=full adds any videos, engagement and markets. | $0.12 a call | `tiktok.creative_center.ads.top.search` |
| [TikTok Creative Center Top Ads search](https://dataxapi.com/apis/tiktok/creative_center/ads/search/?ref=gh-tiktok-api) | Search the Top Ads of TikTok's Creative Center by keyword: the ad's video, caption, brand name, likes, length and campaign objective; one country at a time, over a chosen period, in the Creative Center's own order or by likes. 20 ads a page. This is a showcase of ads that did well, not an ad library: it has no dates. | $0.002 a call | `tiktok.creative_center.ads.search` |

#### Shop products

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok Shop product detail](https://dataxapi.com/apis/tiktok/shop/products/get/?ref=gh-tiktok-api) | Get a TikTok Shop product in the United States by its ID: title, description, pictures, rating, reviews, units sold, the shop with its rating, followers and products on sale, and the price and shipping fee its page shows. The page's price runs about a shipping fee above the price in the shop's list and the search, which the product search gives. | $0.002 a call | `tiktok.shop.products.get` |
| [TikTok Shop product reviews](https://dataxapi.com/apis/tiktok/shop/products/reviews/list/?ref=gh-tiktok-api) | Get the first 10 buyers' reviews of a TikTok Shop product in the United States by the product's ID: text, rating, time, variant bought, pictures. | $0.002 a call | `tiktok.shop.products.reviews.list` |
| [TikTok Shop product search](https://dataxapi.com/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | Search the products of TikTok Shop in the United States by terms: title, current and original price, rating, units sold, shop. | $0.002 a call | `tiktok.shop.products.search` |
| [TikTok Shop seller products](https://dataxapi.com/apis/tiktok/shop/sellers/products/list/?ref=gh-tiktok-api) | Get a page of the products a TikTok Shop seller in the United States has on sale by the seller's ID: title, current and original price, rating, reviews, units sold. | $0.002 a call | `tiktok.shop.sellers.products.list` |
| [TikTok Shop categories](https://dataxapi.com/apis/tiktok/shop/categories/list/?ref=gh-tiktok-api) | Get a market's whole TikTok Shop category tree in one call: category ID, name and parent. | $0.002 a call | `tiktok.shop.categories.list` |
| [TikTok Shop category products](https://dataxapi.com/apis/tiktok/shop/categories/products/list/?ref=gh-tiktok-api) | List TikTok Shop products by market and category ID: units sold, price, shop and images. | $0.002 a call | `tiktok.shop.categories.products.list` |
| [TikTok Shop creator sales](https://dataxapi.com/apis/tiktok/shop/creators/get/?ref=gh-tiktok-api) | Look up a TikTok creator's shop by username: followers, products promoted and total units sold. | $0.0015 a call | `tiktok.shop.creators.get` |
| [TikTok Shop creator showcase](https://dataxapi.com/apis/tiktok/shop/creators/products/list/?ref=gh-tiktok-api) | List the products in a TikTok creator's showcase by username: title, price, images and shop ID. | $0.0025 a call | `tiktok.shop.creators.products.list` |
| [TikTok Shop keyword suggestions](https://dataxapi.com/apis/tiktok/shop/keywords/related/?ref=gh-tiktok-api) | Enter a word and get what the TikTok Shop US search box suggests, in order. | $0.002 a call | `tiktok.shop.keywords.related` |
| [TikTok Shop variant prices](https://dataxapi.com/apis/tiktok/shop/products/skus/list/?ref=gh-tiktok-api) | Look up a TikTok Shop US product by ID to get each SKU’s ID, price and currency. | $0.002 a call | `tiktok.shop.products.skus.list` |
| [TikTok Shop best sellers](https://dataxapi.com/apis/tiktok/shop/products/trending/?ref=gh-tiktok-api) | Get the best-selling TikTok Shop products of a market with units sold, price and shop: Malaysia, Thailand, the Philippines, Singapore and Vietnam. | $0.002 a call | `tiktok.shop.products.trending` |

#### Trends and hot lists

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok trending hashtags](https://dataxapi.com/apis/tiktok/trends/list/?ref=gh-tiktok-api) | Get the top 20 trending hashtags on TikTok in one country over the last 7 or 30 days: rank, name, ID, views and the number of videos posted with each. | $0.002 a call | `tiktok.trends.list` |
| [TikTok hashtag ranking snapshots](https://dataxapi.com/apis/tiktok/trends/history/list/?ref=gh-tiktok-api) | Up to three hashtags per daily market and industry ranking. Ranks may have gaps. Snapshots start on 2026-12-03 and coverage varies. Each ranking measures 7, 30 or 90 days. Up to 50 snapshots per page. | $0.002 a call | `tiktok.trends.history.list` |

#### Sounds

| Endpoint | What you get | Price | ID |
|---|---|---|---|
| [TikTok sound detail](https://dataxapi.com/apis/tiktok/music/get/?ref=gh-tiktok-api) | Get one TikTok sound (music) by its ID or the link to its music page: name, author, length, album, cover, and the number of videos posted with it as TikTok counts them. A song of the library or a video's original sound. | $0.001 a call | `tiktok.music.get` |
| [TikTok sound videos](https://dataxapi.com/apis/tiktok/music/videos/list/?ref=gh-tiktok-api) | Get a page of the TikTok videos posted with a sound, as its music page lists them, by the sound's ID or the link to its music page, about 12 a page with more pages behind a cursor: caption, author, views, likes, comments, shares and saves, time posted, length, hashtags, cover and video address. | $0.001 a call | `tiktok.music.videos.list` |

### Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-tiktok-api), then:

```bash
export DATAXAPI_API_KEY=dx_...
curl -G "https://api.dataxapi.com/v1/tiktok/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=space station'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # reads DATAXAPI_API_KEY
result = dx.tiktok.videos.search(query="space station")
print(result["data"])
```

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

To watch accounts, keywords and videos on TikTok every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

### Use it in Claude, Cursor or ChatGPT (MCP)

Claude Code:

```bash
claude mcp add --transport http --scope user dataxapi https://api.dataxapi.com/mcp --header "Authorization: Bearer $DATAXAPI_API_KEY"
```

Cursor, in `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "dataxapi": {
      "url": "https://api.dataxapi.com/mcp",
      "headers": {
        "Authorization": "Bearer dx_..."
      }
    }
  }
}
```

ChatGPT and Claude on the web or desktop: add a custom connector with the address `https://api.dataxapi.com/mcp` and sign in to DataXAPI when asked. No key to paste.

Then ask in plain words, for example: "Find TikTok videos about camping coffee from the last month and tell me which creators keep coming up." Your AI can look up endpoints and prices free before it spends anything.

### Questions

**Do I need a TikTok account or a developer app?**

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

**Am I charged when a call fails?**

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

**How do I get the next page?**

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

**How is this different from TikTok's official API?**

TikTok's Research API is for approved non-commercial researchers; [its FAQ](https://developers.tiktok.com/doc/research-api-faq) says creators, advertisers and commercial users are not eligible. Its Display API reads the profile and videos of a user who authorizes your app. DataXAPI reads public videos, comments and accounts with one key and no application.

**How do I get TikTok transcripts in bulk?**

Paste a list of links, or a creator's page, into [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): one command writes a Markdown file per video and a table, and shows the price first.

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 6fe256b9abc5a2c7、价格版本 147；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-tiktok-api) 为准。</sub>
