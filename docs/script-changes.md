# Changes analytics.lic needs

Status: **done** in elanthia-online/scripts@0b41f063, the commit after `63fcad62`, on PR
elanthia-online/scripts#2556. The parity fixtures were generated from `63fcad62`, the
last commit with the Ruby figures (`test/fixtures/source.json` has its hash), so they are
the frozen baseline from here on.

Where the change differs from the plan below:
- The module kept the name `Dashboard`.
- `/index.html` redirects as well as `/`.
- A second `Origin` header gets a 400, like a second `Host`.
- The `VACUUM INTO` fallback is real code, used when the sqlite3 gem has no
  `Database#serialize`, and a spec covers it.
- All API reads share one `Monitor`, so the API connection's pool only ever makes one
  connection (`data_version` is only comparable on one connection).
- `VERSION` is a constant, and a spec keeps it equal to the header's `version:` line.
- The header and the settings file's comment now point to the guide (`site/guide/`), and
  the TODO list moved to [roadmap.md](roadmap.md).

The plan as written follows.

Written against `scripts/analytics.lic` at
`63fcad62` on the `feat/analytics-script` branch (elanthia-online/scripts#2556, still a
draft). Line numbers below are at that commit.

**Goal:** the script stops rendering the dashboard and stops computing its figures. It
keeps the small local HTTP server and uses it only to hand the browser the database
([api.md](api.md)). Everything the page shows is computed in this repo
(`site/js/aggregate/`), checked against the Ruby it replaces by
`test/parity.test.js`.

Net effect on the script: about 1,450 lines out (the `Dashboard` module's figures and the
800-line `PAGE` heredoc), about 150 in.

## 1. Replace the `Dashboard` module (lines 3449–4897)

### Remove

| What | Lines | Why it can go |
|---|---|---|
| `RANGES`, `CACHE_SECS`, `IDLE_WARN`, `STALE_OPEN`, `NO_KILL_WARN`, `DAY_HUNT`, `HOUR_HUNT`, `BASE_DAYS`, `MIN_SAMPLES`, `CRASH_REASONS`, `WHO` | 3457–3467, 3478 | Only the dashboard's figures used them; they now live in `site/js/aggregate/overview.js` |
| `memo`, `overview`, `character`, `@cache`, `@lock` | 3476–3530 | Caching of figures that are no longer computed here |
| `local`, `day`, `tod`, `build_overview`, `overview_data`, `build_status`, `pace_for`, `reason_rows_for`, `bounty_for`, `lights` | 3536–3816 | Ported to `site/js/aggregate/overview.js` |
| `range_figures`, `hunting_grounds`, `recent_bounties`, `login_figures`, `offers_for`, `trends_for` | 3818–4014 | Ported to `site/js/aggregate/character.js` |
| `PAGE` | 4098–4896 | Moved to `site/` (`index.html`, `css/dashboard.css`, `js/app.js`) |

Before deleting, check that nothing outside the module uses these. At `63fcad62`, the
only uses outside `Dashboard` are `Dashboard.start/stop/running?/port` in the CLI (lines
4940, 4948, 5042–5052). `IDLE_WARN` has a twin in the cycle manager that stays.
`Report.labels`, `Report.short_profile`, `Report.login_for`, `Report.figures` and
`Util.bounty_target` / `offer_label` stay too, because the text reports use them.

### Keep, with changes

`start`, `stop`, `running?`, `port`, `serve`, `read_head`, `allowed_host?`,
`decode_params`, `reply` (lines 3482–4096) stay, with the request limits and the
Host-header check unchanged. They change as follows.

