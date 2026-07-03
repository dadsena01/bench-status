# bench-status

One-screen dashboard for your Frappe bench. See all your sites, hosts, and apps — then run common commands without leaving the terminal.

![screenshot](screenshot.png)

## Install

```bash
curl -sL https://raw.githubusercontent.com/dadsena01/frappe-bench-status/main/install.sh | bash
```

No dependencies beyond what you already have. Run `bench-status` from anywhere after install.

**Uninstall**: delete the symlink (`rm ~/.local/bin/bench-status`) and the script (`rm <bench-dir>/bench-status`).

## How it works

A single bash script that lives in your bench directory. Symlinked to `~/.local/bin/` so it's always in PATH. Reads your bench filesystem — no database queries, no API calls, no config changes.

## Features

### Dashboard

When you run `bench-status`, it shows:

| Column | What it means |
|---|---|
| **Site** | All sites found in `sites/*/site_config.json` |
| **Host** | ✓ if the site has a `/etc/hosts` entry, ✗ if not. Shows `dev` if `developer_mode=1` |
| **Status** | ● live if the bench port is listening, ○ idle if not |

The header bar shows total sites, total apps, port, whether bench is running, the default site (if set via `bench use`), and the bench path.

### Interactive actions — quick reference

| Key | Action |
|---|---|
| `m` | Migrate a site |
| `c` | Clear cache on a site |
| `o` | Open a site in browser |
| `g` | Git status across all apps |
| `b` | Open an app in VS Code |
| `l` | Tail last 5 error log lines per site |
| `n` | Create a new app or new site |
| `i` | Install an existing app onto a site |
| `d` | Show app dependencies + apps per site |
| `h` | Clean duplicate `/etc/hosts` entries |
| `u` | Update apps → build → migrate |
| `k` | Backup a site |
| `s` | Open the Frappe Python console |
| `p` | Process stats (CPU/mem) |
| `a` | Flush the Redis cache |
| `t` | Run tests for an app |
| `x` | Disk usage per site/app |
| `z` | Database size per site |
| `r` | Restart bench |
| `q` | Quit |

### Command reference — when to use, what it runs, example

Every key first asks you to pick a site and/or app by number, then runs the command below from your bench directory.

---

#### `m` — Migrate a site
**When:** After pulling code, changing a DocType, or adding fields/patches — apply pending schema changes and run patches.
**Runs:** `bench --site <site> migrate`
**Example:** pick `airplane.localhost` → runs `bench --site airplane.localhost migrate`

#### `c` — Clear cache
**When:** UI/JS/permissions look stale, or after editing hooks/fixtures and things don't reflect.
**Runs:** `bench --site <site> clear-cache`
**Example:** pick `airplane.localhost` → runs `bench --site airplane.localhost clear-cache`

#### `o` — Open in browser
**When:** Quickly launch a site in your default browser.
**Runs:** `xdg-open http://<site>:<port>`
**Example:** pick `airplane.localhost` → opens `http://airplane.localhost:8000`

#### `g` — Git status (all apps)
**When:** Check which apps have uncommitted changes or are ahead/behind their remote before pulling/pushing.
**Runs:** per app — `git rev-parse --abbrev-ref HEAD`, `git status --porcelain`, `git rev-list --count @{upstream}..HEAD`
**Example:** shows `airplane_mode   main   dirty (3)   ↑ 1 ahead`

#### `b` — Open app in VS Code
**When:** Jump straight into an app's source in your editor.
**Runs:** `code apps/<app>`
**Example:** pick `airplane_mode` → runs `code apps/airplane_mode`

#### `l` — Tail error logs
**When:** Something broke — see the last few errors per site without hunting for the file.
**Runs:** `tail -5 sites/<site>/logs/error.log` for each site
**Example:** prints `airplane.localhost: <last 5 error lines>`

#### `n` — New app / new site
**When:** Start a brand-new app, or spin up a fresh site. Runs interactively so prompts work.
**Runs:**
- New app → `bench new-app <name>` (asks title, publisher, email, license)
- New site → `bench new-site <name> [--install-apps <a> <b>] && bench --site <name> add-to-hosts` (asks MySQL root + Administrator passwords)

**Example:** New site `demo.localhost` installing `airplane_mode` → runs `bench new-site demo.localhost --install-apps airplane_mode && bench --site demo.localhost add-to-hosts`

#### `i` — Install app onto a site
**When:** You already have an app in the bench and want to add it to an **existing** site.
**Runs:** `bench --site <site> install-app <app>`
**Example:** pick app `airplane_mode`, site `airplane.localhost` → runs `bench --site airplane.localhost install-app airplane_mode`

