# OfficeEvals MCP server

Compare local and cloud AI models on real office jobs. Filter rankings by hardware class and trust level, view test sets and results, or upload your own. Free, and nobody can pay for a rank.

OfficeEvals (officeevals.com) is an open website testing AI models on real office jobs: customer emails, document questions, small coding tasks, invoices, search terms, supplier quotes, and product texts. Leaderboards show local (on your own hardware) and cloud models side by side, with hardware class and trust level: OfficeEvals lab, reproduced by others, or self-reported. Anyone can upload. Nobody can pay for a rank. Free, no tracking cookies, operated from Switzerland.

Ask which model does your office job best or which local model fits your hardware for invoices. Of 8 tools, 7 only read: list jobs with top checked local and cloud models, filter a ranking (local or cloud, hardware class, trust level), search models or test sets, get versions and checksums, view a result spec sheet and score, and read test text files. One tool uploads a new result (self-reported, same checks as the website) and never changes or deletes anything.

Leaderboards, test sets, models, and results need no account. When you read a test file or upload a result, OfficeEvals asks you to sign in with a free account (Hugging Face, GitHub, or Google). You see what the app may do before allowing it. Uploading is a checkbox you can turn off. Test files also need agreeing once to that test set version in the browser. Use https://officeevals.com/mcp.

Address: `https://officeevals.com/mcp`

## Set it up

Full guide for every app: https://officeevals.com/docs/mcp

**Claude Code**

```
claude mcp add --transport http officeevals https://officeevals.com/mcp
```

This repository also has a `.mcp.json` file for Claude Code projects.

**Codex**

```
codex mcp add officeevals --url https://officeevals.com/mcp
```

**Gemini CLI**

```
gemini extensions install https://github.com/kevintheo-ai/officeevals-mcp
```

Cursor, Grok Build, and other apps that support the Agent Plugins standard can use `plugin.json` and `mcp.json` from this repository.

For the Claude app, ChatGPT, and other apps, the setup guide at https://officeevals.com/docs/mcp has the steps for each app.

## Tools

| Tool | What it does | Needs |
|---|---|---|
| `list_jobs` | The office jobs with the best checked local and cloud model of each | nothing |
| `get_leaderboard` | The ranking of one job, filtered by local or cloud, hardware class and trust level | nothing |
| `search_test_sets` | Find test sets by job and words, newest, most liked or most downloaded first | nothing |
| `get_test_set` | One test set: versions, files with checksums, canary string | nothing |
| `search_models` | Find models with results | nothing |
| `get_result` | One result with its spec sheet, score and result file | nothing |
| `read_test_file` | Read a text file of a test set version, up to 256 KB | Sign-in or key, and your agreement to that version in the browser |
| `upload_result` | Upload a result (Every Eval Ever 0.3.0 JSON); it starts as self-reported | Sign-in with upload allowed, or a key that may upload |

## Limits

| | |
|---|---|
| Requests | 120 per minute per connection, 120 per minute per account |
| Result uploads | 5 per minute, 20 per day in total (browser, API and apps together) |
| Checks | The same checks as the upload page |

Uploaders write model names, titles, and test files; the tools mark them as data. Setup guide: https://officeevals.com/docs/mcp

Privacy: https://officeevals.com/privacy · Terms: https://officeevals.com/terms

This repository only holds setup files; the server runs at officeevals.com, and the files are under the MIT License.
