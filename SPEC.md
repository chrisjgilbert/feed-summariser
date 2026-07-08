# Feed Summariser — Spec

A daily email digest of the top posts, in the areas you care about, from
Bluesky, Mastodon, and (optionally) X — so you stop scrolling and stop
missing the good stuff.

Status: **draft for review**. Open decisions are flagged with 🔶.

## Goal

> "I hate scrolling on X, BlueSky and Mastodon, but there's lots of good
> content I don't want to miss. Send me an email of top posts in areas I
> care about."

One email, on a cadence you choose, containing a small number of genuinely
relevant posts — grouped by topic, each with a one-line "why it matters" and
a link back to the original.

## Platform access (the constraint that shapes everything)

| Platform | API reality (2026) | Effort | Cost |
|---|---|---|---|
| **Bluesky** | Open AT Protocol. App-password auth; `searchPosts`, `getTimeline`, `getAuthorFeed`; engagement counts included; per-profile RSS. | Low | Free |
| **Mastodon** | Open per-instance REST API + self-issued OAuth token. Public tag timelines + tag/user RSS. | Low | Free |
| **X / Twitter** | Locked down. Basic tier ~$200/mo (~15k reads/mo); free tier is effectively write-only. Scraping breaks the ToS and is fragile. | High | ~$200/mo |

**Decision 🔶** Anchor v1 on **Bluesky + Mastodon** (free, easy). Put X behind
an adapter interface, **off by default**, to enable later if the cost is
justified. This keeps X's awkwardness from blocking the useful core.

## Architecture

A small **Python** job on a **daily schedule**. It can run on **GitHub Actions
cron with no servers**: secrets in repo secrets, and "already-seen" state
committed back as a small file (or SQLite). Effectively free to operate.

```
fetch            per-platform adapters → candidate posts (last N hours)
  ↓
pre-filter       dedupe vs. seen · engagement floor · drop replies · language
  ↓
score            Claude rates each post 0–10 vs. your interest profile,
                 clusters by topic, keeps top K
  ↓
summarise        Claude writes the digest: grouped by topic, one line of
                 "why it matters" + link per post
  ↓
render + send    HTML email via Resend (or SMTP)
```

### Why LLM scoring, not pure engagement
Raw likes/reposts just resurface whatever's already viral and favours big
accounts. Scoring each post against *your stated interests* with Claude is
what makes "areas I care about" mean **your** areas. Engagement is used only
as a cheap pre-filter to shrink the candidate set before spending tokens.

### Ranking sources — **Decision 🔶**
Two independent inputs, spec'd for both; pick one to simplify:
- **Timeline** — best of the people you follow. Needs your account auth.
- **Topics/keywords** — search the whole network for subjects (e.g. "Rails
  performance", "LLM evals") regardless of who posted. No follow graph needed.

## Components

### Adapters (`adapters/`)
A common interface so platforms are pluggable:
```python
class Post(TypedDict):
    id: str          # platform-unique, used for dedup
    platform: str    # "bluesky" | "mastodon" | "x"
    author: str
    text: str
    url: str
    created_at: datetime
    likes: int
    reposts: int
    replies: int

class Adapter(Protocol):
    def fetch(self, since: datetime) -> list[Post]: ...
```
- `bluesky.py` — `atproto` lib; app-password session; `searchPosts` per topic
  and/or `getTimeline`.
- `mastodon.py` — `Mastodon.py` lib; self-issued token; home timeline and/or
  public tag timelines.
- `x.py` — v2 API via adapter; **disabled unless `X_ENABLED=true`**.

### Ranker (`rank.py`)
Batch candidate posts to Claude (Haiku for cost). Returns per-post relevance
score + topic label. Keep top K per topic, respecting a global max.

### Summariser + email (`digest.py`, `email.py`)
Claude drafts the digest grouped by topic. Rendered to a simple, readable HTML
template and sent via **Resend** (free tier ≈ 3k emails/mo — ample for a daily).

### State (`state`)
Set of already-sent post IDs so nothing repeats. SQLite file, or a committed
`seen.json` when running on GitHub Actions.

### Config (`config.yaml`)
```yaml
cadence: daily          # daily | weekdays | weekly
max_items: 12
interests:
  - Ruby on Rails performance and internals
  - LLM evaluation and agents
  - Indie hardware / mechanical keyboards
bluesky:
  mode: [timeline, topics]     # or just one
  handle: you.bsky.social
mastodon:
  instance: https://ruby.social
  mode: [home, tags]
  tags: [rails, llm]
x:
  enabled: false
filters:
  min_engagement: 5
  drop_replies: true
  languages: [en]
```

## Cost

- Bluesky + Mastodon: **free**.
- Claude scoring + summary (a few hundred posts/day, Haiku): **~cents/day**.
- Email (Resend free tier): **free**.
- Compute (GitHub Actions cron): **free**.
- X, only if enabled: **~$200/mo**.

→ Essentially free to run unless you turn on X.

## Rollout

- **Phase 0** — Bluesky adapter + engagement ranking + Resend email. No LLM.
  Proves the pipe end-to-end fast.
- **Phase 1** — add Mastodon adapter + Claude relevance scoring & summaries +
  seen-post dedup.
- **Phase 2** — X adapter (optional, paid) · nicer HTML · per-topic sections ·
  feedback loop (thumbs down → mute author/topic to tune future digests).

## No-code alternative (if you'd rather not run code)

Make/Zapier + RSS: Bluesky per-profile RSS and Mastodon tag/user RSS →
filter → optional single LLM step → scheduled email digest. Fastest to stand
up, but ranking is weak and **there's no clean X path**. Recommended only if
avoiding any code is the priority.

## Open decisions

1. 🔶 **X in v1?** — omit (recommended) vs. must-have despite ~$200/mo.
2. 🔶 **Ranking source** — timeline, topics, or both.
3. 🔶 **Build approach** — Python-on-Actions (recommended) vs. no-code vs. hybrid.
4. 🔶 **Cadence & volume** — daily / weekdays / weekly; how many items feels right.
