---
name: diode-drive-live-review
description: Deep empirical live review of a running Diode Drive instance combining scripts/live_audit, scripts/remote_rpc probes, OS/SQLite health, and log forensics (error.log + debug.log) to find regressions, infinite sync loops, ETS/LiveView stalls, canister issues, and chain flapping. Use when asked to review a running Diode Drive node, find live regressions/bugs/performance impacts, or audit logs and live state.
---

# Diode Drive Live Review

Empirical, read-only review workflow for a running Diode Drive instance (local or remote). Always gather measurements from the **running** node and logs before hypothesizing or modifying code.

Companion skill for general Elixir node RPC: [elixir-live-rpc-debug](../elixir-live-rpc-debug/SKILL.md).

## Safety Rules (Mandatory)

1. **Read-only by default.** Never mutate live state, delete rows, flush caches, stop GenServers, or trigger OTA reloads during a review unless the user explicitly asks.
2. **Never leak credentials.** Never print or read `scripts/remote_rpc.conf` contents, API keys, bearer tokens, `-setcookie`, passwords, invite codes, or raw LiveView assign values (inspect **keys and sizes** only).
3. **Never touch `debug.log` blindly with huge dumps.** Summarize, group, and normalize; cite counts, time spans, and concrete line/stack samples.
4. **Watch the 4 KB `inspect/1` limit.** `DdriveWeb.RemoteRPC.eval_expression/2` returns `inspect(value)` with Elixir's default `printable_limit: 4096` and `limit: 50`. Keep RPC probe outputs compact JSON (< 3.8 KB) or paginate/slice inside the expression.

## End-to-End Workflow

```
1. Check target & version   → scripts/remote_rpc status <target>; compare OTA vs git HEAD
2. Run full baseline audit  → scripts/live_audit --target <target> (all probes in <15s)
3. Triage red flags         → separate active/recent regressions from historical noise
4. Correlate with git log   → map hot frames / spam / errors to recent PRs & commits
5. Deep-dive each red flag  → targeted read-only RPC + SQLite + log slice drills
6. Verify root cause in lib → read exact source lines; prove mechanism empirically
7. Report with evidence     → exact counts, timestamps, metrics, commits, & fix plan
```

## 1. Quick Connectivity & Baseline Audit

```bash
# List configured devices (prints prefix/device_id/note only — never api_key)
scripts/remote_rpc list
scripts/remote_rpc status 0530

# If running from a git worktree without scripts/remote_rpc.conf, point at it:
export REMOTE_RPC_CONFIG=/path/to/main/scripts/remote_rpc.conf

# Full read-only live audit (local instance: OS + VM + ETS/LV + Sync/Chain + SQLite + logs)
scripts/live_audit --target 0530

# Structured JSON output (for diffing before/after a fix)
scripts/live_audit --target 0530 --json > /tmp/audit_before.json

# Remote target (skip local OS, WAL files, and log dir)
scripts/live_audit --target 0c20 --skip-logs

# Offline log/SQLite forensics only (no running node needed)
scripts/live_audit --skip-rpc --log-dir ~/.config/ddrive --zones-dir ~/Zones

# Run an individual probe standalone
scripts/remote_rpc 0530 - < scripts/rpc/live_audit_vm.exs
scripts/remote_rpc 0530 - < scripts/rpc/live_audit_ets_lv.exs
scripts/remote_rpc 0530 - < scripts/rpc/live_audit_sync.exs
scripts/remote_rpc 0530 - < scripts/rpc/live_audit_sqlite.exs

# 30s folder SQL telemetry profiler
scripts/remote_rpc 0530 - < scripts/rpc/folder_sql_profile.exs
```

Repo reference: `docs/live-review.md` and `docs/debug-log-analysis.md`.

## 2. Red-Flag Thresholds

