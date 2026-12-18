# Bluesky Scraper: Posts, Profiles & Search

This Bluesky scraper collects public posts by profile, keyword search or hashtag, plus profile cards, follower lists and following lists, through Bluesky's public API. It works without a Bluesky account, app password or API key, for social listening, audience research, journalism and datasets that need Bluesky as flat JSON rather than as a feed.

A post row has the text, dates, like, repost, reply and quote counts, hashtags, links, mentions, images with alt text, link card, quoted post, video, labels, reply and repost flags, the input that produced it and a `scrapedAt` timestamp. A profile row has handle, DID, display name, bio, avatar, banner and follower, following and post counts. Download JSON, CSV or Excel, or read the dataset through the Apify API.

**Where it runs:** [https://apify.com/graphphd/bluesky-scraper](https://apify.com/graphphd/bluesky-scraper) on the Apify platform. **Price:** $1 per 1,000 posts, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/bluesky-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "profiles": [
    "bsky.app"
  ],
  "profileMode": "posts",
  "searchQueries": [
    "web scraping"
  ],
  "hashtags": [
    "opensource"
  ],
  "maxItemsPerSource": 50,
  "maxResults": 150
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `profiles` | list | prefilled: `["bsky.app"]` | Handles (bsky.app, nytimes.com) or profile URLs. |
| `profileMode` | choice | `"posts"` | Posts of the profile, its followers, who it follows, or the profile card only. |
| `searchQueries` | list | prefilled: `["web scraping"]` | Full-text search. Supports from:handle, lang:en, since:/until: and quoted phrases. |
| `hashtags` | list |  | Without the # sign, e.g. ai, opensource. |
| `sort` | choice | `"latest"` | Order of results. |
| `since` | string |  | Search only: e.g. 2026-12-01T00:00:00Z. |
| `until` | string |  | Only items published on or before this date (YYYY-MM-DD). |
| `language` | string |  | Search only: two-letter code, e.g. en, uk, de. |
| `includeReplies` | boolean | `false` | Include replies, not only original posts. |
| `includeReposts` | boolean | `false` | Include reposts of other accounts' posts. |
| `maxItemsPerSource` | integer | `200` | Cap per profile, query or hashtag. |
| `maxResults` | integer | `1000` | You pay per post or profile saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per post. Fields in the sample: `authorAvatar`, `authorDid`, `authorDisplayName`, `authorHandle`, `cid`, `createdAt`, `embedType`, `external`, `hashtags`, `images`, `indexedAt`, `isReply`, `isRepost`, `labels`, `langs`, `likeCount`, `links`, `mentions`, `quoteCount`, `quotedPost`, `replyCount`, `replyParentUri`, `repostCount`, `source`, `sourceType`, `text`, `uri`, `url`, `video`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

**Full sample dataset:** [Bluesky posts of 65 news outlets with engagement counts (December 2026)](https://huggingface.co/datasets/wferewrgg/bluesky-news-outlets-posts-2026-12) on Hugging Face: 7,592 posts with link-card titles and like, repost, reply and quote counts, from one `profiles` run of this Actor, with the input in the dataset card.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: Bluesky's public API (no account needed). Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
