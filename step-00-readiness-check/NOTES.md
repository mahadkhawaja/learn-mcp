# Step 00: Readiness Check — Notes

Checked on 2026-12-11 in the **Code** tab of Claude Desktop, working in my local clone (`C:\Users\sdc\OneDrive\Documents\GitHub\learn-mcp`). The checks are the seven in this step's [README](README.md#the-seven-checks).

**Key:** ✅ tested and passed · ❌ tested and failed · ⏳ pending or incomplete (needs me, or an account or app Claude can't see) · 🧪 simulation, not the real code · 📖 explanation only, not a test

## Tool versions

| Tool | Command | Exact output | Result |
| --- | --- | --- | --- |
| Node.js | `node --version` | `v24.24.0` | ✅ Node 24 LTS, at or above the 24.22.1 minimum |
| npm | `npm --version` | `11.21.3` | ✅ |
| Git | `git --version` | `git version 2.56.1.windows.2` | ✅ |
| Cloudflare CLI | `Get-Command cf` | `The term 'cf' is not recognized as the name of a cmdlet, function, script file, or operable program.` | ⏳ **Incomplete.** `cf` isn't installed globally. That's expected: from Step 01 it is installed with each step's packages. `npx cf --version` was **not** run, because at the repo root npx would download a package, and I chose not to download or install anything today. |

## The seven checks

| Check | Passed? | What I read |
| --- | --- | --- |
| 1. Git and GitHub | ⏳ Partly. ✅ My fork and clone are set up correctly, and GitHub Desktop is installed. ⏳ Reading the diff, committing, tagging and pushing in GitHub Desktop are still to do. | Nothing yet |
| 2. The terminal | ⏳ Partly. ✅ `node`, `npm` and `git` printed versions, and the environment-variable exercise behaved as expected. ⏳ The Cloudflare CLI check (`npx cf --version`) is incomplete. | Nothing yet |
| 3. Reading TypeScript | ⏳ Partly. 🧪 A handwritten simulation of `checkStock` gave the expected results. ⏳ The actual Zod version was **not** tested. ✅ My own answers to the three questions are recorded below. | Nothing yet |
| 4. HTTP, JSON and APIs | ✅ Got 200, `application/json` and `main` as expected, plus a real 404. | Nothing yet |
| 5. SQL basics | ✅ The real query ran on a real SQLite database and gave the expected result. ✅ My own answer is recorded below. | Nothing yet |
| 6. Keeping secrets safe | ✅ Found the `.gitignore` lines and confirmed protection of secret files. ✅ My own answers are recorded below. | Nothing yet |
| 7. Working with Claude | ⏳ Partly. ✅ Permissions, the skill and "no commits by Claude" are confirmed. ⏳ The Claude project, its fork link and its instructions aren't verified. | Nothing yet |

## Evidence

### 1. Git and GitHub

- `git remote -v`:

  ```text
  origin    https://github.com/mahadkhawaja/learn-mcp.git (fetch)
  origin    https://github.com/mahadkhawaja/learn-mcp.git (push)
  upstream  https://github.com/panaversity/learn-mcp.git (fetch)
  upstream  https://github.com/panaversity/learn-mcp.git (push)
  ```

  ✅ `origin` is my fork and `upstream` is the bootcamp repo, so the fork and clone are set up correctly.
- `git branch --show-current` → `main`. `git status` → `On branch main / Your branch is up to date with 'origin/main'. / nothing to commit, working tree clean` (before this file was created).
- ✅ GitHub Desktop is installed (confirmed by me).
- ⏳ Not verified: that GitHub Desktop is signed in to my account, and that the fork is visible on GitHub.
- ⏳ Pending, for me to do in GitHub Desktop: review the diff of `NOTES.md`, commit it, tag the commit `step-00-done`, and push.

### 2. The terminal

Set and read back in one PowerShell process (PID 13780):

```text
PS> $env:STOCKROOM_ENV = "dev"; echo $env:STOCKROOM_ENV
dev
```

Read again in a **new** PowerShell process (PID 5460):

```text
PS> "[" + $env:STOCKROOM_ENV + "]"
[]
```

📖 **Why it's empty in a new session:** `$env:STOCKROOM_ENV = "dev"` sets the variable only in the memory of that one PowerShell process, and the variable ends when the process does. A new terminal window is a new process. It starts with a fresh copy of the environment from Windows, which never heard of `STOCKROOM_ENV`. (A *child* process started from the first window would have inherited a copy, but a separate new window doesn't.) To make a variable permanent you would save it to your user environment or profile. For secrets the bootcamp uses `.dev.vars` instead.

