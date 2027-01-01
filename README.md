# FindPYN morning edition

[![Morning edition](../../actions/workflows/morning.yml/badge.svg)](../../actions/workflows/morning.yml)

This independent, noncommercial student project publishes short, attributed news summaries with links to the original sources about computing. It stores no article bodies or copies of publisher photos. Only the ten news files in this repository belong on GitHub.

## Daily operation

FindPYN releases the morning edition at **6 AM in America/Chicago**. On main, GitHub Actions requests a collection at minute 23 of every UTC hour. Overnight runs prepare today's edition and retain yesterday's eligible cards until the release. The website applies the release time locally, including on daylight saving transitions. Further collections can add new articles throughout the day. If healthy runs arrive within 35 minutes of each other, the later one skips duplicate work. Manual runs and publisher changes always refresh the feed.

The previous file stays available if collection or validation fails. Git publishes the feed and its history together. A scheduled event can arrive late or be dropped, so there are several opportunities before breakfast. No scheduler can promise a new article from every publisher. A reader's device clock, connection and browser cache can affect when the page changes.

In each edition, `day` and `releaseAt` describe the release. `builtAt` is when the current set of recent cards was collected. `lastCheckedAt` also records successful rechecks with no visible changes. Original source dates never change to fill a new edition. Open the run summary to see `recent_world`, `recent_usm`, `recent_mississippi`, `new_ids` and `regional_highlights`. The published totals include older regional coverage.

## Reading on FindPYN

The three news sections show a short preview under each headline. Selecting a trending story with a preview opens it on FindPYN and pauses the carousel. **Read full story** opens the publisher in a new tab. If no safe preview is available, readers can still open the original article directly.

Each story can have a `summary` object with `text` and `kind`. A `brief` is a short, AI-assisted summary of up to 36 words. An `excerpt` is a publisher sentence of up to 25 words, displayed in quotation marks. Both are plain text capped at 240 characters. The collector checks for repeated headlines, unsafe text, truncated sentences and boilerplate. It keeps matching summaries when stories move into earlier coverage. See `summaries` and `missing_summaries` in the run report.

Every collection can prepare previews using verified publisher text. During the 10 AM, 4 PM and 9 PM Central hours, scheduled runs also have up to three minutes to generate briefs, prioritizing stories without a suitable excerpt. The morning collection never waits for the model. The legacy `reader` flag refers to complete sets of longer briefs. Each short preview works independently.

