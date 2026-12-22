# Newsletter "What's New" — setup & go-live

Sends a periodic email with everything created/updated in the HUB in the last
`NEWSLETTER_PERIOD_DAYS` days (default 15; the scheduled run uses 16). Reuses the existing `AllowedEmail`
table for recipients — no second user list.

Code: `core/newsletter_utils.py` (data + rendering + sending), `core/management/commands/send_newsletter.py`
(CLI entrypoint), `core/templates/core/email/newsletter.html` (the email itself).

## 1. How it is sent — GitHub Actions

The HUB runs on Railway's **Hobby** plan, which blocks outbound SMTP. So the newsletter is
sent by GitHub Actions (`.github/workflows/newsletter.yml`), which runs the same
`send_newsletter` command against the HUB database. Railway needs no email variables.

### 1.1 Setup

1. **Google App Password**: signed in as `raissa.azevedo@artefact.com`, enable
   [2-Step Verification](https://myaccount.google.com/security), then create an
   [App password](https://myaccount.google.com/apppasswords). If the option doesn't appear,
   Artefact's Workspace admin may have to allow it.
2. **Public database URL**: Railway → database service → **Variables** →
   `DATABASE_PUBLIC_URL`. `DATABASE_URL` won't work: its `*.railway.internal` host is only
   reachable inside Railway.
3. **GitHub secrets**: repository → **Settings → Secrets and variables → Actions →
   Secrets → New repository secret**:

   | Secret | Value |
   |---|---|
   | `NEWSLETTER_DATABASE_URL` | `DATABASE_PUBLIC_URL` from step 2 |
   | `EMAIL_HOST_PASSWORD` | App password from step 1 |

   Never commit these values.
4. **Push** the workflow to `main`. It only appears in GitHub, and only runs, from there.
5. **Try it**: **Actions → Newsletter → Run workflow**, first `preview`, then `test`.

| Action | Effect |
|---|---|
| `preview` | Collects and renders, sends nothing |
| `test` | Sends only to `raissa.azevedo@artefact.com`, even after go-live |
| `send` | Same as the scheduled run: **everyone**, once live |

## 2. Phase 1 (current state) — test mode

Until section 3 is done, every run, scheduled or manual, only reaches
`raissa.azevedo@artefact.com`. The sender and test recipient are set in the workflow file.

## 3. Going live to everyone

1. Repository → **Settings → Secrets and variables → Actions → Variables** → create
   `NEWSLETTER_TEST_MODE` with the value `False`.
2. From the next scheduled run on, it goes to every email in `AllowedEmail`.
3. To go back to test mode, delete the variable or set it to `True`.

## 4. Running it manually

```bash
# See what would be collected/sent without sending anything:
python manage.py send_newsletter --dry-run

# Force a different lookback window (e.g. test with 30 days of history):
python manage.py send_newsletter --dry-run --dias 30

# Send for real, to a specific address only (ignores test-mode/AllowedEmail):
python manage.py send_newsletter --to raissa.azevedo@artefact.com

# Send for real, using whatever NEWSLETTER_TEST_MODE currently resolves to:
python manage.py send_newsletter
```

## 5. Scheduling — 1st and 16th of every month

The workflow runs at 12:07 UTC (09:07 in São Paulo). GitHub may start it late.

- The window is 16 days because the 16th → 1st gap is 16 days in 31-day months. An item
  may occasionally appear in two editions.
- **Don't use "Re-run jobs" on a live run that failed halfway**: the first recipients would
  get the email again. Check the sender's Sent folder first.
- In a **public** repository, GitHub disables schedules after 60 days without repository
  activity. Re-enable it in the Actions tab.
- To pause the newsletter: **Actions → Newsletter → "..." → Disable workflow**.

### 5.1 Alternative: Railway Pro

Only if the project moves to Railway Pro. **Disable the GitHub workflow first**, or everyone
gets the email twice.

Use a **separate Railway service** for the newsletter ("AEHUB - NewsLetter"), connected
to the same GitHub repo. **Never set a Cron Schedule on the web service**: Railway cron
services are expected to run a task and exit, and the web server never exits.

In the newsletter service → **Settings**:

| Setting | Value |
|---|---|
| Custom Start Command | `python manage.py wait_for_db && python manage.py send_newsletter` |
| Cron Schedule | `0 12 1,16 * *` |
| Restart Policy | `Never` |
| Public domain | none |

- Railway cron runs in **UTC**: `0 12` is 09:00 in São Paulo.
- Restart Policy must be `Never`: if a send fails halfway, a restart would email the
  first recipients again.
- Set `NEWSLETTER_PERIOD_DAYS=16`. The 16th → 1st gap is 16 days in 31-day months, so
  a 15-day window would miss a day. The cost is that an item may occasionally appear twice.

Variables: paste `docs/railway_newsletter_variables.txt` into the newsletter service →
**Variables** → **Raw Editor**, then fill in `EMAIL_HOST_PASSWORD` in Railway only (never
commit it). `Postgres` in `DATABASE_URL` must match the name of the database service.

This is configured in the dashboard on purpose: Railway deprecated `railway.json` /
`railway.toml`, which stop working on 2027-01-01.

## 6. What counts as "new"

For each content type, an item is included if it was created **or** updated within
the window (`data_criacao` / `data_atualizacao`, the same fields the `changelog`
page already uses). Snippets and Certifications only track creation (no update
timestamp exists in their tables today), so those two are creation-only.

The single "🌟 Destaque do período" highlight is simply the most recently created
item across every section — deterministic, always genuinely the newest thing in the Hub.

## 7. Testing without touching production

`core/newsletter_utils.py` and the management command have no Railway-specific
code — they were verified end-to-end against a disposable local SQLite database
seeded with realistic content (some inside the 15-day window, some outside, one
"updated-but-old" case) and Django's in-memory (`locmem`) email backend, covering:

- Has-news case: correct item counts, correct New/Updated badges, correct highlight, correct links.
- No-news case: the friendly "maybe it's your turn to contribute" alternative is sent (not skipped).
- Test mode: only the configured test recipient(s) receive the email even with multiple `AllowedEmail` rows present.
- Go-live: flipping `NEWSLETTER_TEST_MODE` off sends to every seeded `AllowedEmail` row automatically.
