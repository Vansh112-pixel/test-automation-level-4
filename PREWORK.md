# Level 4 — Pre-Work (do this BEFORE the session)

You'll be calling real LLMs, so the only slow part is creating accounts and
getting API keys. Do that now so the session is about *agents*, not signup forms.

## 1. Python (via uv)

This project needs **Python 3.11 or 3.12**. The pinned LangChain packages
don't have reliable wheels for newer Pythons (3.13+). There, `pip` tries to
compile them from source and usually fails.

**Already have a newer Python? Keep it.** Use [uv](https://docs.astral.sh/uv/).
It downloads its own Python 3.12 just for this project's virtual environment and
leaves your system Python alone.

Install uv (one-time):

```bash
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Close and reopen your terminal, then verify: `uv --version`.

> You don't need to install Python 3.12 separately. `uv venv --python 3.12` in
> step 3 downloads it automatically if it's missing.

## 2. Get three API keys (free tiers are fine)

## 3. Create venv + install

```bash
cd "Level 4 - Agentic Research"
uv venv --python 3.12                    # creates .venv with Python 3.12
.venv\Scripts\activate                   # Windows
# source .venv/bin/activate              # macOS/Linux
uv pip install -r requirements.txt -e .
```

Verify inside the activated venv: `python --version` should print `Python 3.12.x`.
It doesn't matter what your system Python is.

The `-e .` installs this project's own package (`src/openradix_agents`) in
editable mode. That's what lets `python -m openradix_agents` run from the project
root. Don't skip it.

From here on, **always activate `.venv` first**. Every command below is plain
`python` / `pytest`, the same whether you used uv or the fallback.

<details>
<summary><b>Fallback: without uv</b> (only if your system Python is already 3.11 or 3.12)</summary>

```bash
cd "Level 4 - Agentic Research"
python --version                          # must be 3.11.x or 3.12.x
python -m venv .venv                      # Windows with several Pythons: py -3.12 -m venv .venv
.venv\Scripts\activate                    # Windows
# source .venv/bin/activate               # macOS/Linux
pip install -r requirements.txt -e .
```

If the install fails with `requires a different Python` or tries to build
packages from source, your venv is on the wrong Python. Delete `.venv` and use
the uv path above.
</details>

## 4. Configure keys

```bash
copy .env.example .env        # Windows  (cp on macOS/Linux)
```

Open `.env` and paste your three keys. Leave the model ids as-is for now.

## 5. Smoke-test (offline parts)

```bash
pytest src/openradix_agents/test_parsing_unit.py -q
python -m openradix_agents --help
```

Both should succeed even before your keys work.

## 6. Verify your keys work

Run the built-in health check — it pings all three providers and reports each one:

```bash
python -m openradix_agents doctor
```

You want three `[ OK ]` lines. If you see `[FAIL]` or `[MISS]`, the report names the
key and the exact error, so you can fix `.env` and run it again.

> **Tip:** if you edited a key in `.env` but still get a `401`, a leftover OS
> environment variable was probably shadowing the file. The code loads `.env` with
> `override=True` so the file wins, and `doctor` shows a masked preview of the key it
> actually used — handy for spotting a stale value.
>
> **Gemini quota (`429`)?** That's a quota limit, not a bad key. Swap it for a second
> OpenRouter model by adding `RESEARCH_PROVIDERS=openrouter,groq,openrouter-alt` to
> `.env`, then re-run `doctor`.

> No database is needed for Level 4. Persisting to Supabase happens in Level 5.
