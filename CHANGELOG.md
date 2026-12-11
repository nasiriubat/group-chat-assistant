# Changelog

## v1.3.4 — 11 December 2026

**Dependencies with published advisories, brought up to date.** Nothing changes
in the panel or in how the assistant answers. The audits that run in CI had
started to fail on advisories published since September: `undici` and `qs` in
the gateway, `filelock` and `soupsieve` in the app. Both lock files are
regenerated and both audits report nothing known.

- Gateway: `undici` 7.30.5, `pino` 10.4.0, `discord.js` 14.28.1, `grammy`
  1.48.0. `undici` stays on 7 on purpose: that is the major Slack's socket was
  measured against in v1.3.2.
- App: `fastapi` 0.165.0, `uvicorn` 0.54.0, `psycopg` 3.3.9, `fastembed` 0.9.1,
  `python-multipart` 0.0.34, `pdfplumber` 0.11.11, and for the tests `pytest`
  9.1.1, `ruff` 0.17.6, `pytest-httpx` 0.36.2.
- `fastembed` 0.9 lists the int8 `bge-reranker-v2-m3` export itself, so the
  app no longer registers it as a custom model. The file is the same one, from
  the same pinned commit, and nothing is downloaded again.
- `magika` stays at 0.6.3: `markitdown` 0.1.7 does not accept 1.x.
- Both base images move to their current digests.

## v1.3.3 — 16 September 2026

**Finding one conversation among dozens.** The Groups page and the wizard's
Groups step listed everything the channels can see in one flat run of rows —
67 of them on a linked phone, with Slack's channels mixed in. Both now have a
**Channel** dropdown and a **Search** box above the list, and a count beside
the heading saying how many of them you are looking at. The dropdown is the
same searchable control the Model field and the time zone picker use, so
there is still no JavaScript dependency; without scripting the whole list is
there as before.

## v1.3.2 — 16 September 2026

**Slack stayed connected for nine seconds at a time.** `@slack/socket-mode`
declares undici 7 as a peer dependency. The gateway installs with
`--legacy-peer-deps`, which Baileys needs and which skips peers, so undici 7
was never installed and Slack's socket used the undici 6 that Discord brings
in. Its keepalive calls undici's `ping()`, which 6.x does not have, so every
heartbeat threw and the client dropped the connection and reconnected, about
every nine seconds, with messages lost in between. `undici` 7.29.1 is a
direct dependency now; Discord keeps its own 6.28.1 nested under it. Measured
after the fix: one connect and no ping failures in 75 seconds, where there had
been nine connects.

## v1.3.1 — 16 September 2026

**Private questions are off by default, and off is silent.** A paired WhatsApp
number is often somebody's own phone, where a private message is meant for
them; the assistant used to reply to every one of them, answering members and
telling everyone else "I can only answer privately about groups you are in".
Now **Allow private questions** starts off on a new group, and with no group
allowing it the assistant says nothing at all to a private message — not a
decline, and not the rate-limit notice either. Turn it on for a group and its
members can ask privately again; nobody else ever gets a reply. The WhatsApp
Cloud API channel does nothing but private questions, so it needs this on in
at least one group.

## v1.3.0 — 15 September 2026

**Every action says what happened.** Results show as toasts, after a page load
and after an htmx call alike; errors stay until dismissed. Failures that used
to show nothing now say so: an htmx call the server refused, a panel that
cannot be reached, a session that ended mid-page (which sends the tab to sign
in and back). Group create, channel remove, relink and sign-out report what
they did, and the setup wizard no longer carries its results in the URL.

**Pause a group without deleting it.** Pause and Resume on every row of the
groups list, with a confirmation that says what pausing does. History,
decisions and retention stay; new messages are not kept. The audit log records
`group.pause` and `group.resume` whether the panel or the API made the change,
and a paused group can still be asked from the Questions page.

**Channels and Providers, redesigned.** Cards with the state at a glance and
one main action; connecting and editing happen in a dialog. A refused form
reopens its dialog with the reason and everything that was typed, secrets
excepted. A provider can be tested with settings that are not saved yet. The
model list fills a searchable Model field, a group's time zone is a searchable
list of every IANA zone, and group pickers across the panel are searchable.
No new dependency: a native `<dialog>` and a small filter in `app.js`.

