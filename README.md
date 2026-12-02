# Local media collector source for Reddit API review

This is a source-only snapshot of the local collector, version 0.3.0. The app accepts files from a user-selected folder or a JSON manifest of local paths. It can also generate synthetic examples from code. It validates, filters, deduplicates, and catalogs those inputs on the user's machine. Its dashboard listens on `127.0.0.1` and uses no cloud storage or telemetry. The preview and queue work with local inputs. The local scheduler and historical processing are disabled by default.

Reddit community names and URLs entered in the app are parsed and registered locally. They do not trigger a request or confer access. The four community names in the synthetic fixtures are unrelated to this API request.

## Present API behavior

The collector has no Reddit OAuth client, authenticated listing transport, or remote media downloader. It does not acquire, store, or use Reddit credentials. `python -m reddit_collection live-test` reports `blocked`, an empty allowlist, and zero Reddit requests, then exits with code 2. The command's output describes an older, generic placeholder with media ceilings. The narrower test proposed below requests zero media downloads. The source snapshot omits retired, test-only browser-probe helpers from the working tree.

## Proposed one-time read-only test on r/vintagepics

After Reddit approves the external application and the exact scope, the operator would manually make **one** authenticated content request for a recent-post listing of **r/vintagepics**, using Reddit's approved OAuth flow and read-only scope. The proposed resource is `GET /r/vintagepics/new?limit=2` on Reddit's approved OAuth API host. The test would proceed only if the grant covers that resource and community. It would inspect a single response and cap inspection at two listing entries, with no pagination, retries, or follow-up requests.

The test would check the response status, listing structure, and that the returned entries belong to the approved community. It would discard the response after the check and retain only a local receipt with the timestamp, approved scope reference, HTTP status, count, and pass or stop reason. The receipt would contain no post IDs, titles, usernames, permalinks, media URLs, raw response, or credentials. The test would download zero media and perform no Reddit writes. It would stop on redirects outside the approved scope, unexpected data, or authorization or rate-limit errors. A successful test would leave scheduling, backfill, and media collection disabled. This request is for that isolated connectivity check.

## Offline review

With Python 3.11 or newer and the dependencies in `pyproject.toml` already installed, run the following from the extracted folder. The tests create their own temporary files and catalogs. Media fixtures are generated at runtime. The video check requires FFmpeg and ffprobe with H.264 and AAC support.

```sh
python -m unittest discover -s tests -v
python scripts/acceptance.py
python -m reddit_collection live-test
```

For the local UI, use a fresh scratch directory and open the loopback address printed by `serve`.

```sh
review_tmp="$(mktemp -d)"
python -m reddit_collection --home "$review_tmp/demo" setup-demo
python -m reddit_collection --home "$review_tmp/demo" serve
```
