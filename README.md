# FindPYN morning edition

[![Morning edition](../../actions/workflows/morning.yml/badge.svg)](../../actions/workflows/morning.yml)

This independent, noncommercial student project publishes short, attributed news summaries with links to the original sources about computing. It stores no article bodies or copies of publisher photos. Only the ten news files in this repository belong on GitHub.

## Daily operation

GitHub Actions uses the standard public Ubuntu runner on the default branch, main. The first preparation is scheduled for 5:09 AM in America/Chicago. Recovery checks run at 5:37, 6:07, 6:39 and 8:17 AM. A complete edition skips recollection. The first successful check after release removes the prior edition from the delivery file. Pushes that change the publisher and manual dispatches rebuild the edition. A pre-6 AM run keeps the previous eligible edition available.

The JSON file may contain tomorrow's prepared headlines before the cutoff. These are public source links. FindPYN displays the latest eligible edition at 6 AM Mississippi time. This is a display rule, not a confidentiality control. Visitors' device clocks, sleeping browser tabs, network failures, upstream caches and late or dropped scheduled runs can delay changes. No visitor, open browser or Firebase deployment is required to collect the next edition.

## Reading on FindPYN

Story cards on the homepage and in each news section open a reader on the current page. Readers can close it to return to the same place. Each item contains the publisher, date, headline, available image link, short paragraphs and key takeaways. **Read original article** is an optional external link. The publisher remains the source of record.

New editions require a validated brief for each story. The launch edition includes individually reviewed summaries. Subsequent summaries are generated automatically. They can contain errors, miss context or lag corrections. They aim for 150–250 words including takeaways and can run shorter for limited reporting or if details fail checks. Staged stories and their summaries are public in the feed before the website's display time.

When a code push finds every brief already cached, the workflow tests generation on a verified story without replacing the reviewed text. The publisher reads a bounded portion of a verified public article in memory. After duplicate and expiration checks it reuses an existing brief for the same story, date and headline. For new stories it downloads the pinned [Qwen3.5-4B GGUF](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF) and [llama.cpp CPU runtime](https://github.com/ggml-org/llama.cpp/releases/tag/b13597) into a temporary directory on the standard Ubuntu runner. Both downloads must pass SHA-256 checks. The model runs offline on the runner. Article text, the runtime and model weights stay out of Git. No hosted inference API or paid plan is used.

The updater rejects unsafe text, checks numeric details against the source and filters repeated or copied passages. These are automated checks and cannot guarantee accuracy. When a brief fails checks, has insufficient source text or cannot be generated within the job budget, the story is deferred for a later attempt. If no verified stories with briefs remain, the last published file stays intact. Missing briefs are counted in the run log. An incomplete run triggers the existing recovery schedule. If downloads fail repeatedly, check the pinned upstream artifacts and their checksums.

To correct a summary, update its brief in feed.json on main, including its paragraphs and takeaways. Keep its identity, headline and dates intact. For withdrawal use blocked.json as described below.

## Editorial policy

| Section | Maximum | Expiration |
| --- | ---: | --- |
| USM | 15 | 45 Central calendar days |
| Mississippi | 20 | 10 Central calendar days |
| World | 30 | 48 hours from the publication instant |

For campus and state news the publication day counts as day one. A date without a time uses the start of that day in Mississippi. World articles require an explicit timezone. The edition date, the collection timestamp, the release gate and the original publication timestamps have distinct meanings. The Aquila feed identifies a USM research deposit. Its date is the public posting date, not the degree award date. Company accounts are labeled on the site. No click tracking or popularity claims are involved.

The [source registry](sources.json) lists every approved entry point, article path and eligible image host. Sources use RSS, Atom or structured public indexes. Each request checks HTTPS, host restrictions, publisher crawler rules and redirects. Sources can decline requests. The collector checks the page heading, date, location and computing context. It drops flagged uncertain secondary reports rather than treating repeated headlines as independent evidence. It can still miss misleading statements or reject legitimate stories. It does not independently fact-check each claim. Linked publisher images can disappear, leaving the same cards with just text. Follow the links to review the original context.

The publisher groups canonical URLs, feed IDs, similar headlines, versioned announcements and selected advisory identifiers. It favors original publishers within a collection and allows distinct developments. History retains fingerprints for 365 days independent of visible expiration. Older Git revisions remain public. The publisher preserves the original publication date of retained stories. Full collection failure leaves the last commit intact. Old links still expire on the site.

## Check, refresh or correct an edition

1. Open **Actions → FindPYN morning edition**. Inspect the most recent run, its event type, step summary and collection logs. A schedule entry is different from a manual run.
2. To run again, choose **Run workflow → main → Run workflow**. Wait for a green result. Verify the newest day, builtAt, checked and stories in [feed.json](feed.json). A successful recovery check can skip an already healthy edition.
3. If a story needs removing, add its exact canonical URL to [blocked.json](blocked.json) and commit to main. Keep existing entries. Do not erase history. Verify the next successful feed. If adding a publisher, update the identical website allowlist in the same release.
4. Check **Settings → Actions** and any rules on main if a push fails. The job needs contents write permission for the built-in token. No Firebase secrets are needed. Only feed.json and history.json are staged for automatic commits. Do not force-push.
5. Inspect failed-run alerts in GitHub notifications. Scheduled failures go to the last schedule editor according to their notification preferences. If Actions has been disabled after 60 days without repository activity, open the workflow and select **Enable workflow**, then dispatch a manual run. A disabled workflow cannot monitor itself. Review the last run periodically, especially after an extended outage. No artificial activity is generated.

## Local verification

For a full collection allow at least 4 GB of temporary disk space for model assets and a working curl installation. Offline tests need no model downloads. On Python 3.12 on Linux x86-64 use a virtual environment and run the following from this folder. The pinned hashes correspond to the CI wheels.
 
```sh
python -m pip install --only-binary=:all: --require-hashes -r requirements.txt
python -m unittest -v test_news
python news.py --prepare --out trial
```

An empty trial folder starts with no history. To test a second collection, reuse the same trial folder. Running without the output flag updates the two files in the current directory.

[GitHub scheduling](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#schedule) · [Time zone syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax#onschedule) · [GitHub billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