For summaries only, the publisher reads a bounded part of a verified public article in memory. It downloads the pinned [Qwen3.5-4B GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF) and [llama.cpp CPU runtime](https://github.com/ggml-org/llama.cpp/releases/tag/b13597) into a temporary directory on the Ubuntu runner. Both downloads must pass SHA-256 checks. The model runs offline. Article bodies, runtime and model weights stay out of Git. Generated summaries can contain errors. Check the original source for corrections.

To correct a preview, edit `summary.text` in feed.json on main and set `summary.kind` to `brief`. Correct the longer brief too if needed. Keep the story ID, headline and dates intact. For withdrawals, use blocked.json as described below.

## Editorial policy

| Section | Total limit | Recent stories | Earlier coverage |
| --- | ---: | --- | --- |
| USM | 15 | Days 1–45 | Days 46–180 |
| Mississippi | 20 | Days 1–10 | Days 11–90 |
| World | 30 | 48 hours from publication | None |

Each edition keeps timely headlines under `stories` and older local work under `highlights`. Old clients can continue to read the first list. A site with the regional update installed shows both lists, separated by an **Earlier coverage** heading. The homepage uses only recent stories. A section can show fewer than the limit when there are fewer eligible reports.

After a temporary omission, a reverified item may return only with the same URL fingerprint, publication date, normalized headline terms and any stored feed identifier. Separate reports of the same event still compete for a single spot. Blocked links and expired records stay out. Updates preserve dates when moving stories into earlier coverage.

**USM and Mississippi** each accept one verified report from an approved publisher. A university release or an original local news report can qualify on its own. Relevance, location, publication date, link and advertising checks still apply. Additional coverage of the same event is grouped into one card.

**World** requires two approved publishers covering the same event within the 48-hour window. Multiple feeds from one publication and related outlets in the same publisher group count once. The collector compares the reports directly using headline terms, versions, release stages and advisory IDs. It keeps one card and records the other publisher's link, headline and identifying metadata in `corroboration`. Both reports must pass verification again at the next collection. If nothing qualifies, World can be empty. Automated matching may miss coverage when headlines differ substantially.

The World selection first spreads coverage across publishers, topics and companies. If fewer than 20 slots are filled, the collector can add other distinct verified reports, up to seven per publication and five per named company. The 48-hour cutoff and duplicate checks apply to both passes.

The USM collector scans nine pages of releases and selected topic indexes. Research presentations and relevant educational programs are considered if the body mentions computing. The Aquila check looks farther into the abstract for specific machine learning methods. Mississippi Today supplies original reporting through its own RSS channels. For full-text items, the collector checks the byline, URL date, GUID, location, computing relevance and article length, then applies the editorial checks to that text in memory. A teaser alone cannot pass this check. A 404 or 410 during a later check removes an item. A crawler-only 403 on an item published through the full RSS channel does not establish that it was withdrawn.

For campus and state news the publication day counts as day one. A date without a time uses the start of that day in Mississippi. World articles require an explicit timezone. The edition date, the collection timestamp, the release gate and the original publication timestamps have distinct meanings. The Aquila feed identifies a USM research deposit. Its date is the public posting date, not the degree award date. Company accounts are labeled on the site. No click tracking or popularity claims are involved.

The [source registry](sources.json) lists every approved entry point, article path and eligible image host. Sources use RSS, Atom or structured public indexes. Each request checks HTTPS, host restrictions, publisher crawler rules and redirects. Sources can decline requests. For page-based sources the collector checks the page heading, date, location and computing context. For sensitive World stories, the card must link to the primary source. It can still miss misleading statements or reject legitimate stories. It does not independently fact-check each claim.  Follow the links to review the original context.

The publisher groups canonical URLs, feed IDs, similar headlines, versioned announcements and selected advisory identifiers. It favors original publishers within a collection and allows distinct developments. History retains fingerprints for 365 days independent of visible expiration. Older Git revisions remain public. The publisher preserves the original publication date of retained stories. Full collection failure leaves the last commit intact. Old links still expire on the site.

## Check, refresh or correct an edition

1. Open **Actions → FindPYN morning edition**. Inspect the most recent run, its event type, step summary and collection logs. A schedule entry is different from a manual run.
2. To run again, choose **Run workflow → main → Run workflow**. Wait for a green result. Verify the newest day, builtAt, checked, stories and highlights in [feed.json](feed.json). Scheduled runs can skip a healthy edition checked in the past 35 minutes.
3. If a story needs removing, add its exact canonical URL to [blocked.json](blocked.json) and commit to main. Keep existing entries. Do not erase history. Verify the next successful feed. If adding a publisher, update the identical website allowlist in the same release.
4. Check **Settings → Actions** and any rules on main if a push fails. The job needs contents write permission for the built-in token. No Firebase secrets are needed. Only feed.json and history.json are staged for automatic commits. Do not force-push.
5. Inspect failed-run alerts in GitHub notifications. Scheduled failures go to the last schedule editor according to their notification preferences. If Actions has been disabled after 60 days without repository activity, open the workflow and select **Enable workflow**, then dispatch a manual run. A disabled workflow cannot monitor itself. Review the last run periodically, especially after an extended outage. No artificial activity is generated.

## Local verification

Only optional summary generation needs curl and 4 GB of temporary space. Offline tests need no model downloads. On Python 3.12 on Linux x86-64 use a virtual environment and run the following from this folder. The pinned hashes correspond to the CI wheels.
 
```sh
python -m pip install --only-binary=:all: --require-hashes -r requirements.txt
python -m unittest -v test_news
python news.py --prepare --out trial
```

An empty trial folder starts with no history. To test a second collection, reuse the same trial folder. Running without the output flag updates the two files in the current directory.

[GitHub scheduling](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Time zone syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onschedule) · [GitHub billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