| Area | Warn | Crit | What it usually means |
|------|------|------|-----------------------|
| OS zombies | `> 0` `<defunct>` | — | Unreaped child BEAM/port process from prior crash/restart |
| RSS vs BEAM mem | `RSS > max(2x BEAM, BEAM + 250MB)` | — | Allocator fragmentation, binary/NIF leak, or large WebKit/SQLite overhead |
| Scheduler wall-time | `>= 70%` | `>= 90%` | CPU saturation, tight poll loop, or O(N) scan in hot path |
| GC churn (5s) | `>= 200 MB` reclaimed | — | Short-lived map/list allocation storm (e.g. `:ets.foldl`, copying full maps) |
| Mailbox queue | `>= 100` | `>= 1000` | Blocked GenServer (sync SQL, slow RPC, or slow LiveView render) |
| LiveView heap | `>= 4 MB` (info) / `>= 8 MB` (warn) | — | Fat assigns retained in socket state |
| Single LV assign | `>= 256 KB` | — | Unscoped map/list in assigns (e.g. full `Model.PeerProfile.peers()` map) |
| `DownloadManager` | `store_retries > 0` or `delete_retries > 0` or queued > 0 | DEAD | Infinite copy/case-collision loop or stuck worker |
| `Model.Folder` | — | Any active drive dead | Zone DB crashed or failed to start |
| `Canister` | `>= 5` unfinalized or `download_file_errors >= 3` | — | Stuck uploads starving Finch pool or stale/corrupt canister blob loop |
| `UserMonitor` | `identity_retry == true` | — | Transient RPC failure or Base/Sapphire rate-limit |
| `contract_block_cache` | `A -> B -> A` state_hash flap | — | Relay returning inconsistent roots across blocks, triggering redundant eth_calls |
| Relays | `< 3` relays or `latency >= 2000ms` | Manager DEAD | Network/relay degradation |
| SQLite PRAGMAs | `journal_mode != wal` or `journal_size_limit < 0` | — | Unbounded WAL growth risk |
| SQLite `-wal` disk | `>= 16 MB` | — | Missing checkpoint or stale/archived DB without size limit |
| `debug.log` spam | `>= 500x` normalized line | — | Tight retry/spin loop or overly noisy progress logging |
| `Slow live_view` | `>= 20` warnings | — | O(N) ETS scan or sync SQL in `handle_info`/`render` |
| `SLOW Sql` | `max >= 1.0s` | — | Missing index or full table scan on growing table |
| `error.log` | Any recent errors (`--recent-mins 60`) | — | Active regression (compare `r=` vs `h=` counts) |

## 3. Correlating Live Findings Against `git log` & OTA Version

Compare the running node's `ddrive_vsn` and `ota` path (`update-X.Y.Z`) with the repo:

```bash
# Check which commits landed recently in the hot files reported by Slow live_view / error.log
git log -n 20 --oneline
git log -n 10 --oneline -- lib/model/user.ex lib/transfers/download_manager.ex lib/model/folder.ex lib/canister/metadata.ex

# Confirm whether running beams are from an OTA directory older or newer than HEAD
ls -lt ~/.config/ddrive/update-*/ | head -20
```

When a `Slow live_view` stacktrace or `error.log` crash points to `lib/foo.ex:123`, run:

```bash
git blame -L 115,135 lib/foo.ex
```

to check if a recent PR introduced the regression!

## 4. Deep-Dive Drilldown Recipes (Read-Only)

### A. Infinite Sync / `DownloadManager` Loops

Symptoms: high `DownloadManager copying local same hash` in `debug.log`, high `gc_mb`, `DownloadManager` + `Model.Folder` at top of `top_cpu`, or `store_retries > 0`.

```bash
# Sample which path/drive is spinning in debug.log
grep -n "DownloadManager copying local same hash" ~/.config/ddrive/debug.log | tail -20

# Inspect DownloadManager state counts & retry maps (never dump huge structs!)
scripts/remote_rpc 0530 '
dm = :sys.get_state(Process.whereis(DownloadManager), 2000)
%{
  dirty: MapSet.to_list(dm.dirty_drives) |> Enum.map(&Path.basename/1),
  store_retries: Enum.take(dm.store_retries, 10),
  delete_retries: Enum.take(dm.delete_retries, 10),
  queues: dm.candidate_lengths |> Enum.filter(fn {_, n} -> n > 0 end) |> Enum.map(fn {p, n} -> {Path.basename(p), n} end)
} |> inspect(limit: 30)
'

# Check for dual-case collisions in SQLite on case-sensitive Linux
scripts/remote_rpc 0530 '
db = Path.expand("~/Zones/NEW - Diode Marketing")
Model.Folder.query!(db, "SELECT path, version, version_time, hex(hash) AS h FROM current_files WHERE lower(path) = lower(?1)", ["Brand/_Archive/_Archive/.ddrive_id"])
|> inspect()
'
```

### B. ETS & LiveView Stalls (`Slow live_view`, High Heap/GC)

Symptoms: `Slow (100ms) live_view ChatLive.handle_info`, `DriveLive.render`, high `DriveOptionLive` assign (`peer_profiles`), or high 5s GC churn.

```bash
# Group Slow live_view traces by top app frame in debug.log
scripts/live_audit --skip-rpc --json | jq '.logs.debug.slow_lv_top'

# Inspect exact assign sizes (KEYS + KB only — NEVER print values!)
scripts/remote_rpc 0530 '
ws = :erlang.system_info(:wordsize)
for pid <- Process.list(),
    info = Process.info(pid, [:dictionary, :total_heap_size]),
    d = info[:dictionary] || [],
    match?({DdriveWeb.DriveOptionLive, :mount, 3}, d[:"$initial_call"]) do
  %{socket: %{assigns: a}} = :sys.get_state(pid, 1500)
  a |> Map.drop([:__changed__, :flash])
    |> Enum.map(fn {k, v} -> {k, div(:erts_debug.size(v) * ws, 1024)} end)
    |> Enum.sort_by(&elem(&1, 1), :desc)
    |> Enum.take(10)
end |> inspect()
'
```

