### working directory
The dev development path at /Users/goten/Github/Dev/hermes-agent
The live running version is at /Users/openclaw/.hermes

### Running user
It's running under user openclaw, but our main development is running under goten

### commit files
We only commit a very hand pick files into local repo, check .gitignore for details

### What files we mostly work on --> local-patches
WE make patches for Whatsapp and Signal so that it works with more functions, check .md files inside /Users/openclaw/.hermes/local-patches

### Working on the live version
The openclaw account is isolated (nothing else important runs there), so work on the live install without asking first.
Run commands as openclaw with `sudo -n -u openclaw -H <cmd>` (passwordless, allowed in `.claude/settings.local.json`), e.g. `sudo -n -u openclaw -H /Users/openclaw/.hermes/hermes-agent/.hermes/bin/hermes gateway restart`.
Write live files as openclaw, or edit them in place, so they stay openclaw-owned: a file goten replaces becomes goten-owned, and the gateway may then fail to read it.
Root steps still go to the user.