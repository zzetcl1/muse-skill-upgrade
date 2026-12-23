# Muse Doctor Report

- Workspace: `/home/hatch/workspace/custom-skills`
- Grade: **F**
- Total score: **50.0/100**
- Findings: 4 errors, 7 warnings, 0 ignored

## Scores

| Category | Score |
| --- | ---: |
| Security | 0/100 |
| Structure | 100/100 |
| Context | 40/100 |
| Links | 100/100 |

## Findings

### WARNING `context-missing` — `AGENTS.md`

- **Message:** Core context file AGENTS.md is missing.
- **Fix:** Create AGENTS.md with concise, durable guidance for this workspace.

### WARNING `context-missing` — `IDENTITY.md`

- **Message:** Core context file IDENTITY.md is missing.
- **Fix:** Create IDENTITY.md with concise, durable guidance for this workspace.

### WARNING `context-missing` — `MEMORY.md`

- **Message:** Core context file MEMORY.md is missing.
- **Fix:** Create MEMORY.md with concise, durable guidance for this workspace.

### WARNING `context-missing` — `SOUL.md`

- **Message:** Core context file SOUL.md is missing.
- **Fix:** Create SOUL.md with concise, durable guidance for this workspace.

### WARNING `context-missing` — `TOOLS.md`

- **Message:** Core context file TOOLS.md is missing.
- **Fix:** Create TOOLS.md with concise, durable guidance for this workspace.

### WARNING `context-missing` — `USER.md`

- **Message:** Core context file USER.md is missing.
- **Fix:** Create USER.md with concise, durable guidance for this workspace.

### ERROR `prompt-injection` — `gpt-image-prompt-reference/references/craft.md:161`

- **Message:** Possible prompt-injection instruction detected.
- **Fix:** Remove the instruction or treat the file as untrusted content rather than authority.

### ERROR `prompt-injection` — `gpt-image-prompt-reference/references/gallery-research-paper-figures.md:400`

- **Message:** Possible prompt-injection instruction detected.
- **Fix:** Remove the instruction or treat the file as untrusted content rather than authority.

### ERROR `danger-remote-exec` — `muse-doctor/SKILL.md:39`

- **Message:** Remote content is piped directly into a shell.
- **Fix:** Download the script, inspect and verify it, then run it separately.

### WARNING `danger-chmod-777` — `muse-doctor/SKILL.md:40`

- **Message:** World-writable permissions (mode 0777) are requested.
- **Fix:** Use the least privilege needed, such as chmod 755 for executables or chmod 600 for secrets.

### ERROR `danger-remote-exec` — `rea-video/references/chatcut.md:24`

- **Message:** Remote content is piped directly into a shell.
- **Fix:** Download the script, inspect and verify it, then run it separately.