### 3. Reading TypeScript

🧪 **This is a handwritten simulation, not a test of the actual Zod implementation.** Zod isn't installed and I chose not to install anything, so Claude copied `checkStock` into a `.ts` file in its scratchpad (outside the repo) and ran it with Node 24, which runs `.ts` files directly. Two things differ from the README's code:

| Part | README's code | What actually ran |
| --- | --- | --- |
| Input validation | Zod: `z.object({ sku: z.string().min(1), quantity: z.number().int().positive() })` and `Input.safeParse(raw)` | A handwritten `Input.safeParse` that checks the same three rules by hand (`sku` is a non-empty string, `quantity` is a whole number above 0) |
| Stock service | A real `fetch` to `apiUrl` | A fake `fetch`, so nothing went over the network: SKU `A-1` has 5 on hand, and anything else returns 404 |
| The rest of `checkStock` | As printed in the README | Copied without changes: the `await fetch`, the `res.ok` check and the return values |

So this shows that the function's control flow gives the expected answers. It doesn't prove that Zod itself behaves the same way, for example in its error details or with edge cases such as `NaN` or extra fields.

Output of the simulation:

```text
Q1 quantity 2.5 -> {"ok":false,"message":"sku and a positive whole quantity are required"} (fetch calls: 0)
Q3 unknown SKU (404) -> {"ok":false,"message":"Stock service answered 404"} (fetch calls: 1)
extra: valid, enough stock -> {"ok":true,"message":"5 on hand"} (fetch calls: 1)
```

📖 Q1 fails validation, so `fetch` is never called (0 calls). Q2: `fetch` returns a promise, and `await` waits for the response before the next line reads it. Q3: `res.ok` is false for any status outside 200 to 299, so a 404 returns the error message.

⏳ **Pending:** run the README's exact code with the real Zod package. That needs `zod` installed, which happens from Step 01 when a step installs its packages.

### 4. HTTP, JSON and APIs

`curl.exe -i -s https://api.github.com/repos/panaversity/learn-mcp`:

- Status line: `HTTP/1.1 200 OK`
- Header: `Content-Type: application/json; charset=utf-8`
- Body: `"default_branch": "main"`

`curl.exe -i -s https://api.github.com/repos/panaversity/no-such-repo-readiness-probe`:

- Status line: `HTTP/1.1 404 Not Found`
- Body: `"message": "Not Found"`

📖 An `Authorization: Bearer <token>` header carries a token that proves who is calling. These requests didn't send one, because public repo data needs none. Unauthenticated calls are rate-limited (`X-RateLimit-Limit: 60` per hour).

### 5. SQL basics

Ran the README's exact query, unchanged, on an in-memory SQLite database (`node:sqlite`, built into Node 24). Nothing was written to disk.

```text
[{"name":"Karachi Foods","sales":500}]
```

📖 `WHERE o.total > 100` removes order 12 (total 50) *before* `GROUP BY`, so Lahore Traders has no rows left. `customers.id` is a primary key, and `orders.customer_id` is a foreign key pointing at it.

### 6. Keeping secrets safe

