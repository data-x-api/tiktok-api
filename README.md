# TikTok API without a developer app: search videos, comments, transcripts, creators, followers, ads and TikTok Shop

English | [简体中文](README.zh-CN.md)

The TikTok API from DataXAPI searches TikTok videos by keyword and reads comments, transcripts, creators, followers, hashtags and sounds as JSON. It also covers TikTok Shop products, the TikTok Ads Library and Creative Center. There are 39 endpoints from $0.001 a call, and you need no TikTok account or developer app. Errors are not charged.

[Get a key](https://dataxapi.com/signin/?button=gh-tiktok-api) ($0.10 of free trial credit, up to 100 calls here, no card) · [All endpoints](https://dataxapi.com/apis/?ref=gh-tiktok-api) · [Prices](https://dataxapi.com/pricing/?ref=gh-tiktok-api) · [Connect your AI in one command](#let-your-ai-use-it-one-command)

## What you can do

| Task | Endpoint | Price | Guide |
|---|---|---|---|
| Search TikTok videos by keyword | [`tiktok.videos.search`](https://dataxapi.com/apis/tiktok/videos/search/?ref=gh-tiktok-api) | $0.002 a call |  |
| Export the comments under a video | [`tiktok.videos.comments.list`](https://dataxapi.com/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | $0.002 a call | [Read](https://dataxapi.com/guides/tiktok-comments-python/) |
| Get a video's transcript | [`tiktok.videos.transcript.get`](https://dataxapi.com/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | $0.002 a call | [Read](https://github.com/data-x-api/dataxapi/blob/main/docs/guides/bulk-youtube-tiktok-transcripts.md) |
| Followers, likes and bio of an account | [`tiktok.users.get`](https://dataxapi.com/apis/tiktok/users/get/?ref=gh-tiktok-api) | $0.002 a call |  |
| Every video of an account | [`tiktok.users.videos.list`](https://dataxapi.com/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | $0.002 a call |  |
| Search TikTok Shop products | [`tiktok.shop.products.search`](https://dataxapi.com/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | $0.002 a call | [Read](https://dataxapi.com/guides/tiktok-shop-product-reviews/) |
| Search the TikTok Ads Library | [`tiktok.ads.search`](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-tiktok-api) | $0.002 a call |  |
| What is trending | [`tiktok.trends.list`](https://dataxapi.com/apis/tiktok/trends/list/?ref=gh-tiktok-api) | $0.002 a call |  |

## Let your AI use it: one command

Works for Claude Code, Codex, Cursor and WorkBuddy. [Sign up](https://dataxapi.com/signin/?button=gh-tiktok-api) (free trial, no card), install Node.js 20 or later, open the client once and quit it, then run:

```bash
npx -y dataxapi@latest connect
```

Check the code in your browser and approve. There is no key to copy. It backs up your config and adds only the DataXAPI entry; add `--undo` to remove it. Open the client again and ask:

> Find TikTok videos about camping coffee from the last month and tell me which creators keep coming up.

Looking up endpoints and prices is free, so you can have it quote first. For other clients, see [manual setup](#use-it-in-claude-cursor-or-chatgpt-mcp).

## No code: export free on the site

Open the page, paste a link and save the CSV. **No sign-up**, free, with a daily limit:

- [TikTok comment export](https://dataxapi.com/tools/tiktok-comment-export/?ref=gh-tiktok-api): the first 100
- [TikTok profile viewer](https://dataxapi.com/tools/tiktok-profile-viewer/?ref=gh-tiktok-api): the latest 30

To export while you browse, use the [browser extension](https://dataxapi.com/tools/browser-extension/?ref=gh-tiktok-api): one click saves comments, posts and search results to Excel, pay per use past the free part.

## Quick start

[Create a key](https://dataxapi.com/signin/?button=gh-tiktok-api), put it in `DATAXAPI_API_KEY`, then:

```bash
# TikTok video search: $0.002 a call
curl -G "https://api.dataxapi.com/v1/tiktok/videos/search" \
  -H "Authorization: Bearer $DATAXAPI_API_KEY" \
  --data-urlencode 'query=space station'
```

The same call in Python:

```python
# pip install dataxapi
from dataxapi import DataXAPI

dx = DataXAPI()  # DATAXAPI_API_KEY
result = dx.tiktok.videos.search(query="space station")
for item in result["data"]["items"]:
    print(item)
print(result["meta"]["billing"]["amount"])
```

Or run the script in `examples/`: Python 3.9 or later and nothing else. It tells you the cost first and makes the calls only when you add `--yes`.

| Script | What it does | Command |
|---|---|---|
| [quickstart.py](examples/quickstart.py) | Takes a few pages and saves them as CSV | `cd examples && python3 quickstart.py 'space station' --english` |

To watch accounts, keywords and videos on TikTok every day without code, use [social-media-monitor](https://github.com/data-x-api/social-media-monitor): it reports what is new and what is growing fast, and posts it to Slack or Discord.

## What you get

A real call of 2026-12-25, `tiktok.videos.search` with `query=camping coffee`: 30 items for $0.002. Some of them:

| Content | Published | Views | Likes | Comments | Saves | Shares |
|---|---|---:|---:|---:|---:|---:|
| Coffee outside just taste better🏜️ Coffee Lab #campinglife #Outdoors #de… | 2026-11-21 | 18,557 | 1720 | 39 | 213 | 21 |
| What’s your favorite way to make coffee when you’re camping? #granolagir… | 2026-09-30 | 10,887 | 902 | 39 | 150 | 29 |
| // Brewing coffee with a view ⛺️☕️ #campcoffee #campingcoffee #campingse… | 2026-06-01 | 5055 | 108 | 5 | 28 | 22 |
| iced salted honey cinnamon latte 🤭 #campcoffee #campinglife #weoutside #… | 2026-08-26 | 15,409 | 1841 | 45 | 200 | 79 |
| Cowboy coffee, campfire cooking, and a view #coffee #view #cowboycoffee… | 2026-10-22 | 202,458 | 24,023 | 144 | 1517 | 4929 |

Fields of each item: `id`, `url`, `type`, `text`, `lang`, `published_at`, `author.id`, `author.username`, `author.name`, `author.avatar_url`, `author.followers`, `metrics.likes`, `metrics.comments`, `metrics.shares`, `metrics.favorites`, `metrics.views`, `hashtags`, `mentions`.

Every endpoint answers in one shape: a list in `data.items` or one object in `data.item`, the next page in `page.next_cursor`, what the call cost in `meta.billing.amount`. A field the platform does not give is `null` and named in `meta.unavailable`.

## All 39 endpoints

| Group | Endpoint | What you get | Price | ID |
|---|---|---|---|---|
| Videos | [TikTok video search](https://dataxapi.com/apis/tiktok/videos/search/?ref=gh-tiktok-api) | Search TikTok videos by keyword, 30 a page; sort by relevance, likes or time posted, and limit how recently they were posted. | $0.002 a call | `tiktok.videos.search` |
| Videos | [TikTok video comments](https://dataxapi.com/apis/tiktok/videos/comments/list/?ref=gh-tiktok-api) | Get a page of comments on a TikTok video by ID or link, 50 a page: text, commenter, likes, reply count, time posted. Each comment also says the commenter account's country or region. | $0.002 a call | `tiktok.videos.comments.list` |
| Videos | [TikTok video transcript](https://dataxapi.com/apis/tiktok/videos/transcript/get/?ref=gh-tiktok-api) | Get what is said in a TikTok video by ID or link: the whole text and timed segments. lang chooses the language of the captions. | $0.002 a call | `tiktok.videos.transcript.get` |
| Videos | [TikTok video detail](https://dataxapi.com/apis/tiktok/videos/get/?ref=gh-tiktok-api) | Get one TikTok video by ID or link: caption, author, like, comment, share, favorite and play counts, cover and play address. | $0.002 a call | `tiktok.videos.get` |
| Videos | [TikTok For You feed sample](https://dataxapi.com/apis/tiktok/videos/trending/?ref=gh-tiktok-api) | Get a batch of the videos TikTok's For You feed serves a viewer in one country, about 16, no further pages: caption, author, views, likes, comments, shares and saves, time posted, length, hashtags, cover and video address. It is a sample of the feed, different each time, not a ranked chart. | $0.0015 a call | `tiktok.videos.trending` |
| Videos | [TikTok video downloader, no watermark](https://dataxapi.com/apis/tiktok/videos/media/get/?ref=gh-tiktok-api) | Give a TikTok video or photo post by ID or link and get the address of every file it has: the video without watermark in each quality (with width, height, codec, bit rate, size and when it expires), the cover, the background music, and each picture of a photo post. Where a signature says when an address expires, expires_at says so; another call gives new ones. | $0.002 a call | `tiktok.videos.media.get` |
| Ads | [TikTok Ads Library search](https://dataxapi.com/apis/tiktok/ads/search/?ref=gh-tiktok-api) | Search TikTok's public Ads Library (ads shown in Europe) by keyword or by the advertiser's name: advertiser, headline, videos and images, when each was first and last shown, and a bracket of people reached; newest first, 12 ads a page. This is the transparency record of ads, a different set from the Creative Center's Top Ads. | $0.002 a call | `tiktok.ads.search` |
| Ads | [TikTok Ads Library search by country](https://dataxapi.com/apis/tiktok/ads/region/search/?ref=gh-tiktok-api) | Search a country's TikTok Ads Library by keyword or advertiser name. Covers the EU, EEA, United Kingdom, Brazil and Turkey, returning ad headlines, advertiser names, dates shown and reach brackets. | $0.002 a call | `tiktok.ads.region.search` |
| Ads | [TikTok Ads Library ad detail](https://dataxapi.com/apis/tiktok/ads/get/?ref=gh-tiktok-api) | Get one ad of TikTok's public Ads Library by its ID or link: advertiser, headline, videos and images, landing page, when it was first and last shown, the countries it was shown in and the campaign's objective. | $0.002 a call | `tiktok.ads.get` |
| Accounts | [TikTok user profile](https://dataxapi.com/apis/tiktok/users/get/?ref=gh-tiktok-api) | Get a TikTok user's profile by handle or ID: name, bio, follower, following and video counts, likes received, verification. | $0.002 a call | `tiktok.users.get` |
| Accounts | [TikTok user videos](https://dataxapi.com/apis/tiktok/users/videos/list/?ref=gh-tiktok-api) | Get a page of the videos a TikTok user posted, by handle, 10 a page: caption, engagement counts, time posted, cover and play address; newest or most popular first. | $0.002 a call | `tiktok.users.videos.list` |
| Accounts | [TikTok user search](https://dataxapi.com/apis/tiktok/users/search/?ref=gh-tiktok-api) | Search TikTok accounts by keyword, 30 a page: handle, name, follower, following and video counts, likes received. | $0.002 a call | `tiktok.users.search` |
| Accounts | [TikTok user followers](https://dataxapi.com/apis/tiktok/users/followers/list/?ref=gh-tiktok-api) | Get a page of the accounts following a TikTok user, by handle, 50 a page, newest followers first: handle, name, bio, follower, following and video counts, likes received, and each account's country or region and language, for where the followers are. | $0.002 a call | `tiktok.users.followers.list` |
| Accounts | [TikTok user following](https://dataxapi.com/apis/tiktok/users/following/list/?ref=gh-tiktok-api) | Get a page of the accounts a TikTok user follows, by handle, 20 a page with more pages behind a cursor: handle, name, avatar, when the account was made, follower, following and video counts, likes received, and the account's country or region. | $0.002 a call | `tiktok.users.following.list` |
| Accounts | [TikTok audience by country](https://dataxapi.com/apis/tiktok/users/audience/metrics/?ref=gh-tiktok-api) | See which countries a TikTok creator's audience comes from and each country's share, by username. | $0.035 a call | `tiktok.users.audience.metrics` |
| Accounts | [TikTok account region](https://dataxapi.com/apis/tiktok/users/region/get/?ref=gh-tiktok-api) | Look up the region code TikTok holds for an account, by username. | $0.0025 a call | `tiktok.users.region.get` |
| Comments | [TikTok comment replies](https://dataxapi.com/apis/tiktok/comments/replies/list/?ref=gh-tiktok-api) | Get a page of the replies to a TikTok comment, by the comment's ID and its video's ID, 20 a page: text, replier, likes, time posted, which reply it answers. | $0.002 a call | `tiktok.comments.replies.list` |
| Hashtags | [TikTok hashtag videos](https://dataxapi.com/apis/tiktok/hashtags/videos/list/?ref=gh-tiktok-api) | Get a page of the TikTok videos under a hashtag, by its name, about 20 a page: caption, author, engagement counts, cover and play address. | $0.002 a call | `tiktok.hashtags.videos.list` |
| Shop products | [TikTok Shop product search](https://dataxapi.com/apis/tiktok/shop/products/search/?ref=gh-tiktok-api) | Search the products of TikTok Shop in the United States by terms: title, current and original price, rating, units sold, shop. | $0.002 a call | `tiktok.shop.products.search` |
| Shop products | [TikTok Shop product detail](https://dataxapi.com/apis/tiktok/shop/products/get/?ref=gh-tiktok-api) | Get a TikTok Shop product in the United States by its ID: title, description, pictures, rating, reviews, units sold, the shop with its rating, followers and products on sale, and the price and shipping fee its page shows. The page's price runs about a shipping fee above the price in the shop's list and the search, which the product search gives. | $0.002 a call | `tiktok.shop.products.get` |
| Shop products | [TikTok Shop product reviews](https://dataxapi.com/apis/tiktok/shop/products/reviews/list/?ref=gh-tiktok-api) | Get the first 10 buyers' reviews of a TikTok Shop product in the United States by the product's ID: text, rating, time, variant bought, pictures. | $0.002 a call | `tiktok.shop.products.reviews.list` |
| Shop products | [TikTok Shop seller products](https://dataxapi.com/apis/tiktok/shop/sellers/products/list/?ref=gh-tiktok-api) | Get a page of the products a TikTok Shop seller in the United States has on sale by the seller's ID: title, current and original price, rating, reviews, units sold. | $0.002 a call | `tiktok.shop.sellers.products.list` |
| Shop products | [TikTok Shop categories](https://dataxapi.com/apis/tiktok/shop/categories/list/?ref=gh-tiktok-api) | Get a market's whole TikTok Shop category tree in one call: category ID, name and parent. | $0.002 a call | `tiktok.shop.categories.list` |
| Shop products | [TikTok Shop category products](https://dataxapi.com/apis/tiktok/shop/categories/products/list/?ref=gh-tiktok-api) | List TikTok Shop products by market and category ID: units sold, price, shop and images. | $0.002 a call | `tiktok.shop.categories.products.list` |
| Shop products | [TikTok Shop creator sales](https://dataxapi.com/apis/tiktok/shop/creators/get/?ref=gh-tiktok-api) | Look up a TikTok creator's shop by username: followers, products promoted and total units sold. | $0.0015 a call | `tiktok.shop.creators.get` |
| Shop products | [TikTok Shop creator showcase](https://dataxapi.com/apis/tiktok/shop/creators/products/list/?ref=gh-tiktok-api) | List the products in a TikTok creator's showcase by username: title, price, images and shop ID. | $0.0025 a call | `tiktok.shop.creators.products.list` |
| Shop products | [TikTok Shop keyword suggestions](https://dataxapi.com/apis/tiktok/shop/keywords/related/?ref=gh-tiktok-api) | Enter a word and get what the TikTok Shop US search box suggests, in order. | $0.002 a call | `tiktok.shop.keywords.related` |
| Shop products | [TikTok Shop variant prices](https://dataxapi.com/apis/tiktok/shop/products/skus/list/?ref=gh-tiktok-api) | Look up a TikTok Shop US product by ID to get each SKU’s ID, price and currency. | $0.002 a call | `tiktok.shop.products.skus.list` |
| Shop products | [TikTok Shop best sellers](https://dataxapi.com/apis/tiktok/shop/products/trending/?ref=gh-tiktok-api) | Get the best-selling TikTok Shop products of a market with units sold, price and shop: Malaysia, Thailand, the Philippines, Singapore and Vietnam. | $0.002 a call | `tiktok.shop.products.trending` |
| TikTok Creative Center | [TikTok Creative Center Top Ads by country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/list/?ref=gh-tiktok-api) | Get TikTok Creative Center Top Ads for a selected country, including video, caption, likes, click-through rank, budget tier, campaign objective, the landing page and its domain, and the countries each ad ran in. Filter by industry, objective and language. A call takes 10–25 seconds. | $0.07 a call | `tiktok.creative_center.ads.top.list` |
| TikTok Creative Center | [TikTok Creative Center Top Ad detail](https://dataxapi.com/apis/tiktok/creative_center/ads/get/?ref=gh-tiktok-api) | Get one Top Ad of TikTok's Creative Center by its ID: the ad's video, caption, brand name, landing page, likes, comments, shares, length, campaign objective, industry code and the countries it ran in. | $0.002 a call | `tiktok.creative_center.ads.get` |
| TikTok Creative Center | [TikTok Creative Center Top Ad second by second](https://dataxapi.com/apis/tiktok/creative_center/ads/metrics/?ref=gh-tiktok-api) | Get one Top Ad of TikTok's Creative Center second by second (its page's "Interactive time analysis"): the click-through rate, conversion rate, clicks, conversions or viewer retention at each second of the video (one of the five), the seconds the Creative Center marks as highlights, and where the material stands in its industry. | $0.002 a call | `tiktok.creative_center.ads.metrics` |
| TikTok Creative Center | [TikTok Creative Center Top Ads material detail](https://dataxapi.com/apis/tiktok/creative_center/ads/top/get/?ref=gh-tiktok-api) | Get TikTok Creative Center Top Ad details by material ID, including where it ran, its landing page, budget tier, click-through rank, campaign objectives and engagement counts. Includes Creative Center's keywords, creative pattern labels and voice-over flag when available. | $0.002 a call | `tiktok.creative_center.ads.top.get` |
| TikTok Creative Center | [TikTok Top Ads search by keyword and country](https://dataxapi.com/apis/tiktok/creative_center/ads/top/search/?ref=gh-tiktok-api) | Up to 20 TikTok Top Ads a call that ran in one country, by keyword; view=full adds any videos, engagement and markets. | $0.12 a call | `tiktok.creative_center.ads.top.search` |
| TikTok Creative Center | [TikTok Creative Center Top Ads search](https://dataxapi.com/apis/tiktok/creative_center/ads/search/?ref=gh-tiktok-api) | Search the Top Ads of TikTok's Creative Center by keyword: the ad's video, caption, brand name, likes, length and campaign objective; one country at a time, over a chosen period, in the Creative Center's own order or by likes. 20 ads a page. This is a showcase of ads that did well, not an ad library: it has no dates. | $0.002 a call | `tiktok.creative_center.ads.search` |
| Trends and hot lists | [TikTok trending hashtags](https://dataxapi.com/apis/tiktok/trends/list/?ref=gh-tiktok-api) | Get the top 20 trending hashtags on TikTok in one country over the last 7 or 30 days: rank, name, ID, views and the number of videos posted with each. | $0.002 a call | `tiktok.trends.list` |
| Trends and hot lists | [TikTok hashtag ranking snapshots](https://dataxapi.com/apis/tiktok/trends/history/list/?ref=gh-tiktok-api) | Up to three hashtags per daily market and industry ranking. Ranks may have gaps. Snapshots start on 2026-12-03 and coverage varies. Each ranking measures 7, 30 or 90 days. Up to 50 snapshots per page. | $0.002 a call | `tiktok.trends.history.list` |
| Sounds | [TikTok sound detail](https://dataxapi.com/apis/tiktok/music/get/?ref=gh-tiktok-api) | Get one TikTok sound (music) by its ID or the link to its music page: name, author, length, album, cover, and the number of videos posted with it as TikTok counts them. A song of the library or a video's original sound. | $0.001 a call | `tiktok.music.get` |
| Sounds | [TikTok sound videos](https://dataxapi.com/apis/tiktok/music/videos/list/?ref=gh-tiktok-api) | Get a page of the TikTok videos posted with a sound, as its music page lists them, by the sound's ID or the link to its music page, about 12 a page with more pages behind a cursor: caption, author, views, likes, comments, shares and saves, time posted, length, hashtags, cover and video address. | $0.001 a call | `tiktok.music.videos.list` |

## Use it in Claude, Cursor or ChatGPT (MCP)

The one-command way is [above](#let-your-ai-use-it-one-command). To set it up by hand, get a key first. Claude Code:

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

## Questions

### Do I need a TikTok account or a developer app?

No. One DataXAPI key is all you need. You sign up with an email address or a Google account.

### How is this different from TikTok's official API?

TikTok's Research API is for approved non-commercial researchers; [its FAQ](https://developers.tiktok.com/doc/research-api-faq) says creators, advertisers and commercial users are not eligible. Its Display API reads the profile and videos of a user who authorizes your app. DataXAPI reads public videos, comments and accounts with one key and no application.

### How do I get TikTok transcripts in bulk?

Paste a list of links, or a creator's page, into [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): one command writes a Markdown file per video and a table, and shows the price first.

### TikTok data API alternatives in 2026: price per 1,000 videos and comments compared

TikTok's own Research API is for non-commercial researchers only: creators, advertisers and commercial users cannot get it. With DataXAPI a keyword search is $0.002 for 30 videos, about $0.068 for 1,000, and a video's comments come 50 a call, $0.04 for 1,000, with no subscription and no TikTok account. The other services' public prices for 1,000 videos run from about $0.05 to $3.7, by plan and by whether a monthly allowance is used in full (each read on its pricing page on 2026-12-03). The $0.1 trial credit is spent at each endpoint’s price. Failed calls are free.

The whole answer: https://dataxapi.com/answers/tiktok-data-api-alternatives-price-per-1000-videos/?ref=gh-tiktok-api

### How do I export TikTok comments to CSV?

Run dataxapi run comments platform=tiktok id=VIDEO_ID pages=10 --out comments.csv. It takes up to 500 comments at 50 a page, as a CSV of comment ID, text, commenter, likes, replies and time, and comes to $0.02 at $0.002 a page. No TikTok account of yours is used. DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/export-tiktok-comments-csv/?ref=gh-tiktok-api

### How to look up TikTok creators' followers and video stats in bulk: followers, likes and recent views

List the creators' handles, call tiktok.users.get once for each to get followers, following, video count and likes received, and tiktok.users.videos.list once for the plays, likes, comments and shares of a page of their videos (10); 100 creators come to $0.2 for the profiles and $0.2 for a page of videos each, with no TikTok account and no creator's authorization. TikTok One, TikTok's own place for brands to find creators, filters creators in its web app and opens them one by one, and its help pages mention no export or API (read on 2026-12-03). DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/tiktok-creators-followers-video-stats-bulk/?ref=gh-tiktok-api

### TikTok Shop product data API without seller authorization

No seller authorization needed. TikTok Shop's official API is for sellers and their partners to run their own shops, with the shop's authorization. To read any product, DataXAPI gets US-store products by search term, product ID or shop ID, with price, rating, units sold and reviews, at $0.002 a call. DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/tiktok-shop-product-data-api/?ref=gh-tiktok-api

### How do I search TikTok's Ad Library in bulk?

50 keywords at 5 pages each come to $0.5 for about 3,000 ads: tiktok.ads.search gives 12 ads a page at $0.002, tiktok.ads.get adds an ad's landing page, and tiktok.creative_center.ads.search shows a country's Top Ads. The library covers ads shown in Europe; Top Ads is a separate set. DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/tiktok-ad-library-bulk-search/?ref=gh-tiktok-api

### Can ChatGPT read TikTok?

It can once DataXAPI is connected: add DataXAPI's MCP server to ChatGPT as a connector, and ChatGPT can search TikTok, read a video's counts and transcript, and go through its comments. DataXAPI reads TikTok with 30+ endpoints, from $0.001 a call; failed calls are free. Trial credit: $0.1, charged at each endpoint’s price.

The whole answer: https://dataxapi.com/answers/can-chatgpt-read-tiktok/?ref=gh-tiktok-api

### Am I charged when a call fails?

No, errors are not charged. `meta.billing.amount` in each answer is what that call cost, in US dollars.

### How do I get the next page?

Where an answer has a `page.next_cursor`, send it back as `cursor` with the same parameters. Each page is a call of its own.

## Related repositories

- [social-media-export](https://github.com/data-x-api/social-media-export): export posts and comments from 15 platforms by keyword to CSV and JSON
- [bulk-video-transcripts](https://github.com/data-x-api/bulk-video-transcripts): transcripts of YouTube, TikTok and Chinese videos in bulk
- [social-media-monitor](https://github.com/data-x-api/social-media-monitor): watch accounts and keywords every day, reports to Slack or Discord
- [youtube-transcript-fallback](https://github.com/data-x-api/youtube-transcript-fallback): keeps youtube-transcript-api code working when YouTube blocks the server
- [competitor-ads-finder](https://github.com/data-x-api/competitor-ads-finder): a competitor's ads from Meta, Google, TikTok and LinkedIn in one CSV
- [viral-video-finder](https://github.com/data-x-api/viral-video-finder): viral videos in any niche from creators with few followers, ranked by outlier score
- Other platforms: [Douyin](https://github.com/data-x-api/douyin-api), [Xiaohongshu (RedNote)](https://github.com/data-x-api/xiaohongshu-api), [WeChat](https://github.com/data-x-api/wechat-api), [WeChat Channels](https://github.com/data-x-api/wechat-channels-api), [Weibo](https://github.com/data-x-api/weibo-api), [Bilibili](https://github.com/data-x-api/bilibili-api), [Zhihu](https://github.com/data-x-api/zhihu-api), [Kuaishou](https://github.com/data-x-api/kuaishou-api), [AI answers](https://github.com/data-x-api/ai-answers-api), [E-commerce](https://github.com/data-x-api/ecommerce-data-api), [X (Twitter)](https://github.com/data-x-api/x-twitter-api), [YouTube](https://github.com/data-x-api/youtube-api), [Reddit](https://github.com/data-x-api/reddit-api), [Instagram](https://github.com/data-x-api/instagram-api), [Ad libraries](https://github.com/data-x-api/ad-library-api)
- [Guides and every endpoint's page](https://github.com/data-x-api/dataxapi)

## License

MIT

<sub>Endpoints and prices from the DataXAPI catalog 1de0c4eb5998179e, price book 192; [dataxapi.com/apis](https://dataxapi.com/apis/?ref=gh-tiktok-api) has the current ones.</sub>