Check whether a hot helper calls `Model.PeerProfile.peers()` / `:ets.foldl` / `:ets.tab2list` instead of O(1) `Model.PeerProfile.get/1` or `cached_display_name/1`.

### C. SQLite Query Plans & WAL Health

Symptoms: `SLOW Sql transaction on ... took >1s`, large `-wal` files (`>= 16 MB`).

```bash
# Inspect EXPLAIN QUERY PLAN for a suspected slow query (read-only)
scripts/remote_rpc 0530 '
db = Path.expand("~/Zones/NEW - Diode Marketing")
Model.Folder.query!(db, "EXPLAIN QUERY PLAN SELECT MAX(creation_time) FROM group_messages WHERE origin_hash IN (SELECT hash FROM group_data_temp) AND message <> \x27\x27")
|> inspect(limit: 30)
'

# Check existing indexes on a table
scripts/remote_rpc 0530 '
db = Path.expand("~/Zones/NEW - Diode Marketing")
Model.Folder.query!(db, "SELECT name, sql FROM sqlite_master WHERE type=\x27index\x27 AND tbl_name=\x27group_messages\x27")
|> inspect(limit: 30)
'

# Profile hot folder SQL calls for 30s
scripts/remote_rpc 0530 - < scripts/rpc/folder_sql_profile.exs
```

Note: legacy or archived `.sq3` files sitting *inside* a synced zone folder (e.g., debug log snapshots) are NOT managed by `Model.Folder` PRAGMAs — distinguish active app/zone DBs from backed-up `.sq3-wal` artifacts.

### D. Canister Decrypt & Unfinalized File Checks

Symptoms: repeated `File download progress ...: 100` for the same files every ~5s, `Finch was unable to provide a connection`, `:hmac_mismatch`, or high `canister_unfin`.

```bash
# Compare stale remote_file_updates version_time vs local current_files tombstone
scripts/remote_rpc 0530 '
db = Path.expand("~/Zones/NEW - Diode Marketing")
Model.Folder.query!(db, "SELECT f.file_id, f.file_name, f.file_finalized, f.file_size FROM canister_file_system_files f WHERE f.file_finalized != 1 LIMIT 15")
|> inspect(limit: 30)
'

# Count per-error-cap entries in Globals (without copying the whole table!)
scripts/remote_rpc 0530 '
:ets.select(Globals, [{{{Canister.FileSystem, :download_file_errors, :_}, :"$1"}, [], [:"$1"]}])
|> Enum.frequencies()
|> inspect()
'
```

If a canister file repeatedly downloads to `100%` without advancing, check whether `remote_file_updates.version_time > local.version_time > decrypted_blob.version_time` (the decrypted inner metadata is older than the local tombstone, so `Canister.Metadata.decrypt_and_store/6` skips storing without reconciling the stale remote row).

### E. Base / Chain Root Flapping

Symptoms: `RPC method owner/Members/Drives/Nonce called N times on <blk> @ Base`, `chain_flaps` red flag from `live_audit`, or `UserMonitor.Base` crashes.

```bash
# Inspect recent state_hash sequence per chain/contract in contract_block_cache
scripts/remote_rpc 0530 '
Model.App.query!("SELECT chain_id, hex(contract_address) AS addr, block_number, hex(state_hash) AS sh FROM contract_block_cache WHERE chain_id = 8453 ORDER BY block_number DESC LIMIT 20")
|> Enum.map(fn r -> {r[:block_number], String.slice(r[:addr] || "", 0, 8), String.slice(r[:sh] || "", 0, 8)} end)
|> inspect(limit: 30)
'

# Compare relay-reported peak block & state_hash across DiodeClient.Manager relays
scripts/remote_rpc 0530 '
%{conns: conns} = :sys.get_state(Process.whereis(DiodeClient.Manager), 2000)
conns |> Map.values() |> Enum.map(fn i ->
  p = i.peaks[DiodeClient.Shell.Base] || %{}
  num = if is_binary(p["number"]), do: :binary.decode_unsigned(p["number"]), else: nil
  sh = if is_binary(p["state_hash"]), do: DiodeClient.Base16.encode(p["state_hash"]) |> String.slice(0, 8), else: nil
  {i.key, i.latency, num, sh}
end) |> inspect(limit: 20)
'
```

If multiple relays disagree on `state_hash` at the same or oscillating `block_number`, root cause is upstream relay-side (`diode_node` `basegetaccountroot`), and client-side hardening belongs in `UserMonitor` / `Contract.Cache` resilience.

## 5. Reporting Findings

Always structure the final review with:

1. **Snapshot header:** target prefix, `ddrive_vsn`, OTA dir, `git HEAD`, uptime, sample duration.
2. **Active regressions (ranked P0/P1/P2):** exact counts, time spans, affected zone/module/line, linked commit/PR (`git blame`), and whether it's client-side, relay-side, or historical.
3. **Empirical proof:** exact command + observed metric/log excerpt (redacted!).
4. **Before/after verification:** re-run `scripts/live_audit --target <target>` after fixes land and compare `--json` outputs.
