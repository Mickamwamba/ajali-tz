# News sources: what can be collected (step 2a)

Probed 2026-11-21 with `probe_feeds.py`, using a generic user agent (`ajali-tz-research/0.1`).
robots.txt allows every feed and API path listed as usable.

| Outlet | Language | Method | What it gives | Window | Use |
| --- | --- | --- | --- | --- | --- |
| The Citizen | English | RSS, now `https://www.thecitizen.co.tz/tanzania/rss.xml` | Latest 40 articles | ~50 hours | ✅ Collected; **robots.txt overridden by owner decision (2026-12-06)**, see below |
| Mwananchi | Swahili | RSS, now `https://www.mwananchi.co.tz/mw/rss.xml` | Latest 25 articles | ~7 hours | ✅ Collected; **robots.txt overridden by owner decision (2026-12-06)**, see below |
| Daily News | English | WordPress search API `https://dailynews.co.tz/wp-json/wp/v2/posts?search=…` | Every matching article, paged, with dates | Years | ✅ Daily search + backfill |
| HabariLeo | Swahili | WordPress search API `https://habarileo.co.tz/wp-json/wp/v2/posts?search=…` | Every matching article | Years | ✅ Daily search + backfill |
| The Chanzo | English | WordPress search API `https://thechanzo.com/wp-json/wp/v2/posts?search=…` | Every matching article | Years | ✅ Daily search + backfill |
| Global Publishers | Swahili | WordPress search API `https://globalpublishers.co.tz/wp-json/wp/v2/posts?search=ajali` | Every matching article | Years | ✅ Added 2026-12-06 |
| The Guardian (IPP) | English | — | All feed paths return 403 Forbidden | — | ❌ Blocks automated access; not collected. Its stories may still appear via GDELT |
| Millard Ayo | Swahili | WordPress feed `https://millardayo.com/feed/` | Site showed "We will be back soon!" (maintenance) | — | ⏸ Recheck later; probably WordPress, so the search API may work |
| GDELT DOC API | many | `api.gdeltproject.org/api/v2/doc/doc` | Global news index, filter by Tanzanian sources | Back to 2017 | ⏸ Returned 429 (rate limit, 1 request / 5 s) on every try; retry later |
| Google News RSS | many | `news.google.com/rss/search?q=…` | English search finds Tanzanian crashes from many outlets; Swahili search returns mostly Kenyan news | ~30 days | ⏸ Optional extra. Links are Google redirect URLs that need resolving |

## Decisions

- **Five outlets for v1:** The Citizen, Mwananchi, Daily News, HabariLeo, The Chanzo. That is two Swahili and three English.
- **Collect every 3 hours**, not once a day. Mwananchi's and Daily News's feeds only reach back 8–11 hours.
  Collecting is free (no AI call); only articles that pass the keyword pre-filter go to the AI filter.
- **Backfill (12 months):** the WordPress search APIs cover Daily News, HabariLeo and The Chanzo. The Citizen
  and Mwananchi have no archive feed (the Citizen sitemap lists only the latest 40), so their backfill depends
  on GDELT working, or is skipped. The news log is labelled "reported in the media" anyway.
- **Keyword pre-filter** before any AI call (Swahili + English): ajali, barabarani, gari, basi, lori, pikipiki,
  bodaboda, bajaji, wamefariki, kujeruhiwa, accident, crash, collision, bus, lorry, truck, motorcycle, killed, injured.
  It is deliberately loose: the AI filter (2b) decides.

## Search terms for the WordPress APIs

English sites: `accident`, `crash`, `collision`. Swahili sites: `ajali`.
Search matches broadly (e.g. "accident" finds hospital emergency plans), which the AI filter handles.

## Source health

Every collection run records when each source last worked in `data/news/source_health.json`. The GitHub job's
last step fails, and GitHub emails the repository owner, if any source has not worked for 24 hours.

## Nation Media Group change (2026-12-02)

The Citizen and Mwananchi moved their feeds under `/tanzania/` and `/mw/` and set robots.txt to:

```
User-agent: Googlebot / Googlebot-News / Bingbot ...   Allow: /tanzania/  (or /mw/)
User-agent: *                                           Disallow: /
```

**Decision, 2026-12-06:** the project owner chose to keep collecting both outlets despite this robots.txt
(`ignore_robots: True` in `collect.py`). The override applies only to these two outlets; every other site is
still checked against its robots.txt. We read only the RSS feed and the articles that report crashes, under our
own crawler name `ajali-tz-research/0.1`, and store facts and links only. Nation Media Group may block this at
any time; the source health check will then alert. The permission request in
`docs/outreach/nation-media-permission-request.md` is still worth sending.

**The Citizen's article pages are now behind MwanaClick sign-in** (no article text in the page). We do not
work around that: when a page has no readable text, `extract.py` uses the headline and the feed's one-line
summary instead, caps confidence at 0.6, and the record goes to the review queue.

## Replacement outlets checked (2026-12-06)

| Outlet | robots.txt | Collection method | Verdict |
| --- | --- | --- | --- |
| Global Publishers | allows | WordPress search ("ajali": 4,898 articles) | ✅ Added; 2 Tanzanian crashes in the week checked |
| Jamhuri | allows | WordPress search, RSS | Not added: weekly investigative paper, few crash reports |
| ITV Tanzania | allows | RSS (10 items over 5 weeks) | Not added: too sparse |
| Millard Ayo, MwanaHALISI, EATV, Swahili Times, Azam TV | allow | No feed or search API found | Not added |
| Zanzibar Leo, Muungwana | – | Site unreachable (certificate error) | Recheck later |
