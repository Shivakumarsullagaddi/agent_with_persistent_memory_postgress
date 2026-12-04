# End-to-End Local Setup Guide

This guide shows how to run the **Cafe Concierge** ADK agent on your machine. You run it twice: first with ADK's default local storage, then with **PostgreSQL persistent memory** through `DatabaseSessionService`.

Commands are given for **Windows PowerShell** first. macOS/Linux Bash versions appear wherever the syntax differs.

| Item | Value in this repo |
|---|---|
| Agent package | `cafe_concierge/` (`root_agent` in [`cafe_concierge/agent.py`](../cafe_concierge/agent.py)) |
| Model | `gemini-3.5-flash` |
| ADK version | `google-adk==1.25.0` (pinned in [`pyproject.toml`](../pyproject.toml)) |
| DB driver | `asyncpg` + `greenlet` |
| Python | 3.12+ (`requires-python = ">=3.12"`, see `.python-version`) |
| Database | `agent_db` on `127.0.0.1:5432` |

---

## Prerequisites

| Tool | Notes |
|---|---|
| **Python 3.12+** | The project's `pyproject.toml` requires `>=3.12`. `uv` can install it for you (`uv python install 3.12`). |
| **uv** | Windows: `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 \| iex"` · macOS/Linux: `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| **PostgreSQL + pgAdmin 4** | Any recent PostgreSQL version. The Windows installer from postgresql.org includes pgAdmin 4 and `psql`. |
| **Model access** (pick one) | **Vertex AI:** Google Cloud CLI, then `gcloud auth application-default login`. **Or Gemini API key:** from Google AI Studio. |

Check your installs:

```powershell
python --version
uv --version
psql --version
gcloud --version   # only for Vertex AI mode
```

> **Windows tip:** if `psql` is not found, add PostgreSQL's `bin` folder to your `PATH`, for example `C:\Program Files\PostgreSQL\<version>\bin`.

---

## Step 1: Set up local PostgreSQL

### 1a. Create the `agent_db` database

**Option 1: pgAdmin 4**

1. Open pgAdmin 4 and connect to your local server (host `127.0.0.1`, port `5432`, user `postgres`).
2. Right-click **Databases** and choose **Create → Database…**
3. Set **Database** to `agent_db`, keep **Owner** as `postgres`, and click **Save**.

**Option 2: `psql` CLI**

```powershell
psql -U postgres -h 127.0.0.1 -p 5432 -c "CREATE DATABASE agent_db;"
```

`psql` asks for the `postgres` user's password. If the database already exists, you will see `ERROR: database "agent_db" already exists`, which is fine.

### 1b. Test the connection on `127.0.0.1:5432`

```powershell
# Is the port reachable?
Test-NetConnection 127.0.0.1 -Port 5432        # look for TcpTestSucceeded : True

# Can you log in to agent_db?
psql -U postgres -h 127.0.0.1 -p 5432 -d agent_db -c "SELECT current_database(), version();"
```

```bash
# macOS/Linux
pg_isready -h 127.0.0.1 -p 5432
psql -U postgres -h 127.0.0.1 -p 5432 -d agent_db -c "SELECT current_database(), version();"
```

### 1c. URL-encode special characters in `DB_PASSWORD`

The password goes inside a connection URL. If it contains characters such as `@ : / ? # % & +` or spaces, URL-encode it first. Otherwise the URL is parsed incorrectly and you get errors like "invalid port" or "password authentication failed".

| Character | Encoded |
|---|---|
| `@` | `%40` |
| `:` | `%3A` |
| `/` | `%2F` |
| `#` | `%23` |
| `%` | `%25` |
| `?` | `%3F` |
| `&` | `%26` |

```powershell
# PowerShell: encode a password
[uri]::EscapeDataString('p@ss:word#1')          # -> p%40ss%3Aword%231
```

```bash
# macOS/Linux
python3 -c "import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=''))" 'p@ss:word#1'
```

---

## Step 2: Set up the project and dependencies

### 2a. Install dependencies

Clone or open the repository, then run this from the **project root** (the folder that contains `pyproject.toml`):

```powershell
cd path\to\agent_with_persistent_memory_postgress
uv sync
```

`uv sync` creates `.venv/` and installs the exact versions from `uv.lock`, including `google-adk==1.25.0`, `asyncpg` and `greenlet`. `python-dotenv` comes in as an ADK dependency.

**Starting from scratch instead?** These commands rebuild the same dependency set in a new project:

