# TikTok 数据 API · TikTok 数据采集接口：视频搜索、评论、字幕、达人粉丝、广告库、TikTok Shop

简体中文 | [English](README.md)

用代码或 AI 取 TikTok 的公开数据：按关键词搜视频，导出评论和字幕，批量查达人粉丝和近期播放，搜广告库和 TikTok Shop 商品。39 个接口，一把 [DataXAPI](https://dataxapi.com/zh/?ref=gh-tiktok-api) Key 都能调，按次付费，$0.001 起，**出错不收费**。不用登录平台账号，不用 Cookie，不开浏览器。

[免费拿 Key：注册送 $0.10 试用，在这里最多 100 次，不用绑卡](https://dataxapi.com/zh/signin/?button=gh-tiktok-api) · [全部接口文档](https://dataxapi.com/zh/apis/?ref=gh-tiktok-api) · [一条命令接进 AI](#让-ai-直接用一条命令接好)。最低充 $10，余额不过期；支持支付宝、微信支付和银行卡。

## 能用来做什么

| 想做的事 | 用哪个接口 | 价格 | 教程 |
|---|---|---|---|
| 按关键词搜 TikTok 视频 | [`tiktok.videos.search`](https://dataxapi.com/zh/apis/tiktok/videos/search/?ref=gh-tiktok-api) | $0.002 一次 |  |
| 导出一条视频的评论 | [`tiktok.videos.comments.list`](https://dataxapi.com/zh/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/tiktok-comments-python.md) |
| 取视频字幕 | [`tiktok.videos.transcript.get`](https://dataxapi.com/zh/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/tiktok-video-transcript.md) |
| 批量查达人粉丝和获赞 | [`tiktok.users.get`](https://dataxapi.com/zh/apis/tiktok/users/get/?ref=gh-tiktok-api) | $0.002 一次 |  |
| 取一个账号的作品 | [`tiktok.users.videos.list`](https://dataxapi.com/zh/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | $0.002 一次 |  |
| TikTok Shop 商品和评价 | [`tiktok.shop.products.search`](https://dataxapi.com/zh/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | $0.002 一次 | [看教程](https://github.com/data-x-api/dataxapi/blob/main/docs/zh/guides/tiktok-shop-product-reviews.md) |
| 搜 TikTok 广告库 | [`tiktok.ads.search`](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-tiktok-api) | $0.002 一次 |  |

## 让 AI 直接用：一条命令接好

WorkBuddy、Claude Code、Codex、Cursor 都能这样接。[先注册](https://dataxapi.com/zh/signin/?button=gh-tiktok-api)（免费试用，不用绑卡），电脑装好 Node.js 20 以上，把要接的客户端打开过一次再退出，然后在终端运行：

```bash
npx -y dataxapi@latest connect
```

核对浏览器里的验证码，点同意就接好了，不用复制 Key。它先备份原来的配置，只加 DataXAPI 这一项；想撤销，末尾加 `--undo`。重开客户端，直接说：

> 找 TikTok 上最近一个月露营咖啡的视频，看哪些达人反复出现

查接口和价格免费，可以让它先报价再取。别的客户端看[手动配置](#接进-aimcp)。

## 不写代码：网页上先免费导出

打开网页，贴一条链接就能导出，存成 CSV。**不用注册**，免费，每天次数有限：

- [TikTok 评论导出](https://dataxapi.com/zh/tools/tiktok-comment-export/?ref=gh-tiktok-api)：前 100 条

边看边导，装[浏览器插件](https://dataxapi.com/zh/tools/browser-extension/?ref=gh-tiktok-api)：在网页上点一下，评论、作品和搜索结果存成 Excel，超出免费的部分按次付费。

## 快速开始

1. [注册拿 Key](https://dataxapi.com/zh/signin/?button=gh-tiktok-api)（`dx_` 开头），放进环境变量：`export DATAXAPI_API_KEY=dx_...`
2. 调一次接口：

```bash
# TikTok 视频搜索：$0.002 一次
curl -G "https://api.dataxapi.com/v1/tiktok/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=space station'
```

用 Python 是这样：

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.tiktok.videos.search(query="space station")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

3. 或者跑 `examples/` 里的脚本。只用 Python 标准库（3.9 以上）；不加 `--yes` 只报价、不调用，加了才真跑，跑完告诉你实际花了多少：

| 脚本 | 做什么 | 先看要花多少 |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | 取几页结果，存成 CSV | `cd examples && python3 quickstart.py 'space station'` |

## 真实返回长什么样

2026-12-25 真跑的一次 TikTok 视频搜索（`tiktok.videos.search`，`query=camping coffee`），返回 30 条，花了 $0.002。其中几条：

| 内容 | 发布 | 播放 | 点赞 | 评论 | 收藏 | 分享 |
|---|---|---:|---:|---:|---:|---:|
| Coffee outside just taste better🏜️ Coffee Lab #campinglife #Outdoors #de… | 2026-11-21 | 18,557 | 1720 | 39 | 213 | 21 |
| What’s your favorite way to make coffee when you’re camping? #granolagir… | 2026-09-30 | 10,887 | 902 | 39 | 150 | 29 |
| // Brewing coffee with a view ⛺️☕️ #campcoffee #campingcoffee #campingse… | 2026-06-01 | 5055 | 108 | 5 | 28 | 22 |
| iced salted honey cinnamon latte 🤭 #campcoffee #campinglife #weoutside #… | 2026-08-26 | 15,409 | 1841 | 45 | 200 | 79 |
| Cowboy coffee, campfire cooking, and a view #coffee #view #cowboycoffee… | 2026-10-22 | 202,458 | 24,023 | 144 | 1517 | 4929 |

每条带的字段：`id`、`url`、`type`、`text`、`lang`、`published_at`、`author.id`、`author.username`、`author.name`、`author.avatar_url`、`author.followers`、`metrics.likes`、`metrics.comments`、`metrics.shares`、`metrics.favorites`、`metrics.views`、`hashtags`、`mentions`。

每个接口都是同一种结构：列表在 `data.items`，单个在 `data.item`，下一页用 `page.next_cursor`，这次扣了多少在 `meta.billing.amount`，平台不给的字段为 `null` 并在 `meta.unavailable` 里写明。

## 全部 39 个接口

| 类别 | 接口 | 拿到什么 | 价格 | 编号 |
|---|---|---|---|---|
| 视频 | [TikTok 视频搜索](https://dataxapi.com/zh/apis/tiktok/videos/search/?ref=gh-tiktok-api) | 按关键词搜索 TikTok 视频，每页 30 条，可按相关度、点赞数或发布时间排，可限定发布时间。 | $0.002 一次 | `tiktok.videos.search` |
| 视频 | [TikTok 视频评论](https://dataxapi.com/zh/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | 按视频编号或链接取一页 TikTok 评论，每页 50 条：正文、评论者和评论者账号的国家或地区、点赞数、回复数、发布时间。 | $0.002 一次 | `tiktok.videos.comments.list` |
| 视频 | [TikTok 视频字幕](https://dataxapi.com/zh/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | 按视频编号或链接取 TikTok 视频里说的话：全文和带时间的分段，可用 lang 指定字幕语言。 | $0.002 一次 | `tiktok.videos.transcript.get` |
| 视频 | [TikTok 视频详情](https://dataxapi.com/zh/apis/tiktok/videos/get/?ref=gh-tiktok-api) | 按视频编号或链接取一条 TikTok 视频：文案、作者、点赞评论分享收藏播放数、封面和播放地址。 | $0.002 一次 | `tiktok.videos.get` |
| 视频 | [TikTok 推荐流视频](https://dataxapi.com/zh/apis/tiktok/videos/trending/?ref=gh-tiktok-api) | 按国家或地区取一批 TikTok“推荐”（For You）页上推给这个国家用户的视频，约 16 条，不翻页：文案、作者、播放点赞评论分享收藏数、发布时间、时长、话题标签、封面和视频地址。是推荐流的一次抽样，每次不同，不是排行榜。 | $0.0015 一次 | `tiktok.videos.trending` |
| 视频 | [TikTok 无水印视频下载地址](https://dataxapi.com/zh/apis/tiktok/videos/media/get/?ref=gh-tiktok-api) | 给一条 TikTok 视频或图文的编号或链接，返回它的全部文件地址：无水印视频的各档清晰度（带宽高、编码、码率、大小和过期时间）、封面、背景音乐，图文另给每张图片。签名里写了过期时间的都给出 expires_at，过期了再调一次即可。 | $0.002 一次 | `tiktok.videos.media.get` |
| 账号 | [TikTok 用户资料](https://dataxapi.com/zh/apis/tiktok/users/get/?ref=gh-tiktok-api) | 按账号名或编号取 TikTok 用户资料：显示名、简介、粉丝数、关注数、作品数、获赞数、是否认证。 | $0.002 一次 | `tiktok.users.get` |
| 账号 | [TikTok 用户作品](https://dataxapi.com/zh/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | 按账号名取一页 TikTok 用户发布的视频，每页 10 条：文案、互动数、发布时间、封面和播放地址，可按最新或最热排。 | $0.002 一次 | `tiktok.users.videos.list` |
| 账号 | [TikTok 用户搜索](https://dataxapi.com/zh/apis/tiktok/users/search/?ref=gh-tiktok-api) | 按关键词搜索 TikTok 账号，每页 30 个：账号名、显示名、粉丝数、关注数、作品数、获赞数。 | $0.002 一次 | `tiktok.users.search` |
| 账号 | [TikTok 用户粉丝列表](https://dataxapi.com/zh/apis/tiktok/users/followers/list/?ref=gh-tiktok-api) | 按账号名取一页关注该 TikTok 用户的账号，每页 50 个，从最新关注的开始：账号名、显示名、简介、粉丝数、关注数、作品数、获赞数，以及账号的国家或地区和语言，可看粉丝分布。 | $0.002 一次 | `tiktok.users.followers.list` |
| 账号 | [TikTok 用户关注列表](https://dataxapi.com/zh/apis/tiktok/users/following/list/?ref=gh-tiktok-api) | 按账号名取一页这个 TikTok 用户关注的账号，每页 20 个，可往后翻：账号名、显示名、头像、注册时间、粉丝数、关注数、作品数、获赞数、账号的国家或地区。 | $0.002 一次 | `tiktok.users.following.list` |
| 账号 | [TikTok 达人粉丝国家分布](https://dataxapi.com/zh/apis/tiktok/users/audience/metrics/?ref=gh-tiktok-api) | 用账号名查一个 TikTok 达人的受众分布在哪些国家、各占多少。 | $0.035 一次 | `tiktok.users.audience.metrics` |
| 账号 | [TikTok 账号所属地区](https://dataxapi.com/zh/apis/tiktok/users/region/get/?ref=gh-tiktok-api) | 用账号名查 TikTok 上登记的账号地区代码。 | $0.0025 一次 | `tiktok.users.region.get` |
| 商城商品 | [TikTok Shop 商品搜索](https://dataxapi.com/zh/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | 按搜索词取 TikTok Shop 美国站的商品：标题、现价和原价、评分、已售件数、店铺。 | $0.002 一次 | `tiktok.shop.products.search` |
| 商城商品 | [TikTok Shop 商品详情](https://dataxapi.com/zh/apis/tiktok/shop/products/get/?ref=gh-tiktok-api) | 按商品编号取 TikTok Shop 美国站的一件商品：标题、文字说明、图片、评分、评价数、已售件数，店铺和它的评分、粉丝数、在售商品数，商品页上显示的价格和运费。页面价比店铺列表和搜索里的价格高约一个运费，列表价用商品搜索取。 | $0.002 一次 | `tiktok.shop.products.get` |
| 商城商品 | [TikTok Shop 商品评价](https://dataxapi.com/zh/apis/tiktok/shop/products/reviews/list/?ref=gh-tiktok-api) | 按商品编号取 TikTok Shop 美国站这件商品排在最前的 10 条买家评价：正文、评分、时间、买的规格、晒图。 | $0.002 一次 | `tiktok.shop.products.reviews.list` |
| 商城商品 | [TikTok Shop 店铺商品](https://dataxapi.com/zh/apis/tiktok/shop/sellers/products/list/?ref=gh-tiktok-api) | 按店铺编号取一页这家 TikTok Shop 美国站店铺在售的商品：标题、现价和原价、评分、评价数、已售件数。 | $0.002 一次 | `tiktok.shop.sellers.products.list` |
| 商城商品 | [TikTok Shop 类目列表](https://dataxapi.com/zh/apis/tiktok/shop/categories/list/?ref=gh-tiktok-api) | 一次取某个站点的整棵 TikTok Shop 类目树：类目编号、名称和上级类目。 | $0.002 一次 | `tiktok.shop.categories.list` |
| 商城商品 | [TikTok Shop 类目商品](https://dataxapi.com/zh/apis/tiktok/shop/categories/products/list/?ref=gh-tiktok-api) | 按站点和类目编号列出 TikTok Shop 商品：销量、价格、店铺和图片。 | $0.002 一次 | `tiktok.shop.categories.products.list` |
| 商城商品 | [TikTok Shop 达人带货数据](https://dataxapi.com/zh/apis/tiktok/shop/creators/get/?ref=gh-tiktok-api) | 用账号名查一个 TikTok 达人的橱窗：粉丝数、带货商品数和累计售出件数。 | $0.0015 一次 | `tiktok.shop.creators.get` |
| 商城商品 | [TikTok Shop 达人橱窗商品](https://dataxapi.com/zh/apis/tiktok/shop/creators/products/list/?ref=gh-tiktok-api) | 用账号名列出一个 TikTok 达人橱窗里的商品：标题、价格、图片和店铺编号。 | $0.0025 一次 | `tiktok.shop.creators.products.list` |
| 商城商品 | [TikTok Shop 搜索联想词](https://dataxapi.com/zh/apis/tiktok/shop/keywords/related/?ref=gh-tiktok-api) | 输入一个词，取 TikTok Shop 美国站搜索框给出的联想词和顺序。 | $0.002 一次 | `tiktok.shop.keywords.related` |
| 商城商品 | [TikTok Shop 商品规格价格](https://dataxapi.com/zh/apis/tiktok/shop/products/skus/list/?ref=gh-tiktok-api) | 用商品号列出 TikTok Shop 美国站商品的每个规格的编号、单价和币种。 | $0.002 一次 | `tiktok.shop.products.skus.list` |
| 商城商品 | [TikTok Shop 热销榜](https://dataxapi.com/zh/apis/tiktok/shop/products/trending/?ref=gh-tiktok-api) | 按站点取 TikTok Shop 热销商品：销量、价格、店铺和图片，支持马来西亚、泰国、菲律宾、新加坡、越南。 | $0.002 一次 | `tiktok.shop.products.trending` |
| 广告 | [TikTok 广告库搜索](https://dataxapi.com/zh/apis/tiktok/ads/search/?ref=gh-tiktok-api) | 按关键词或广告主名字搜 TikTok 公开广告库（欧洲地区投放的广告）：广告主、标题、视频和图片素材、首次和最近一次展示的时间、触达人数档位；最新的在前，一页 12 条。这是广告透明度记录，和创意中心的热门广告是两份数据。 | $0.002 一次 | `tiktok.ads.search` |
| 广告 | [TikTok 广告库按国家搜索](https://dataxapi.com/zh/apis/tiktok/ads/region/search/?ref=gh-tiktok-api) | 按关键词或广告主名称搜索指定国家的 TikTok 广告库。覆盖欧盟和欧洲经济区各国、英国、巴西和土耳其，返回广告标题、广告主、展示日期和触达人数档位。 | $0.002 一次 | `tiktok.ads.region.search` |
| 广告 | [TikTok 广告库广告详情](https://dataxapi.com/zh/apis/tiktok/ads/get/?ref=gh-tiktok-api) | 按编号或链接取 TikTok 公开广告库里的一条广告：广告主、标题、视频和图片素材、落地页、首次和最近一次展示的时间、投放的国家、投放目标。 | $0.002 一次 | `tiktok.ads.get` |
| 创意中心 | [TikTok 创意中心按国家查热门广告](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/list/?ref=gh-tiktok-api) | 查指定国家或地区的 TikTok 创意中心热门广告，返回视频、文案、点赞数、点击率排名、预算档、投放目标，以及落地页和落地页域名、实际投放的国家。可按行业、目标和语言筛选。一次要 10–25 秒。 | $0.07 一次 | `tiktok.creative_center.ads.top.list` |
| 创意中心 | [TikTok 创意中心热门广告详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/get/?ref=gh-tiktok-api) | 按编号取 TikTok 创意中心的一条热门广告（Top Ads）：广告视频、文案、品牌名、落地页、点赞数、评论数、分享数、时长、投放目标、行业代号、投放的国家。 | $0.002 一次 | `tiktok.creative_center.ads.get` |
| 创意中心 | [TikTok 创意中心热门广告逐秒表现](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/metrics/?ref=gh-tiktok-api) | 按编号取 TikTok 创意中心一条热门广告的逐秒表现（素材页上的“互动时间分析”）：视频每一秒的点击率、转化率、点击数、转化数或观众留存（五选一），创意中心标出的高光秒数，以及这条素材在同行业里的百分位。 | $0.002 一次 | `tiktok.creative_center.ads.metrics` |
| 创意中心 | [TikTok 创意中心热门广告素材详情](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/get/?ref=gh-tiktok-api) | 按素材编号查 TikTok 创意中心热门广告详情，包括实际投放国家、落地页、预算档、点击率排名、投放目标和互动数。返回创意中心提供的关键词、创意模式标签和配音标记。 | $0.002 一次 | `tiktok.creative_center.ads.top.get` |
| 创意中心 | [TikTok 热门广告搜索（关键词与投放国家）](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/top/search/?ref=gh-tiktok-api) | 按关键词查在指定国家或地区投放过的 TikTok 创意中心热门广告，每次最多返回 20 条；加 view=full 才带视频地址、点赞评论分享数和素材记录里的投放国家或地区（有值时）。 | $0.12 一次 | `tiktok.creative_center.ads.top.search` |
| 创意中心 | [TikTok 创意中心热门广告搜索](https://dataxapi.com/zh/apis/tiktok/creative_center/ads/search/?ref=gh-tiktok-api) | 按关键词搜 TikTok 创意中心的热门广告（Top Ads）：广告视频、文案、品牌名、点赞数、时长、投放目标；一次看一个国家，可选统计周期，按推荐或点赞数排序。一页 20 条。这是表现好的广告素材展示，不是广告库：没有投放时间。 | $0.002 一次 | `tiktok.creative_center.ads.search` |
| 评论 | [TikTok 评论回复](https://dataxapi.com/zh/apis/tiktok/comments/replies/list/?ref=gh-tiktok-api) | 按评论编号和它所在的视频编号取一页回复，每页 20 条：正文、回复者、点赞数、发布时间、回复的是哪一条。 | $0.002 一次 | `tiktok.comments.replies.list` |
| 话题标签 | [TikTok 话题作品](https://dataxapi.com/zh/apis/tiktok/hashtags/videos/list/?ref=gh-tiktok-api) | 按话题名取一页带这个话题的 TikTok 视频，每页约 20 条：文案、作者、互动数、封面和播放地址。 | $0.002 一次 | `tiktok.hashtags.videos.list` |
| 热榜和趋势 | [TikTok 热门话题标签](https://dataxapi.com/zh/apis/tiktok/trends/list/?ref=gh-tiktok-api) | 取 TikTok 某个国家最近 7 天或 30 天的热门话题标签前 20 名：名次、标签名、编号、播放数、发布的视频数。 | $0.002 一次 | `tiktok.trends.list` |
| 热榜和趋势 | [TikTok 话题榜历史快照](https://dataxapi.com/zh/apis/tiktok/trends/history/list/?ref=gh-tiktok-api) | 按国家和行业查每日话题榜，每份最多三个话题，名次可能不连续。存档始于 2026-12-03，部分日期或行业缺失。7、30、90 天是每份榜的统计周期。每页最多 50 份。 | $0.002 一次 | `tiktok.trends.history.list` |
| 音乐 | [TikTok 音乐详情](https://dataxapi.com/zh/apis/tiktok/music/get/?ref=gh-tiktok-api) | 按声音（音乐）编号或音乐页链接取一首 TikTok 声音：名字、作者、时长、专辑、封面，以及 TikTok 计的用它发布的视频数。可以是曲库里的歌，也可以是某条视频的原声。 | $0.001 一次 | `tiktok.music.get` |
| 音乐 | [TikTok 音乐下的视频](https://dataxapi.com/zh/apis/tiktok/music/videos/list/?ref=gh-tiktok-api) | 按声音（音乐）编号或音乐页链接取一页用这个声音发布的 TikTok 视频，即音乐页上列的视频，一页约 12 条，可往后翻：文案、作者、播放点赞评论分享收藏数、发布时间、时长、话题标签、封面和视频地址。 | $0.001 一次 | `tiktok.music.videos.list` |

## 接进 AI（MCP）

一条命令接好的办法在[上面](#让-ai-直接用一条命令接好)。要自己配，先拿 Key。Claude Code：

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

接上以后直接用中文问，比如：找 TikTok 上最近一个月露营咖啡的视频，看哪些达人反复出现。AI 花钱前可以先免费查接口和价格。也可以装成技能：`npx skills add data-x-api/skills`。

## 常见问题

### TikTok 数据 API 替代方案：每 1,000 条视频、评论多少钱，逐家对比

TikTok 自己的 Research API 只给非商业的研究机构，创作者、广告主和商业用户都不能申请。用 DataXAPI，按关键词搜视频每次 $0.002、30 条，1,000 条约 $0.068；视频评论每次 50 条，1,000 条 $0.04，不用订阅，也不用 TikTok 账号。其他几家公开的价格，1,000 条视频从约 $0.05 到 $3.7，看套餐和月度额度用不用得满（2026-12-03 读取各家价格页）。试用金 $0.1，按所选接口单价扣费，失败不收费。

完整说明：https://dataxapi.com/zh/answers/tiktok-data-api-alternatives-price-per-1000-videos/?ref=gh-tiktok-api

### TikTok 评论怎么导出 CSV

跑 dataxapi run comments platform=tiktok id=视频编号 pages=10 --out comments.csv。每页 50 条，最多取 500 条，写成 CSV：评论编号、正文、评论者、点赞、回复数、时间。每页 $0.002，共 $0.02。不用你的 TikTok 账号。DataXAPI 有多个TikTok接口，一次 $0.001 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/export-tiktok-comments-csv/?ref=gh-tiktok-api

### TikTok 达人的粉丝数和视频数据怎么批量查？一批账号的粉丝、获赞、近期播放和互动率

把达人的账号名列成一张表，每个账号调一次 tiktok.users.get 取粉丝数、关注数、作品数和获赞数，再调一次 tiktok.users.videos.list 取一页视频（10 条）的播放、点赞、评论和分享；查 100 个达人，资料 $0.2、一页视频 $0.2，不用 TikTok 账号，也不用达人授权。TikTok 官方给品牌找达人的是 TikTok One：在网页里筛出达人，再逐个打开看详情，它的帮助页没有提到导出或 API（2026-12-03 读取）。DataXAPI 有多个TikTok接口，一次 $0.001 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/tiktok-creators-followers-video-stats-bulk/?ref=gh-tiktok-api

### 不要卖家授权，怎么用 API 取 TikTok Shop 的商品数据？

不用卖家授权。TikTok Shop 的官方开放接口是给卖家和服务商管理自己店铺用的，要店铺授权；要看任意商品，DataXAPI 按搜索词、商品编号、店铺编号取美国站的商品、价格、评分、销量和评价，每次 $0.002。DataXAPI 有多个TikTok接口，一次 $0.001 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/tiktok-shop-product-data-api/?ref=gh-tiktok-api

### TikTok 广告资料库怎么批量查

50 个词各翻 5 页约 3,000 条广告，$0.5：tiktok.ads.search 一页 12 条、$0.002，tiktok.ads.get 补落地页，tiktok.creative_center.ads.search 看某个国家的热门广告。广告库收的是在欧洲投放的广告；热门广告是另一份数据。DataXAPI 有多个TikTok接口，一次 $0.001 起，失败不收费。试用金 $0.1，能调几次取决于接口单价。

完整说明：https://dataxapi.com/zh/answers/tiktok-ad-library-bulk-search/?ref=gh-tiktok-api

### 要不要平台账号、Cookie 或扫码？

不要。只要一把 DataXAPI Key，不碰你的账号，也就不存在账号被风控的问题。

### 调用出错扣钱吗？

不扣。每次返回里的 `meta.billing.amount` 写明这次扣了多少（美元）。

### 数据有多新？

默认在你调用时从平台实时读取，返回里的 `meta.fetched_at` 写明读取时间。

### 怎么翻页？

列表接口一次返回一页，把返回里的 `page.next_cursor` 作为 `cursor` 传回去取下一页，每一页单独计费。

## 相关仓库

- [social-media-monitor](https://github.com/data-x-api/social-media-monitor)：每天自动盯 TikTok 账号、关键词和视频，有新的、涨得快的推到飞书、企业微信、钉钉、Slack、Discord
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts)：批量把 TikTok 视频转成文字：贴一批链接或给一个博主，每条一份逐字稿，另有总表
- [social-media-export](https://github.com/data-x-api/social-media-export)：按关键词批量导出 15 个平台的帖子和评论，存成 CSV、JSON，断了接着取
- [youtube-transcript-fallback](https://github.com/data-x-api/youtube-transcript-fallback)：youtube-transcript-api 在服务器上被拦时自动换一条路取字幕
- [competitor-ads-finder](https://github.com/data-x-api/competitor-ads-finder)：一个官网域名查 Meta、Google、TikTok、LinkedIn 四个广告库，合成一张 CSV
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder)：给一个关键词找低粉爆款：粉丝不多却火了的内容，按赞是粉丝的几倍排
- 其他平台的接口：[抖音](https://github.com/data-x-api/douyin-api)、[小红书](https://github.com/data-x-api/xiaohongshu-api)、[公众号和微信](https://github.com/data-x-api/wechat-api)、[视频号](https://github.com/data-x-api/wechat-channels-api)、[微博](https://github.com/data-x-api/weibo-api)、[B站](https://github.com/data-x-api/bilibili-api)、[知乎](https://github.com/data-x-api/zhihu-api)、[快手](https://github.com/data-x-api/kuaishou-api)、[AI 回答](https://github.com/data-x-api/ai-answers-api)、[电商](https://github.com/data-x-api/ecommerce-data-api)、[X（推特）](https://github.com/data-x-api/x-twitter-api)、[YouTube](https://github.com/data-x-api/youtube-api)、[Reddit](https://github.com/data-x-api/reddit-api)、[Instagram](https://github.com/data-x-api/instagram-api)、[广告库](https://github.com/data-x-api/ad-library-api)
- [全部教程和问答](https://github.com/data-x-api/dataxapi/tree/main/docs/zh)

## License

MIT

<sub>接口和价格取自 DataXAPI 的目录 1de0c4eb5998179e、价格版本 192；以 [dataxapi.com/zh/apis](https://dataxapi.com/zh/apis/?ref=gh-tiktok-api) 为准。</sub>