**Rename** the module to `DashboardApi` (or keep `Dashboard`, it doesn't matter) and add:

```ruby
API_VERSION = 1
SITE_URL    = 'https://analytics.elanthia.online/' # overridable, see section 3
# Pages that may read the API: this project's site, and any page served from
# this computer (development, or a copy of the site). Origins are scheme+host+port.
ALLOWED_ORIGINS = [%r{\Ahttps://analytics\.elanthia\.online\z}, %r{\Ahttp://(localhost|127\.0\.0\.1|\[::1\]):\d+\z}].freeze
```

**`read_head`** must also return the `Origin` header. It's parsed exactly like `Host`,
including refusing a second one.

**`serve`** becomes:

```ruby
def serve(client)
  request, host, origin = Timeout.timeout(5) { read_head(client) }
  return reply(client, 400, 'text/plain', 'Bad request') unless request

  verb, target = request.split
  return reply(client, 403, 'text/plain', 'Forbidden') unless allowed_host?(host)
  return reply(client, 403, 'text/plain', 'Forbidden', origin) if origin && !allowed_origin?(origin)
  return preflight(client, origin) if verb == 'OPTIONS'
  return reply(client, 405, 'text/plain', 'Method not allowed', origin) unless verb == 'GET'

  case target.to_s.split('?', 2).first
  when '/'         then redirect(client, "#{site_url}?live=#{@port}")
  when '/api/meta' then reply(client, 200, 'application/json', JSON.generate(meta), origin)
  when '/api/db'
    token, image = snapshot
    reply(client, 200, 'application/vnd.sqlite3', image, origin, 'X-Analytics-Token' => token)
  else reply(client, 404, 'text/plain', 'Not found', origin)
  end
rescue Timeout::Error ... # unchanged
```

`OPTIONS` is now answered, with no data, for older Chromium's Private Network Access
preflight. Every other verb but GET still gets `405`.

**`reply`** gains `origin` and extra headers. Changes:

- `Access-Control-Allow-Origin: <origin>`, `Vary: Origin` and
  `Access-Control-Expose-Headers: X-Analytics-Token`, only when `allowed_origin?(origin)`.
- Binary bodies: `body.dup.force_encoding(Encoding::UTF_8)` must not run on the database
  image. Use `body.b` and `bytesize` for `/api/db`.
- `Content-Security-Policy: default-src 'none'; frame-ancestors 'none'`. No page is
  served any more, so the old `script-src` / `style-src` / `img-src` allowances go.
- Add `Cross-Origin-Resource-Policy: cross-origin`.
- Status texts: add `204 No Content` and `302 Found`.

**New helpers:**

```ruby
def allowed_origin?(origin)
  (ALLOWED_ORIGINS + Settings.current.dig(:dashboard, :allowed_origins).to_a.map { |o| /\A#{Regexp.escape(o)}\z/ })
    .any? { |re| re.match?(origin) }
end

def preflight(client, origin)
  # Access-Control-Allow-Methods: GET, Access-Control-Allow-Private-Network: true,
  # Access-Control-Max-Age: 600 (plus the CORS headers above for an allowed origin)
end

def meta
  token, image = snapshot
  { 'app' => 'analytics', 'api' => API_VERSION, 'script_version' => VERSION,
    'schema_version' => Database::SCHEMA_VERSION, 'token' => token,
    'now' => Time.now.to_i, 'db_bytes' => image.bytesize }
end

# [token, image]: the database as one committed snapshot, rebuilt only when
# another connection has committed since the last one
def snapshot
  @lock.synchronize do
    conn = (@api_conn ||= Database.open_reader(Database.file)) # its own connection, see below
    version = conn.fetch('PRAGMA data_version').first.values.first
    if @snapshot.nil? || @snapshot[0] != version
      image = conn.synchronize { |raw| raw.serialize('main') }
      @snapshot = [version, "#{@boot_id}.#{version}", image]
    end
    @snapshot.drop(1)
  end
end
```

There is no `VERSION` constant at `63fcad62`; the version is only in the header's
`version: 1.0.0` line (line 15). Add `VERSION = '1.0.0'` to `GS4Analytics` and keep it in
step with the header, or read the header line at load time. `securerandom` is already
required (line 90).

Notes on `snapshot`:

- **It needs its own connection.** `Database.reader` (line 594) returns the collector's
  writer connection `@db` while the collector runs. `PRAGMA data_version` doesn't change
  for a connection's own commits, so with the writer connection the token would never
  move. `Database.open_reader(path)` (line 951) already opens a separate connection
  through `Lich.open_sequel_sqlite`, but it's under `private` (line 944). Move it above
  `private`, or add a public `Database.api_reader` that calls it. Keep the connection in
  the module, and disconnect it in `stop`.
- `@boot_id = SecureRandom.hex(4)` in `start`, so a restarted server never repeats an old
  token with different data.
- `@lock` stays a `Monitor` (several tabs, several request threads).
- **Verified** with sqlite3 gem 2.10.2 (what lich-5's `Gemfile.lock` pins):
  - `serialize('main')` on a read-only connection returns every committed row, including
    ones only in the `-wal` file.
  - It excludes a transaction still open.
  - `data_version` changes only when another connection commits.
  - sql.js opens the image.
- If `serialize` turns out to be missing on some Lich install (an older sqlite3 gem),
  fall back to `VACUUM INTO` a temp file (as `Database.backup` already does, line 922),
  read it, and delete it.

## 2. CLI (lines 4904–5093)

- `start_dashboard` (line 5041) prints the URL to open, not `http://localhost:PORT`:
  `Dashboard at https://analytics.elanthia.online/?live=8080 (reads this
  computer's analytics.lic on port 8080)`. The `302` on `/` means the old
  `http://localhost:8080` keeps working.
- `status` (line 5050) prints the same URL.
- **`lan`:** the hosted https page can't reach a LAN address (mixed content), and
  `/api/db` would give the whole database to the network. Make `lan` / `--lan` / `dashboard:
  lan: true` refuse with one line: `[analytics] The dashboard now runs in your browser and
  reads this computer only; lan is no longer supported. See <site>/#lan.` Then start in
  localhost mode. Alternatives are in [open-questions.md](open-questions.md).
- `USAGE` (line 4911): drop `[lan]` and `--lan`.

## 3. Settings

`DEFAULTS[:dashboard]` (line 323) becomes:

```ruby
dashboard: { port: 8080, site_url: 'https://analytics.elanthia.online/', allowed_origins: [] }
```

- `site_url`: where `/` redirects and what the CLI prints. A player using a fork of this
  site (or a copy served from their own computer) changes it here.
- `allowed_origins`: extra page origins allowed to read the API, e.g.
  `https://someone.github.io` for a fork. Exact origins only, no wildcards.
- `lan`: removed. An existing `lan: true` in a player's YAML is ignored with the message
  above.

Update the settings help text in the `Settings::HEADER` comment (lines 426–434) to match.

## 4. The header block and help (lines 1–95)

- Line 8: "a live web dashboard" → "a live web dashboard (hosted at
  https://analytics.elanthia.online/, reading this computer's data)".
- Lines 19–20: the `--dashboard` / `serve` lines lose `[lan]`.
- The ideas list (lines 65–78) mentions dashboard features. Those are now issues on
  this repo; leave a pointer instead.
- Keep the header under 20,000 bytes and ASCII-only, as now.

## 5. Specs (`spec/scripts/analytics/`)

**Delete** the figure-level dashboard examples in `analytics_spec.rb` (`describe
'Dashboard'`, line 653 on):

- characters by game and name
- every section of the overview
- 24/7/30 trend labels
- detail with rest steps
- pins
- theme toggle
- save-image button
- the JSON API

Also delete the matching keys in the driver's `dashboard` scenario (lines 417–484) and the
`'dashboard'` slices in the `offers` and `session_report` scenarios (lines 1261, 1408). This
repo's `test/parity.test.js` covers what they covered.

**Keep**, retargeted at the new routes:

- the Host-header table (`local_hosts`, `lan_hosts` → only the localhost table)
- every `split_headers` case (cut-off lines, two Host headers, long cookies, too many
  headers, long request line)
- `http_missing` 404 and `http_post` 405

**Add:**

| Example | Checks |
|---|---|
| meta | `GET /api/meta` → `app`, `api == 1`, `schema_version`, a token |
| db image | `GET /api/db` → `application/vnd.sqlite3`; the body opens with `SQLite3::Database.new` from a temp file and has the seeded rows |
| WAL rows included | rows written by the collector and not yet checkpointed are in the image |
| token moves | a write from another connection changes the token; no write keeps it, and the image is not rebuilt (same object) |
| CORS allowed | `Origin: https://analytics.elanthia.online` → that `Access-Control-Allow-Origin`, `Vary: Origin` |
| CORS refused | `Origin: https://evil.example` → 403, no CORS headers. Also `https://elanthia-online.github.io`: the old address only redirects now, and other org sites live there |
| no Origin | a request with no Origin (curl, the script's own checks) → 200 without CORS headers |
| preflight | `OPTIONS` → 204 with `Access-Control-Allow-Private-Network: true` and no body |
| redirect | `GET /` → 302 to `site_url?live=PORT` |
| lan refused | `serve 9000 lan` logs the "no longer supported" line and binds 127.0.0.1 |
| headers | every response has `nosniff`, `no-store`, and the new CSP |

`tools/mock-server.js` in this repo answers all of these the same way. It's a quick
reference for expected values.

## 6. PR #2556 description and version

- The summary's "a live read-only web dashboard" and the security bullet about the
  dashboard (no password, Host check, CSP) need rewording for the API.
- `Settings` table: `dashboard` row → `port`, `site_url`, `allowed_origins`.
- The script is pre-release (`v1.0.0` in every commit title so far), so this can ship as
  part of 1.0.0. If 1.0.0 has merged by then, it's a minor bump: the dashboard moves, and
  `lan` goes away.

## 7. Order of work

1. This repo first: publish the site and confirm it works against `tools/mock-server.js`
   (done locally; see the README).
2. Script: sections 1–3 and 5 in one commit
   (`feat(analytics): v1.0.0 serve the database to the hosted dashboard`), then section 4
   and 6 with it or right after.
3. Re-run `tools/gen-fixtures.rb` against the commit **before** step 2, which is the last
   one with the Ruby figures. Keep those fixtures as the parity baseline. After step 2
   the generator can't run any more, because there's no Ruby dashboard left to compare
   against. From then on the fixtures are frozen and this repo's JS is the reference.
4. Manual check in a real Lich session:
   - `;analytics --dashboard`, open the printed URL in Chrome and allow the
     local-network prompt.
   - Watch it update while hunting.
   - Then try Firefox, and Safari if anyone has a Mac (see
     [open-questions.md](open-questions.md)).

## Schema 8 (2026-11-06)

For the character detail pages; analytics.lic as of elanthia-online/scripts@7bfc369a.

- `progress`: a new table, written by `ProgressManager`. Level, regular and ascension
  experience, `until_next`, fame, deeds, long-term exp, Death's Sting, unspent PTP, MTP and
  ATP (from the `PTPs/MTPs` line of `EXPERIENCE` output that passes anyway), and Lumnis, RPA
  and Fash'lo'nae from the `mindState` bar. A row when a milestone changes, experience at
  most every 5 minutes, at least hourly. No game command is sent.
- `cycles`: `exp_regular_start`/`_end` and `exp_asc_start`/`_end` beside the total, since
  post-cap training points count regular experience only.
- `vendor_visits`: `spent`, `room_id` and `town`, and the rows are now recorded by the script
  itself (`ShopWatcher`, setting `track_shops`, on by default). Entering a room the map tags
  as a shop, bank or locksmith opens a visit; leaving it closes it, with the silver read
  meanwhile. It works with any selling script, eloot included; `record_vendor_visit` is used
  only with `track_shops` off.
- `SCHEMA_VERSION` 8; `KNOWN_SCHEMAS` is `['8']`. A schema 7 file is refused (no migrations
  before release).


## Schema 9 (2026-11-06)

From MahtraDR's reviews of elanthia-online/scripts#2556 and of this repo (analytics.lic as
of elanthia-online/scripts@1a03e72e, da37cb4b for the sting row and 8798c180 for the zone). Still before the first
release, so the schema changed rather than gaining a migration.

- `progress` is a `WITHOUT ROWID` table: its primary key `(game, character, timestamp)` is
  the row, with no separate rowid and index to store.
- `progress` readings are honest about their age. Fame, deeds, long-term exp and Death's
  Sting come only from `EXPERIENCE` output, so a row carries them only when a reading
  arrived since the row before (`Experience.updated_at`), and NULL otherwise. The reading
  present when the script starts (infomon keeps it across logins) doesn't count as new.
  Training points are written once, on the row after the `PTPs/MTPs` line, then cleared.
  When the game says "You feel the sting of a recent death slowly fade away." a row with
  `deaths_sting = 'None'` (and no other reading) is written at that moment. Experience moving
  alone waits for the hourly heartbeat.
- Fame on a cycle (`fame_start`/`fame_end`) is taken only from a reading less than two
  minutes old at that moment.
- A hunt that goes idle without a rest is recorded as `rest_reason = 'hunt stopped'` (was
  `'unhandled exit'`, which the page counted as a crash). Stopping the hunting script by hand
  is the usual cause.
- A sale made during a shop visit records the shop's room tag (`gemshop`, `furrier`,
  `pawnshop`, ...) as `vendor_type` and the speaker as `vendor_name`, instead of the first
  word of the sale line. Visits record the town as the location of the nearest room the map
  tags `town`.
- New spending: warehouse storage fees paid from hand (`vendor_type = 'warehouse'`). A
  locksmith quote counts only when it's told to you, and coins a fossil charm returns only
  when they're returned to you: another player's in the same room were counted before.
- `metadata` records the zone Lich runs in: `utc_offset` (seconds) and `zone`, with
  `updated_at` the moment they were read, written on every start in the same transaction as
  the schema version (elanthia-online/scripts@8798c180). `kill_stats.date` and the reports'
  days are that computer's dates; the page warns when its own offset at that moment differs.
- `SCHEMA_VERSION` 9; `KNOWN_SCHEMAS` is `['9']`. A schema 8 file is refused. The fixtures
  were converted by `tools/fixtures-schema9.js`.

The page: the Progress page shows the latest of each reading wherever it is, and when it was
read; Death's Sting stretches run from the death (the end of the `dead` cycle) to the next
None; a hunt ended "hunt stopped" is shown as is, not as a crash.

### Setting: `dashboard.autostart` (2026-11-07)

elanthia-online/scripts@64be5f3e. Off by default. When on, starting `;analytics` also
serves the API on `dashboard.port`, as `--dashboard` does, unless it already runs in this
session or another session answers `/api/meta` on that port as analytics.lic. No API change.

## Schema 10 (2026-11-07)

elanthia-online/scripts@d18ceec8, from an audit of a night of real schema 9 play and two
player requests. Still before the first release.

- **EXPERIENCE is read from its own text.** Freshness came from infomon's timestamp for
  total experience, which infomon moves only when the value changes, so after a death (same
  total, only the sting moved) the reading was lost: four real deaths left no sting row.
  The progress hook now reads the block itself (Fame line to "Exp until lvl" / "Exp to next
  TP", anchored like Lich's parser) and writes each reading as its own row at the moment it
  was shown. Cycle fame uses the same reading time.
- **RESOURCE** is read the same way into new `progress` columns: `resource_name`,
  `resource_weekly`, `resource_total`, `suffused`, `voln_favor`, `covert_arts_charges`,
  `shadow_essence`. The guide asks players to have their rest script type `EXPERIENCE` and
  `RESOURCE`.
- **Floor coins**: "You gather the remaining N coins." is `source_category = 'floor'`.
- **Shop stops** where silver was only paid out, all for something other than the room's
  tag, are named by what it was paid for (a priestess in a room tagged locksmith pool).
- **Reasons**: a rest straight after a death is `after death`; a hunt cut at midnight is
  `midnight`.
- **Settings** (no schema effect): a global `<Lich data>/analytics.yaml` with the defaults
  and a per-character file of blank overrides, each setting commented on its own line.
- `SCHEMA_VERSION` 10; `KNOWN_SCHEMAS` is `['10']`.

The page: Progress shows the latest resources; Death's Sting stretches start at the dead
cycle's start (a potion can cure the sting before the dead cycle ends); Income has
"Coins off the floor" and Consignment as their own sources.

## Schema 11 (2026-11-10)

elanthia-online/scripts@fcbb3c49 (combat, which bumped the schema) and @29181ae2 (the pool), from a player request: each character's damage and kills
per creature, for characters hunting together, and the locksmith pool's depth. Still before the
first release.

- **combat_stats**: per cycle and creature kind, `fought`, `kills`, `assists`, `damage`,
  `hits`, `kill_damage`, with the cycle's `start_time`. Summed from Lich's
  `Combat::Recorder`, which the script runs with the combat tracker (setting `combat`, on
  by default) and which keeps its own `analytics-combat.db` per character.
- **pool_depth**: each time the locksmith pool lists the character's boxes (`ASK <worker> FOR
  RETURN`, as eloot does), `boxes` and `waiting`, with the worker and town; a box turned away
  for a full pool is a row with `full = 1` and no count. Only the character's own list (by
  name) and refusal (straight after its own offer).
- `SCHEMA_VERSION` 11; `KNOWN_SCHEMAS` is `['11']`. The fixtures are converted by
  `tools/fixtures-schema11.js` (both tables added empty).

The page: a Combat card on Hunting, a Locksmith pool card on Income, and both sections on Compare.

Fixed since, with no schema change (elanthia-online/scripts@fc9defdd for the pool's list, @431b0e94 for the split rests), from the 2026-11-11 logs:
- The worker's list puts a blank line, and a mono-font tag, before each box, which ended the
  list before its first box: every `pool_depth` count read 0. Blank lines no longer end it. A
  database from `29181ae2` keeps its zero counts; `DELETE FROM pool_depth WHERE full = 0`, with
  the script stopped, clears them (its `full = 1` rows are right).
- A cycle too short to keep (under 10 seconds) between two of the same kind, most often
  bigshot starting and at once going back to rest, split one rest into two rows. The cycle
  before it now goes on, with its rest steps; a hunt cut by a flap of rest goes on without
  the reason it had stopped for.

Fixed since, from the 2026-11-12 audit (elanthia-online/scripts@01a9f4dc, @a78d68ec, @c2d40f37),
with no schema change:
- Other players' speech, whispers and thoughts were read as the character's own game text,
  so a spoken "You gather the remaining N coins from inside your box" was box silver (and so
  for kills, bank totals, sales, the pool, bounty rewards and task offers). Each hook skips a
  line with a speech, whisper or thought preset, and the speech, thoughts or familiar streams
  (`Overheard`), and thoughts written as plain text (`[General]-GSIV:Name: "`). Over the
  2026-11 logs no line any pattern reads is skipped. The logs have no ESP at all, so its
  markup (a `thoughts` stream, a `thought` preset, or plain text) is assumed, not seen yet.
- A line with bytes that aren't UTF-8 made every pattern raise, and with the filter ahead of
  the hooks' rescue Lich would have dropped the hook; it is read without them, and every hook
  hands the line on whatever happens. `maintenance stats` counts `combat_stats` and `pool_depth`.
- Settings are checked as each file is read: a value of the wrong kind is reported and left
  out. The checks a setting turns on run apart from the cycle state update.
- A death goes on across midnight (it was split, counting two); a rest carried over midnight
  keeps its reason and sends no alert again; a timed-out hunt resumed after a short rest
  counts from then; idle recovery walks on its own thread.
- The weapon check never drops an item and leaves an unset hand alone; the recorder's file
  is opened with Lich's busy handler; a failed start is stopped cleanly.

Fixed since, from the 2026-11-13 review (scripts#2556 round 11; elanthia-online/scripts@688112d3
to @6088896c), with no schema change:
- The Order of Voln's channel (`voln` stream) was read as the character's own text: a Symbol of
  Thought saying a deposit or a box's coins was recorded for every Voln member listening. It's
  skipped like speech, and so are thoughts sent as one `<stream id="thoughts">` element.
- A settings group given one value (`alerts: false`, `dashboard: 8080`) stopped the script; it's
  reported and left out. A dashboard port outside 1 to 65535, or one the computer won't let
  Lich listen on, is reported instead of ending the script.
- Two characters starting on a fresh file: the switch to WAL is tried again for up to 2.5
  seconds, so both open it (it failed about one start in eight).
- A cycle left open by a crash is closed at the next start as `rest_reason = 'crashed'` (unless
  it has a reason), and when it ends where the next cycle began, its end readings
  (`exp_total_end`, `exp_regular_end`, `exp_asc_end`, `exp_field_end`, `fame_end`,
  `encumbrance_end`) are that cycle's starting ones. The site counts `crashed` as a crash.
- The session that loses the dashboard's port to another starting at the same moment says the
  dashboard is already fed. A shop's town is the nearest town room by the map's fixed paths
  (none that depend on the session, such as urchin guides), within 60 seconds, else the room's
  own location.

Fixed since, from the analytics10 audit and round 12 of the review (scripts#2556;
elanthia-online/scripts@6088896c to @4873f5ba), with no schema change:
- A `progress` row for an EXPERIENCE or RESOURCE reading takes the progress bar (`exp`,
  `ascension_exp`, `level`, `until_next`) as it stood when the reading's output ended. The row
  was written by the next minute's check, which read the bar then, so its experience could be
  up to a minute newer than its `timestamp` (on the audited database by a median of 40 to 118,
  at most 1,913). An earlier fix read the EXPERIENCE text instead; another player's indented
  RECITE lines could forge that, and on 1,711 blocks the bar matched the text every time.
  Readings in one second are one row, each value as the later reading left it (a sting that
  faded just after the EXPERIENCE that showed it is `None`). A RESOURCE paired with an
  EXPERIENCE whose row the minute's check already wrote leaves that row's experience alone.
- Kills Lich's combat recorder credits to no one (`killed_by_attack_id` NULL: tremors, a cold
  snap, a death the room only showed), or to a tick (`unowned`: a bleed, but also a nearby
  player's curse or poison), count as this character's when it attacked the creature (and,
  for a tick, dealt it damage), and nothing else could have made the kill: no other player's
  attack on it (`ours = 0`, not inbound, unowned or orphan), and during its life no other
  player's spell with no target (`foreign_caster = 1`, an area spell) and no damage the
  recorder couldn't attribute (`orphan = 1`, which may be ours or a groupmate's). Those two
  aren't tied to the creature or the room, so they lean toward crediting no one. Our own
  spell on a target the recorder couldn't place (no target, `target_kind = 'foreign'`, not an
  orphan or another player's) doesn't block a kill. On the audited database the rule
  recovered 1.5 to 4% of the characters' kills. The recorder's side is
  elanthia-online/lich-5#2415.
- A cycle a crash left open is `crashed`, or `crashed (<reason>)` when it had one (a rest
  bigshot started: `crashed (wounded.)`). `hunt stopped` stays. The site counts both forms as
  a crash and files the second under its reason in "Rest reasons today".
- The cycle Lich went down in (its login's last, with nothing after it) ends with the readings
  at the next start, when the crash was within the hour, the game has sent experience, and
  they're no less than its own start's. Offline absorption (15 exp per 10 minutes on a paid
  account, `FLAG OFFLINEEXP`, on by default) lands on it, at most 90 at the plain rate.
- A crumbled corpse's coins (its search said it crumbled, melted or dissolved, and the game
  didn't gather them) picked up later with a fossil charm or with GET COINS count once, with
  the kill. An ordinary corpse's silver goes to the purse, so a pile the same size is floor
  silver.
- A shop's town walk takes no gate or portal (the comment says so); "the hamlet of" is
  trimmed like "the village of".
- `dashboard.port` must be a whole number from 1 to 65535: a fraction ended the script.
- The API answers `Cross-Origin-Resource-Policy: same-origin` and refuses an `/api/` request
  marked `Sec-Fetch-Site: cross-site` with no `Origin` (another site's `<img>` or no-cors
  fetch), before building the database. See [api.md](api.md).
- A `</stream>` ends only a `<stream id>` element: one arriving inside another player's
  multi-line thought no longer lets the rest of it be read as this character's.

Fixed since, from the analytics11 audit (elanthia-online/scripts@4873f5ba to @2ed7206a), with no
schema change:
- Queued writes begin `IMMEDIATE`. A write that read before it wrote ran deferred, and its first
  write failed at once, without the busy wait, when the other character's session held the lock
  (`SQLITE_BUSY`) or had written since the read (`SQLITE_BUSY_SNAPSHOT`, Sequel's
  `SerializationFailure`). That was the source of the "database busy" errors, one or two a day per
  character, all retried.
- `alerts.long_rest_minutes` (default 20) alerts once per rest that lasts that long, naming the rest
  step running. A rest is timed from its start, which a flap back into it and the midnight split
  both keep. On the audited database, normal rests were at most 10 minutes; stuck ones ran 2.4 to
  12.6 hours.

Fixed since, from the analytics12 audit (elanthia-online/scripts@2ed7206a to @5d055b5e), with no
schema change:
- The three game-text hooks (silver and kills, progress, bounties) run at Lich hook priority 1000
  (Lich runs higher first; Lich 5.22 and later take a priority). They only read. briefcombat 2.0.0 as
  first written ran at 50 and returned nil for your own "You search the ..." line, so no kill was
  counted while it ran: on the audited database, a day and a half for one character and nine hours
  for the other. briefcombat's PR (elanthia-online/scripts#2643) now runs it at -100 as well.
- A withdrawal paid as a note ("...we will have to give you a Vornavis promissory note for that
  amount." ... "That is a 0 silver surcharge.") moves the total by the note's value when the note is
  read within 5 seconds (ledger reads it at once), plus the surcharge. Mist Harbor's teller states
  the balance left, which shows the note against its last line as `unstated`. Otherwise the
  teller's next line does the same, or the next listing sets the total.
- `SILVER DROP` compares silver found per hunt hour (kills, floor, box, sale, bounty), not the bank
  total's change, and the day it alerted is kept in `metadata` (`silver_alert_<game>:<name>`).

Fixed since, from the analytics13 audit (three days of two characters' logs against their database;
elanthia-online/scripts@5d055b5e to @03dc78eb), with no schema change:
- A corpse whose decay the script didn't name ("A disfigured hive thrall sags inward ... until only a
  grisly smudge remains", "Rot consumes ...", "... turns to greyish-green dust") dropped its coins
  unremembered, so a fossil charm or GET COINS after the prompt booked them again as `floor` silver,
  on top of the kill's `kill_stats.total_silver`. One character's three days had 2,758 of 2,770
  floor piles (925k silver) counted twice, and Income adds the two. The decay words are wider, and
  any searched corpse's silver is now remembered for 60 seconds: a pile its size picked up that
  soon is the corpse's. So `floor` is coins that were never a corpse's (elanthia-online/scripts@6bf9d3af).
  A database from before keeps its duplicates; they can only be found against the game logs.
- "You deposit your chit worth N" (a mining or kraken chit) moves the bank total, as a note does.
- A cycle under 10 seconds is dropped and the next takes its time; a bounty, offer, silver event or
  shop stop written in those seconds kept the dropped `cycle_id` (2 bounties and 2 offers on the
  audited database pointed at no cycle). They move to the cycle that took its time. A task finished
  in town (herb, gem, heirloom), whose row is written at the reward, is filed under the cycle it was
  first seen in, like a hunted one; its silver stays with the turn-in (elanthia-online/scripts@38bcab35).
- Bigshot says `:resting` as soon as a rest check passes and can fight on (a group member stunned)
  until its rest starts: 140 rests began early, 2,500 seconds of fighting counted as rest. A
  resting status counts as the hunt while bigshot's hunt monitor hook is up.
- `rest_steps`: time goes to the listed script started last of those running, not the first listed.
  ebounty runs the whole rest, so it took nearly all of it (healing and spells near zero); the
  eherbs, ewaggle or go2 it starts now take theirs. Rest breakdowns before and after aren't
  comparable.
- `cycles.fame_end`: tablego types EXPERIENCE in the rest after a hunt, so 2 of 1,122 hunts had one.
  The first reading within 2 minutes of a cycle ending without one, before the next hunt, is now its
  end.
- A cycle that ends in a death is kept however short, so the dead cycle starts at the death (a
  dropped wounded rest moved it up to 9 seconds early) and a hunt that died in its first seconds
  still says `died`. The next cycle starts at the second the last ended (one gap of a second).
- The locksmith pool's list read a box ready to return ("97.  A copper-edged thanot box.", listed
  without its tip) as the end of the list, losing it and any box after it, in `pool_depth.boxes`
  (elanthia-online/scripts@03dc78eb).
- Vornavis and Solhaven are one town: the taskmaster says "town of Vornavis" for Solhaven's
  creature, bandit and heirloom tasks and "Solhaven" for its gem tasks, so one town's offers were
  split in two. `Util.town` stores Solhaven (offers' `town`, a task's `area`, a shop's town) and
  reads an older row's Vornavis as Solhaven in the bounty and offer labels; the site's `townName`
  does the same (elanthia-online/scripts@7ca35577).
