# solo-creator-claude-skills

Two Claude Skills for people who write their own marketing copy and keep getting output that sounds like everyone else's.

Plain-text instruction files. No API key, no dependency, no framework. Read them, edit them, use them.

```
skills/
  prompt-improver/      diagnose a weak prompt, rewrite it so it works twice
  social-repurposer/    one asset → platform-native posts (X, Threads, LinkedIn, IG, email)
```

---

## Why these two

A Skill is a file that changes how the model behaves for one job, every time, so you stop re-explaining the job in every chat. These are the two jobs that repeat most often in a one-person business:

**`prompt-improver`** — for when output disappoints. Most bad outputs are a prompt missing a constraint, not a model missing the point. This one names the failure type (no role, no context, vague task, no output format, too many tasks at once, unstated standard of quality) and rewrites the prompt with role, context, task, constraints, output format, and guards against the two most likely failures.

**`social-repurposer`** — for after you publish. It pulls the atoms out of an article, video, or newsletter, maps each atom to the platforms it actually suits, and writes native versions — plus an honest list of which atom does *not* belong on which platform and why.

Both are opinionated in one direction: they refuse to invent claims, and they'll tell you when a request is the wrong request.

---

## Install

### Claude Code

```bash
git clone https://github.com/muguenelle-sys/solo-creator-claude-skills.git
cp -r solo-creator-claude-skills/skills/* ~/.claude/skills/
```

Project-scoped instead of global: copy into `.claude/skills/` inside the repo you're working in.

Then call it by name in a new session:

```
Use social-repurposer on this article: <paste>
```

### Claude apps (web, desktop, mobile)

Settings → Capabilities → Skills → add the `skills/<name>/` folder. If your client has no Skills setting, open the `SKILL.md`, copy everything below the `---` header into Project instructions, and name the Project after the Skill. Same effect, one more click.

### ChatGPT, Gemini, Grok, local models

Paste the body of `SKILL.md` (everything below the `---`) as a system prompt, custom GPT instruction, or the first message of a chat. Nothing here depends on a vendor. Details per client: [`INSTALL.md`](INSTALL.md).

---

## What the output looks like

`prompt-improver` returns a diagnosis, one copyable prompt, a change list, the two most likely remaining failures with the line that guards each, and two test inputs — one normal, one messy enough that the prompt should ask questions instead of guessing.

`social-repurposer` returns the atoms, one post per platform with its character count and a standalone hook, and a "don't post this" section. Example of both: [`examples/before-after.md`](examples/before-after.md).

---

## Design rules these files follow

1. **One task per file.** If a job needs a chain, the file returns a chain instead of one overloaded prompt.
2. **Every prompt states what to do when information is missing.** `[NEED: ...]` instead of an invented fact. Not optional.
3. **Constraints are checkable.** "Under 120 words", not "concise".
4. **No role theater.** No "you are a world-class expert". The task carries the work.
5. **No "be creative".** Name the constraint that produces it — a specific audience, a banned cliché, a forced format.
6. **Honest negatives.** Both Skills are required to tell you what doesn't work, not just what does.

---

## Editing

These are meant to be edited. If `social-repurposer` keeps producing LinkedIn posts you'd never write, open the file, find the LinkedIn row, change the rule. That's the point of a Skill being a text file you own.

If you change something that would help other people using it, PRs are welcome. Keep the format: `name` and `description` in the front matter, one job, no vendor-specific syntax.

---

## License

MIT — see [`LICENSE`](LICENSE). Use them commercially, fork them, ship them inside your own product. Attribution is not required.

---

## If you want the rest

These two Skills are the free slice. The full **Solo Creator AI Toolkit** has 120 prompts across 10 categories, 10 Skills, 6 end-to-end workflows, and 4 fill-in templates:

- Free starter pack (15 prompts + these 2 Skills, $0+): https://muguenelle.gumroad.com/l/solo-creator-ai-starter-pack
- Full toolkit (120 prompts + 10 Skills, $29): https://muguenelle.gumroad.com/l/solo-creator-ai-toolkit

Nothing in this repo is gated, and nothing here needs the paid pack to be useful.