```powershell
uv init
uv add google-adk asyncpg greenlet python-dotenv
```

### 2b. Configure `cafe_concierge/.env`

ADK automatically loads `.env` from the agent folder. Copy the template:

```powershell
Copy-Item cafe_concierge\.env.example cafe_concierge\.env
```

```bash
# macOS/Linux
cp cafe_concierge/.env.example cafe_concierge/.env
```

Then edit `cafe_concierge/.env` and keep **one** of the two modes:

**Option A: Vertex AI**

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=1
GOOGLE_CLOUD_PROJECT=your-gcp-project-id
GOOGLE_CLOUD_LOCATION=global
```

Then authenticate once:

```powershell
gcloud auth application-default login
gcloud config set project your-gcp-project-id
```

The project must have the **Vertex AI API** enabled.

**Option B: Gemini API key**

```dotenv
GOOGLE_GENAI_USE_VERTEXAI=0
GOOGLE_API_KEY=your-gemini-api-key
```

> `.env` is listed in `.gitignore`. Never commit real project IDs, API keys or passwords. Only `.env.example` (placeholders) belongs in git.

---

## Step 3: Run without PostgreSQL (local / ephemeral)

Run every `adk` command from the **project root**, which is the folder that *contains* `cafe_concierge/`, not from inside `cafe_concierge/`:

```powershell
cd path\to\agent_with_persistent_memory_postgress
uv run adk web
```

Open <http://127.0.0.1:8000> and select **cafe_concierge** in the top-left app dropdown.

### Where state lives in this mode

With no `--session_service_uri`, ADK 1.25 stores sessions in a local SQLite file, **`cafe_concierge/.adk/session.db`**. This mode is fine for development, but it is not shared and not production storage.

To watch state reset:

1. Chat: *"I'm vegan"* and then *"I'll have an oat milk latte."*
2. Stop the server (`Ctrl+C`).
3. Delete the local store:

   ```powershell
   Remove-Item -Recurse -Force cafe_concierge\.adk
   ```

   ```bash
   # macOS/Linux
   rm -rf cafe_concierge/.adk
   ```

4. Run `uv run adk web` again. The previous sessions are gone, and asking *"What are my dietary preferences?"* returns nothing saved.

For a **purely in-memory** run, where everything resets whenever the server restarts and no `.adk` file is used, start the server this way:

```powershell
uv run adk web --session_service_uri "memory://"
```

Restart it and every session and preference is gone. This limitation is what PostgreSQL solves in the next step.

---

## Step 4: Run with PostgreSQL persistent memory (`DatabaseSessionService`)

Set the password in your shell. Never hard-code it in files. Then start ADK with a PostgreSQL session service URI:

```powershell
# Windows PowerShell (session variable; URL-encode it if it has special chars, see Step 1c)
$DB_PASSWORD = "your-postgres-password"

uv run adk web --session_service_uri "postgresql+asyncpg://postgres:$DB_PASSWORD@127.0.0.1:5432/agent_db"
```

```bash
# macOS/Linux
export DB_PASSWORD='your-postgres-password'

uv run adk web --session_service_uri "postgresql+asyncpg://postgres:${DB_PASSWORD}@127.0.0.1:5432/agent_db"
```

What to know about this mode:

- **No agent code changes are needed.** `agent.py` already writes to `tool_context.state`. ADK swaps the storage backend based on the URI alone.
- **ADK creates the tables automatically** the first time a session is used: `sessions`, `events`, `app_states` and `user_states`, plus a small `adk_internal_metadata` table that records the schema version. You do not need to run any migration or `CREATE TABLE`.
- The startup log prints the URI with the password redacted.

### How the agent's state maps to tables

| State key in `agent.py` | Scope | Stored in |
|---|---|---|
| `current_order` | **Session**: only this conversation | `sessions.state` |
| `user:dietary_preferences` | **User**: every session for this user | `user_states.state` (saved **without** the `user:` prefix, as `dietary_preferences`) |
| `app:*` (unused here) | App-wide | `app_states.state` |

---

## Step 5: Manual verification and pgAdmin queries

Keep the PostgreSQL-backed server from Step 4 running and open <http://127.0.0.1:8000>.

### 5a. Session A → Session B → full restart

1. **Session A** (default user `user`):
   - *"Hi, I'm vegan."* The agent calls `set_dietary_preference`.
   - *"What do you recommend?"* It suggests only vegan-tagged items.
   - *"I'll take a cold brew and banana bread."* The agent calls `place_order`, which sets `current_order`.
   - *"What's my order?"* It returns cold brew + banana bread, $7.50.
2. **Session B**: click **+ New Session** in the Dev UI.
   - *"What's my current order?"* → **No order yet.** `current_order` is session-scoped.
   - *"What are my dietary preferences?"* → **vegan.** `user:dietary_preferences` is user-scoped.
3. **Full server restart**: press `Ctrl+C` and run the same `uv run adk web --session_service_uri ...` command again.
   - Open the **Sessions** tab. Session A and Session B are still listed, and Session A still shows its order.
   - Start a new session and ask about preferences. **vegan** is still remembered.

Compare this with Step 3, where deleting `.adk` or using `memory://` lost everything.