- The root `.gitignore` keeps secrets out of git in lines 12 to 17: `.dev.vars`, `.dev.vars.*`, `!.dev.vars.example`, `.env`, `.env.*` and `!.env.example`. Line 23 adds `hyperdrive.json`.
- My Claude Code settings (`.claude/settings.local.json`) also stop Claude from reading `.dev.vars`, `.env` and `hyperdrive.json`. They also stop it from running `cf workers secrets`. Both were tested in this session and blocked. That file is kept out of git by `.git/info/exclude`, which applies only to my machine.
- 📖 A Worker reads `NEON_URL` locally from `.dev.vars`. In production it reads a secret set with `cf workers secrets update NEON_URL`, which I run in my own terminal. If a real key is pushed to a public fork, **rotate it first**: create a new key and revoke the old one. Removing it from git history comes after.

### 7. Working with Claude

- ✅ **Permissions match my settings** (tested in this session). Commit, push, tag, secret commands, reading secret files and editing the settings file were all **denied**. `git status` was **allowed**. `npm run deploy` (at the repo root, where there is no `package.json`) **showed an approval prompt**, as I confirmed. Nothing was deployed: npm stopped with `ENOENT` because there is no `package.json` there.
- ✅ **Skill used:** `build-mcp-server` (vendored in `.claude/skills/`). Asked which deployment model fits a server that Claude and ChatGPT reach over the internet, it answered **a remote server over streamable HTTP**, without editing any files. Where the skill and a step disagree, I follow the step.
- ✅ **No commits by Claude:** Claude made no commits during this Step 00 work. My settings deny `git commit`, `git tag` and `git push`, and the one commit-shaped command Claude ran was the `git commit --dry-run` permission probe, which was blocked. `HEAD` is still `923eb7d`, the commit I started this work on, and `NOTES.md` is still untracked, waiting for me to commit it.
- ✅ **Plan before action:** Claude showed a task list before running commands, and asked me before running any command not on my allow list.
- ⏳ **Not verified:** that a Claude project exists with my local folder, my GitHub fork, and instructions saying "never commit or push". This session ran in the Code tab of Claude Desktop, which the README allows as a fallback. The repo's `CLAUDE.md`/`AGENTS.md` loaded and say Claude never commits or pushes. Also not verified: whether the `mcp-server-dev` plugin is installed in my Claude account.

## My answers

These are my answers to the README's questions. The 📖 notes above are Claude's explanations, not my answers.

**Check 3. Reading TypeScript**

1. What does `checkStock({ sku: "A-1", quantity: 2.5 }, url)` return, and why?

   Quantity 2.5 fails validation because it is not a whole number.

2. Why is there an `await` before `fetch`?

   `await` waits for the asynchronous fetch request to finish before using its response.

3. What does it return if the stock service answers 404?

   A 404 response returns "Stock service answered 404" because `res.ok` is false.

**Check 5. SQL basics**

1. What does the query return?

   The query returns Karachi Foods with sales of 500. Orders of 100 or less are excluded before grouping.

**Check 6. Keeping secrets safe**

1. A Worker reads `NEON_URL` locally from which file, and in production from which command?

   Locally, `NEON_URL` comes from `.dev.vars`. In production, it is configured using the Cloudflare secret command `cf workers secrets update NEON_URL`.

2. You pushed a real key to your public fork an hour ago. What do you do first?

   Rotate the exposed key immediately: create a replacement and revoke the old key. Then clean up the exposed Git history.

## Still to do

1. ⏳ **Cloudflare CLI (incomplete):** run `npx cf --version` once from a step folder after Step 01 installs `cf`.
2. ⏳ **Real Zod test:** run the README's exact `checkStock` with the real `zod` package once a step has it installed.
3. ⏳ **Claude project:** confirm or set up the project with my local folder, my GitHub fork, "never commit or push" instructions and the `mcp-server-dev` plugin.
4. ⏳ **GitHub Desktop:** read this diff, commit `step-00: readiness check` to `main`, tag `step-00-done`, **Push origin**, then find the commit and tag on my fork's GitHub page.

## Reflection

- **Learned:** How Git, environment variables, APIs, SQL, TypeScript and secret protection fit into an MCP project.
- **Hard, and how I got past it:** Configuring Claude Code permissions and protecting important operations.
- **Next on my own (and where I will learn it):** Learn to build and test a remote MCP server using the repository's steps and documentation.
