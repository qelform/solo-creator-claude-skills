# Install notes, per client

A Skill is a text file that changes how the model behaves for one job, every time. Each folder here has one `SKILL.md` with a `name` and a `description` in the front matter — that is the whole format.

Everything below the `---` header is the instruction body. Where a client has no Skill support, the body becomes a system prompt or custom instruction and behaves the same.

---

## Claude Code

```bash
# personal (all projects)
cp -r skills/* ~/.claude/skills/

# or project-scoped
cp -r skills/* .claude/skills/
```

Start a new session and call the Skill by name:

```
Use prompt-improver on this prompt: "write me a landing page headline"
```

## Claude apps (web, desktop, mobile)

1. Settings → Capabilities → Skills
2. Add the folder `skills/social-repurposer` or `skills/prompt-improver`
3. New chat, call it by name

**If there is no Skills setting in your client:** create a Project named after the Skill, paste the body of `SKILL.md` (everything below the `---`) into *Project instructions*, and keep your own context block underneath it. Same behavior, one manual step.

## ChatGPT

**Custom GPT (best):** Create a GPT → paste the Skill body into *Instructions* → add your context block below it → name the GPT after the Skill. One GPT per job.

**Projects:** one Project per job, same instructions.

**Plain chat:** paste the body as the first message, then your request. Works; you just repeat it each session.

## Gemini, Grok, DeepSeek, Mistral, local models (Llama, Qwen)

Paste the body as the first message, then your request. Nothing here is vendor-specific — no tool calls, no file references, no provider syntax.

---

## Which one first

- **`prompt-improver`** — use it the moment output disappoints you. It finds the missing constraint and rewrites the prompt. Highest leverage of the two, because it improves every other prompt you will ever write.
- **`social-repurposer`** — use it after you publish anything. One asset in, platform-native posts out, including a list of what not to post where.

---

## Editing them

Open the file and change the rule you disagree with. If `social-repurposer` keeps writing LinkedIn posts in a register you would never use, edit the LinkedIn row in the platform table — one line, immediate effect. Keep the front matter keys (`name`, `description`) intact if your client reads them.
