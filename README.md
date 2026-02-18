Run:

cd ~/playwright-test
cat > README.md <<'EOF'
# Playwright_testing

Small Playwright + Pytest project used to validate browser automation setup and run basic UI tests.

## What’s inside
- `test_example.py` – sample tests that open Playwright’s site, click links, and assert URLs
- Uses `pytest-playwright` so you get the `page` fixture automatically

## Requirements
- Python 3.10+
- Playwright browsers installed

## Setup
```bash
python3 -m pip install -U pytest pytest-playwright
python3 -m playwright install

Run tests

Run all tests:

pytest


Run headed (shows the browser):

pytest --headed


Run headed with slow motion:

pytest --headed --slowmo 200


Run a single file:

pytest test_example.py

Notes

If pytest is run from your home directory (~), macOS may block access to protected folders. Run tests from the project folder instead.
EOF


Then commit it:

```bash
git add README.md
git commit -m "Add README"
# Playwright_testing