**Fixed from review.** An API key pasted with a trailing space or newline
could be quoted back in an error, a toast and the logs; keys are stripped when
saved and the HTTP library's message is replaced before it goes anywhere.
Sign-in keeps every filter of the page it returns to, a `/\` path is no longer
taken for a local one, and the flash expires on the server, not only in the
browser.

## v1.2.1 — 15 September 2026

**Ready for a server.** `docs/DEPLOY.md` takes a CSC cPouta instance or a
Google Cloud VM from nothing to running, moves an existing install with its
data and pairing, reaches the panel over an SSH tunnel so no port but SSH is
open, and adds a public HTTPS address with Caddy only if wanted. The database
now restarts with the host like the other two services; before, a reboot
brought back an app that could not find it.

## v1.2.0 — 15 September 2026

**Slack.** A fifth channel, over Socket Mode, so nothing has to be reachable
from the internet. Create the app from the manifest in `docs/SETUP.md`, paste
the two tokens on the Channels page (swapped tokens are refused), `/invite`
the bot. Answers go into the question's thread with a link to the source
message; the bot's Messages tab takes private questions, answered only from
channels the asker is currently a member of. New dependency: `@slack/bolt`
5.1.0, the official SDK, for the Socket Mode connection and Web API calls.
Not yet run against a real workspace: see `docs/UNTESTED.md`.

**The panel no longer goes down when another Postgres is running.** The
database published `127.0.0.1:5432` for local tests. When another project held
that port, Docker brought the db up with no network after a restart, the app
could not resolve `db`, and it restarted forever. The db publishes no port
now; `docker-compose.dev.yml` publishes it on 5433 for tests.

## v1.1.0 — 5 September 2026

The tech-lead audit release. `docs/AUDIT.md` has every finding and what was
done about it; the short version:

**Nothing takes the service down.** A corrupt PDF used to crash-loop the app
every fifteen seconds. Background loops now log, back off and show on
`/health`; a document that trips the parser is quarantined with the reason;
chunking is bounded per tick; decision extraction skips a chunk the provider
refuses instead of stalling the group; the Cloud API webhook caps its body at
1 MB before checking the signature; the gateway's retry queue is bounded with
a dead-letter file, WhatsApp reconnects with backoff, shared files are refused
by their declared size before download, and SIGTERM stops everything cleanly.

**Security and privacy do what the docs say.** The login lockout could be
dodged by rotating `X-Forwarded-For`; only `TRUSTED_PROXY` may set forwarded
headers now and a global throttle backs the per-client one. Sessions are
tied to the password, so rotating it logs everyone out. A fresh install has a
€10 monthly cap and ten questions per member per ten minutes. Deleting a group
deletes everything it produced; retention and member erasure cover the
question log and decisions too; membership survives a restart; every spelling
of the prompt tags is neutralised; the gateway logs a keyed hash instead of
phone numbers; `/metrics` and the detailed `/health` need the gateway token.

**Scale.** Six indexes every answer was missing, one connection per question
instead of nine, iterative HNSW scans so retrieval keeps working past a dozen
groups, one rerank per private question instead of five, two reranks at a
time on half the cores each. The reranker is the onnx-community int8 export:
2.7× faster on real chunks, the same eval score, and the models volume drops
from 4.3 GB to 1 GB. Both models are pinned to a commit. Dependencies install
from a hashed lock; pillow, starlette and python-multipart move past
published advisories; both images run without root; CI audits both
dependency sets and keeps a bill of materials. The test suite refuses any
database not named `*_test`.

**The panel.** Form errors are a page with the way back, and the group page
comes back filled in; results show once via a signed cookie; Questions can be
searched, filtered by group and paged both ways; confirmations match what
they guard, with typed confirmation on the two most destructive; every htmx
button shows it is working; no inline script and a Content Security Policy;
prices left at zero are called out; Health says what its numbers are and
refreshes. **Ask it from here** on the Questions page and the wizard's last
step: the answer, the citation and the retrieved chunks, no phone needed. The
wizard finishes. Login lands where you were going. An Audit log page, a
banner when an enabled channel is not connected, members and decisions on
record per group, an "Answers with" column. A phone-width menu that keeps the
sections, dark mode, a visible focus ring.

**Upgrading from v1.0** needs one command for the models volume; see
`docs/OPERATIONS.md`.

## v1.0.0 — 5 September 2026

First release. A self-hosted assistant that answers questions about a group's
own chat history, quoting the message it drew from or saying it does not know.

**Channels.** WhatsApp through an unofficial client, Telegram and Discord
through their official bot APIs, and the WhatsApp Cloud API for private
questions on a business number. One gateway process runs whichever the admin
enabled and restarts them when their configuration changes.

**Providers.** Anthropic, Google Gemini, and anything speaking the OpenAI
chat-completions format, which covers OpenAI, OpenRouter, a LiteLLM proxy,
Groq, Mistral, Together and Ollama. Keys are encrypted at rest, one global
default with a per-group override, and a Test button that makes one real call.

**Memory.** Messages are grouped into episodes, embedded with
`multilingual-e5-small` and reranked with `bge-reranker-v2-m3`, both locally on
CPU. Decisions are extracted per episode and superseded when the group changes
its mind, so an answer can say what changed and when. Replying "wrong, it's X"
to an answer stores a correction that outranks it.

**Admin panel** at `/admin` with a five-step setup wizard: health, questions
with feedback and a JSONL export, per-group settings, providers, channels,
cost with hard budget caps, and data import, re-embedding, member erasure and
export.

**Numbers.** `docs/EVAL.md` publishes answer accuracy, citation accuracy,
abstention, false refusal, latency and cost per question for two models on a
bilingual eval set, plus a load test. Two defaults changed because of what it
measured.

**Operations.** Migrations apply at startup, `/health` and `/metrics` for
monitoring, JSON logs, an on-disk retry queue so a restart loses no message,
and a rehearsed backup and restore in `docs/OPERATIONS.md`.

Known limits are in `SECURITY.md` (what is not defended) and
`docs/UNTESTED.md` (what no automated test could reach).