### 5b. Multi-user isolation with `?userId=`

The Dev UI reads the user from the URL. Open:

```text
http://127.0.0.1:8000/dev-ui/?app=cafe_concierge&userId=alice
```

- Ask *"What are my dietary preferences?"* → none saved. Alice cannot see the default `user`'s "vegan".
- Say *"I'm lactose intolerant."* This is saved for `alice` only.
- Switch back to `...&userId=user`. That user still has only `vegan`.

### 5c. SQL queries for pgAdmin

In pgAdmin, open **agent_db → Tools → Query Tool**. The JSON columns are `JSONB` on PostgreSQL, so you can use `->` / `->>` directly.

```sql
-- 1. All sessions, newest first, with session-scoped state (current_order)
SELECT app_name,
       user_id,
       id                        AS session_id,
       state -> 'current_order'  AS current_order,
       create_time,
       update_time
FROM public.sessions
ORDER BY update_time DESC;
```

```sql
-- 2. User-scoped state (note: key is stored without the "user:" prefix)
SELECT app_name,
       user_id,
       state -> 'dietary_preferences' AS dietary_preferences,
       update_time
FROM public.user_states
ORDER BY user_id;
```

```sql
-- 3. Latest events (conversation history) with any state changes they made
SELECT session_id,
       user_id,
       timestamp,
       event_data ->> 'author'                    AS author,
       event_data -> 'content' -> 'parts'         AS parts,
       event_data -> 'actions' -> 'state_delta'   AS state_delta
FROM public.events
ORDER BY timestamp DESC
LIMIT 25;
```

```sql
-- 4. Events per session (quick sanity check)
SELECT user_id, session_id, COUNT(*) AS events
FROM public.events
GROUP BY user_id, session_id
ORDER BY user_id;
```

```sql
-- 5. Tables ADK created
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

**Optional: reset the demo data.** This deletes all stored sessions:

```sql
TRUNCATE public.events, public.sessions, public.user_states, public.app_states;
```

---

## Step 6: Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'greenlet'` | SQLAlchemy's async engine needs `greenlet`. | `uv add greenlet` (then restart `adk web`). |
| `ModuleNotFoundError: No module named 'asyncpg'` | The PostgreSQL async driver is missing. | `uv add asyncpg` |
| `404 NOT_FOUND` for `gemini-3.5-flash` (e.g. in `us-central1`) | The model isn't served in that regional endpoint. | Set `GOOGLE_CLOUD_LOCATION=global` in `cafe_concierge/.env`, **or** change `model=` in `agent.py` to `gemini-2.5-flash`. Then restart the server. |
| `password authentication failed for user "postgres"` | Wrong password, or special characters not encoded. | Re-check the password and URL-encode it (Step 1c). Test with `psql` first. |
| `database "agent_db" does not exist` | Step 1a was skipped. | Create the database (Step 1a). |
| `Connection refused` / `[WinError 1225]` on port 5432 | PostgreSQL isn't running. | Windows: start the `postgresql-x64-<version>` service in **services.msc**. macOS: `brew services start postgresql`. Linux: `sudo systemctl start postgresql`. |
| Agent missing from the app dropdown | `adk web` was started from the wrong folder. | Run it from the project root, the parent of `cafe_concierge/`. |
| `DefaultCredentialsError` / `403 PERMISSION_DENIED` (Vertex AI) | No ADC login, wrong project, or the Vertex AI API is disabled. | `gcloud auth application-default login`, check `GOOGLE_CLOUD_PROJECT`, and enable the Vertex AI API. |
| `$DB_PASSWORD` shows up empty in the URI | The variable was set in a different terminal. | Set it again in the same terminal session that runs `uv run adk web`. |