#### `d` — Dependencies
**When:** See each app's `required_apps` (from `hooks.py`) and exactly which apps are installed on each site.
**Runs:** greps `required_apps` in each `hooks.py`, plus `bench --site <site> list-apps`
**Example:** prints `erpnext → frappe` and `airplane.localhost → apps: frappe, airplane_mode`

#### `h` — Clean hosts
**When:** Duplicate `127.0.0.1 <site>` lines piled up in `/etc/hosts` after many `add-to-hosts` runs.
**Runs:** detects duplicates with `awk`; on confirm, rewrites `/etc/hosts` via `sudo` removing repeats.
**Example:** finds `airplane.localhost` twice → asks `[y/N]` → removes the duplicate

#### `u` — Update apps
**When:** Pull latest code and rebuild/migrate in one go.
**Runs (in order):** `cd apps/<app> && git pull` (one app or all) → `bench build` → `bench --site <site> migrate` for every site
**Example:** pick `0) all apps` → pulls each app, then `bench build`, then migrates every site

#### `k` — Backup a site
**When:** Before a risky migration/update, or to keep a snapshot.
**Runs:** `bench --site <site> backup` — or `bench --site <site> backup --with-files` if you answer `y` to "Include files?"
**Example:** pick `airplane.localhost`, files `y` → runs `bench --site airplane.localhost backup --with-files`

#### `s` — Python console
**When:** Poke at data or test API calls in a live Frappe shell (`frappe.get_doc`, `frappe.db.sql`, …).
**Runs:** `bench --site <site> console`
**Example:** pick `airplane.localhost` → drops you into `bench --site airplane.localhost console`

#### `p` — Process stats
**When:** Check what's eating CPU/memory — gunicorn, redis, socketio, workers.
**Runs:** `ps -eo pid,pcpu,pmem,etime,cmd --sort=-pcpu` filtered to bench processes
**Example:** shows top bench processes with `PID CPU% MEM% ELAPSED CMD`

#### `a` — Clear Redis
**When:** Cache is corrupt or you want a hard flush of the Redis cache instance (more forceful than `c`).
**Runs:** `redis-cli -u <redis_cache url from common_site_config.json> FLUSHALL`
**Example:** runs `redis-cli -u redis://127.0.0.1:13000 FLUSHALL`

#### `t` — Run tests
**When:** Run an app's test suite against a site.
**Runs:** `bench --site <site> run-tests --app <app>`
**Example:** pick app `airplane_mode`, site `airplane.localhost` → runs `bench --site airplane.localhost run-tests --app airplane_mode`

#### `x` — Disk usage
**When:** Find what's taking space — big sites (backups/files), apps, logs.
**Runs:** `du -sh sites/*/  apps/*/  logs`
**Example:** prints `1.2G sites/airplane.localhost/`, `340M apps/erpnext/`

#### `z` — Database sizes
**When:** See how large each site's database is.
**Runs:** `bench --site <site> mariadb -e "SELECT ROUND(SUM(data_length+index_length)/1024/1024,1) FROM information_schema.tables WHERE table_schema='<db>';"`
**Example:** prints `airplane.localhost   84.5 MB`

#### `r` — Restart bench
**When:** Apply changes to `hooks.py`, config, or workers on a running bench.
**Runs:** `sudo supervisorctl restart all` (production/supervisor setups). For a foreground `bench start`, it tells you to `Ctrl+C` and restart manually — a piped script can't restart your interactive process.
**Example:** supervisor setup → runs `sudo supervisorctl restart all`

#### `q` — Quit
Exit the dashboard.

> **Note:** `n`, `i`, `s`, `u`, `k`, `t` run in a real TTY (not piped), so their prompts and live output work correctly. This is the fix for the earlier "new app/site hangs" behavior.

### Auto-show on cd

The install script asks whether you want this. If yes, every time you `cd` into the bench directory, `bench-status` runs automatically. Controlled by a `PROMPT_COMMAND` hook in `.bashrc`.

## Requirements

- **bash 4.3+** — needed for the `pick()` function (uses nameref `local -n`)
- **`bench`** in PATH — obviously
- **`ss`** — for port check (ships with `iproute2` on Linux, installed by default)
- **`python3`** — optional, used for parsing `common_site_config.json`. Falls back to port 8000.

Works on Linux. Should work on macOS if you have the same tools.

## Contributing

Issues, feature requests, and pull requests welcome.

Open an issue or PR if you want to add something new.

## License

MIT. Do whatever you want with it.
