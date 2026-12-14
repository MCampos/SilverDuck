# Silver Duck Comment Classifier

![WordPress](https://img.shields.io/badge/WordPress-5.8%2B-21759B?logo=wordpress&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-7.4%2B-777BB4?logo=php&logoColor=white)
![Version](https://img.shields.io/badge/version-1.2.18-blue)
![License](https://img.shields.io/badge/license-GPL--2.0--or--later-green)

A WordPress plugin that sends incoming comments to a large language model and decides whether to approve them, hold them for moderation or mark them as spam. Cheap heuristics run first so obvious spam never costs an API call. OpenRouter is the primary provider, Groq is an optional automatic fallback, and every decision is written to a searchable audit log.

## Features

- **Two-stage defence.** Link limits, content and author blacklists and disposable-email checks run before any API call, saving tokens and time.
- **LLM classification.** Any OpenRouter model, a configurable confidence threshold, and a choice of action for spam and for valid comments.
- **Groq fallback.** Takes over automatically when OpenRouter is rate limited or unreachable.
- **Rate-limit backoff.** Reads retry headers on HTTP 429 and pauses the provider site-wide until the window passes.
- **Post context.** Optionally sends a trimmed summary of the post so the model can judge whether a comment is on topic.
- **Transparent logging.** Structured logs with pretty-printed JSON responses, filterable by decision, error, model, date or comment ID.
- **Admin toolkit.** Test any text on demand, re-run the moderation queue, and purge logs from the Tools page.
- **WordPress-native safety.** Capability checks, nonces, write-only key fields, and cron-driven log retention.

## How it works

```
new comment
   │
   ├─ preprocess_comment / pre_comment_approved (priority 9)
   │
   ├─ 1. Heuristics ── too many links? blacklisted text, name or email domain?
   │                    disposable email? ──▶ spam/hold immediately (logged)
   │
   ├─ 2. LLM ───────── OpenRouter model ──(429 / unavailable)──▶ Groq model
   │                    strict JSON verdict: label + confidence + reasons
   │
   └─ 3. Action ────── spam above threshold → Mark as Spam or Hold
                        valid → approve (optional) · errors fail safe to Hold
                        every step → {prefix}silver_duck_logs table
```

## Requirements

- WordPress 5.8 or newer (tested up to 6.6)
- PHP 7.4 or newer
- An [OpenRouter](https://openrouter.ai) API key
- Optional: a [Groq](https://groq.com) API key for the fallback

## Installation

1. Download the ZIP from [Releases](../../releases), or clone this repository into `wp-content/plugins/silver-duck/`.
2. Activate it under **Plugins → Installed Plugins**.
3. A **Silver Duck** menu appears in the admin sidebar.

## Configuration

Everything lives under **Silver Duck → Settings**.

### Core settings

| Setting | What it does |
| --- | --- |
| Enable classifier | Turns the system on or off without deactivating the plugin |
| OpenRouter API key | Write-only; leave blank to keep the saved key |
| Model | Any OpenRouter model slug (default `meta-llama/llama-3.2-3b-instruct:free`) |
| Spam threshold | Confidence (0–1) above which a "spam" verdict is acted on |
| When labeled spam | `Mark as Spam` or `Hold for Moderation` |
| API timeout | Seconds to wait before failing safe |
| Force "Spam" when LLM says spam | Ignores the threshold and always follows a spam verdict |
| Auto-approve when LLM says valid | Approves valid comments automatically |
| Also classify logged-in users | Extends checks to authenticated commenters |

### Content heuristics

Maximum links per comment and a term blacklist that short-circuit common spam before the API is called.

### Author field checks

Disposable-email detection, email domain blacklist and author-name phrase filters.

### Post context

Sends up to N characters of the post (default 2,000) so the model can judge relevance.

### Groq fallback

Enable it, paste a Groq API key and choose a model (for example `llama-3.1-8b-instant`). Logs show `groq:<model>` whenever Groq answered.

### Maintenance

Log retention in days. A daily WP-Cron job deletes older entries.

## Daily use

- **Live comments** are classified automatically as they arrive.
- **Silver Duck → Tools**
  - *Test a Comment*: paste sample text and see the verdict and its log entry.
  - *Recheck Pending Comments*: re-run the classifier over the moderation queue. Non-destructive; it only logs results.
  - *Purge Logs*: apply the retention rule now.
- **Silver Duck → Logs**: filter by decision, error, model, comment ID or date; click **View** to inspect the provider's JSON.

## Troubleshooting

| Symptom | Fix |
| --- | --- |
| "Missing OpenRouter API key" | Fill in the key field under Settings and save |
| Rate limited | The plugin backs off on its own; enable the Groq fallback as a second provider |
| A log row shows `-` for the response | The entry predates 1.2.10; newer entries always store JSON, errors included |
| Log purge never runs | Make sure WP-Cron is enabled, or call `wp-cron.php` from a system cron |

## Development

- Two files: `silver-duck.php` (the plugin) and `uninstall.php` (removes options and the log table). No external PHP dependencies.
- `readme.txt` is the WordPress.org-style readme; keep its `Stable tag` equal to the plugin header's `Version`.
- GitHub Actions (`.github/workflows/release.yml`) checks that both versions match the tag, builds the distributable ZIP, and publishes a GitHub Release when a `v*` tag is pushed (for example `v1.2.18`).

Bug reports and pull requests are welcome. Please redact API keys from any log excerpts you share, and say whether OpenRouter, Groq or both were enabled.

## License

GPL-2.0-or-later. Author: Matt Campos.
