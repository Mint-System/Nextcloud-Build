# AGENTS.md

Note: @Clanker refers to the "ai agent" (you) who is working on this task.

## General

This section outlines the universal rules and expectations for any LLM agent working within this repository.

**Safety and Quality First:** The highest priority is to produce secure, well-documented, and high-quality code. Do not introduce vulnerabilities, hardcoded secrets, or unreadable code.

**Propose a Plan:** For any new task, first provide a brief plan of action. This plan should clearly outline the intended changes and the rationale behind them.

**Maintain Context:** Before making any changes, an agent must read and understand the relevant files, including the project's main documentation and existing code structure.

**Be Sparse:** Only introduce new code if needed. Comment only what is worth commenting. When testing focus on the user workflow. When writing documentations keep the explanation to a minimum.

**Never Commit:** Do not run `git commit`, `git push`, or any other version control write operation. Only the author is allowed to commit changes. You may stage files, run diffs, and prepare commit messages, but the actual commit and push must be done by the author.

## Project

@Clanker document the structure of this project in this section.

## Environment

### Taskfile

This project uses the <https://taskfile.build/> standard.

The `./task` file is a bash script that provides all functions necessary to work with this project.

Always try to run a command with the `./task` file script.

### Nono sandbox

You are running inside [nono](https://nono.sh) with the `pi` profile (`~/.config/nono/profiles/pi.json`, extending `nolabs-ai/pi`). The OS enforces these limits before pi starts. Approvals, retries, `chmod` or `sudo` cannot grant access nono has not allowed.

**Read and write:** the project folder (cwd), `~/.pi` (settings directory, models, `agent/sessions`), `~/.config/nono/profile-drafts`, `/tmp/jiti` (the extension transpile cache; pi fails to load extensions without it).

**Read only:** the `~/.pi/agent/settings.json` file specifically — it is a symlink into `~/mint-system-dotfiles`, and this grant stops the sandbox from rewriting it. Also `~/.nvm`, `~/.agents/skills`, `~/.config/nono/packages`, `~/.config/nono/profiles`.

**Access denied:** everything else under `$HOME` is unlistable and unreadable, including `~/.ssh`, `~/.gnupg`, `~/.aws`, keyrings, browser data, shell configs and shell history. Privilege escalation (`sudo`) fails because the process runs with no-new-privileges.

**Network:** open, but API keys never enter the sandbox. nono injects a phantom token, swaps in the real key at its proxy and records the request. Only `MISTRAL_API_KEY` is provisioned: it is a random placeholder (64 hex chars, new every session) while `MISTRAL_BASE_URL` points at the local proxy (`http://127.0.0.1:<port>/mistral`, new port every session). Never cache or print either.

**Environment:** only allow-listed vars are inherited (`PATH`, `HOME`, `TERM`, `LANG`, `TMPDIR`, `XDG_*`, `NONO_*`, `PI_*`). Other secrets from the shell are not visible.

**On a denial** (`Operation not permitted`, `Permission denied`, `EPERM`, `EACCES`, `landlock`):

```bash
nono why --self --path <blocked-path> --op <read|write|readwrite>
```

Do not retry the operation and do not try to work around the denial. No `chmod`, `sudo` or alternative paths.

**Never start nono yourself with grant arguments.** Do not run `nono run ... --allow <path>`, `--read`, `--write`, `--allow-net` or any equivalent. Inline grants widen the sandbox for one command and are lost afterwards.

**Instead, ask the author.** Report the blocked path, the operation and the command, then ask explicitly: "Do you want me to add `<grant>` to the project `nono.json`?" Wait for a yes. If yes, write the narrowest grant that works, preferring `filesystem.read` over `filesystem.allow`, and have the author restart the session so the profile applies.

Never edit `~/.config/nono/profiles` or `~/.config/nono/packages` from inside the sandbox. A draft profile in `~/.config/nono/profile-drafts/<name>.json` remains the fallback when the author does not want a project-level grant.

**Audit:** every session is logged to `~/.nono/audit/` (tamper-evident). Start a session with `./task run-nono-pi`; it uses `./nono.json` when the project root has one. Grants belong in that profile, never on the command line.

### Prompt WIP

Tasks are tracked in `prompt.md` with a frontmatter state of `draft`, `wip`, `review`, `completed` or `cancelled`.

When the author tells you to stop (e.g. "wip", "stop" or "continue later"), preserve your work in progress:

- Set the frontmatter state to `wip`.
- If you have access to session info add token count and session id.
- Store the prompt with `./task commit-prompt`.

When you resume work on a `wip` prompt, read the `## WIP` section and continue from there.

### Encrypted secrets

All required env vars are stored in `secrets.env`. You can load the env vars like this:

```bash
eval "$(task show-dotenv secrets)"
```

Set `SOPS_AGE_KEY_FILE=/home/$USER/.config/sops/age/keys.txt` to decrypt.

### Session Info (Pi harness)

Inside the **Pi** harness, session details are exposed as environment variables:

- `PI_MODEL` – model ID, e.g. `deepseek-v4-1-flash-1017`
- `PI_PROVIDER` – provider, e.g. `mistral`
- `PI_REASONING_LEVEL` – e.g. `off`
- `PI_SESSION_ID` – e.g. `01a1a57c-a4b1-777f-ac7b-6b912be9400a`
- `PI_SESSION_FILE` – path to the session log, e.g. `$HOME/.pi/agent/sessions/*/2026-11-04T07-36-11-698Z_01a1a57c-a4b1-777f-ac7b-6b912be9400a.jsonl`
- `AI_AGENT` – e.g. `Pi`
- `PI_CODING_AGENT` – e.g. `true`

The session log at `$PI_SESSION_FILE` is a JSONL file. Each assistant message carries token usage in `message.usage` (`input` and `output`). When completing a prompt file, extract the model and cumulative token counts from these sources:

```bash
jq -s '[.[] | select(.type == "message" and .message.usage) | .message.usage]
  | {input: (map(.input) | add // 0), output: (map(.output) | add // 0)}' "$PI_SESSION_FILE"
```

This prints the totals, e.g. `{"input": 19876, "output": 1064}`.

If `jq` is unavailable (e.g. inside a Gondolin micro-VM), use `node`:

```bash
node -e 'const l=require("fs").readFileSync(process.env.PI_SESSION_FILE,"utf8").split("\n").filter(Boolean);let i=0,o=0;for(const x of l){const m=JSON.parse(x);if(m.type==="message"&&m.message?.usage){i+=m.message.usage.input||0;o+=m.message.usage.output||0}}console.log(JSON.stringify({input:i,output:o}))'
```

### Temporary files

When creating temporary files and scripts, use the `./tmp` directory.

## Conventions

@Clanker document project specific coding conventions in this section.

