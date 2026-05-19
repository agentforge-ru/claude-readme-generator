# claude-readme-generator

A Claude Code subagent that **reads a codebase and produces a polished README.md** — with a strict structure, mandatory honesty about limitations, and zero marketing copy.

> If you keep procrastinating writing READMEs because they always end up either "TODO" or marketing-fluff — install this subagent.

## What it does

- Reads your project structure via `Glob` + `Read` (entry points, manifests, LICENSE)
- Infers project name, language, dependencies, entry-point commands from manifests
- Generates a README with 8 mandatory sections in a fixed order
- Includes a **honest "Limitations" section** — refuses to leave it empty
- Refuses to emit marketing copy ("blazing-fast", "revolutionary", etc.)
- Refuses to fake architecture diagrams or made-up benchmarks
- Generates English by default, switches to Russian if codebase has RU comments/locale

## Why it exists

Most README-generators produce one of two failure modes:
1. **Marketing-LLM output** — "🚀 Blazing-fast AI-powered industry-leading toolkit for..."
2. **Empty placeholders** — "TODO: add usage example", "TODO: document configuration"

This subagent has explicit anti-patterns in its system prompt blocking both.

## Output structure (enforced)

```
# project-name
<one-line tagline, 12-18 words>
> optional pull-quote

## What it does          ← bullet list of concrete capabilities
## Installation          ← copy-pasteable commands
## Usage                 ← real example with input → output
## Architecture          ← (optional) ASCII diagram if non-trivial
## Configuration         ← (if applicable) options documented
## Limitations           ← MANDATORY 3+ honest limitations
## License               ← read from LICENSE file
## Author                ← read from git/manifest
```

## Installation

1. Copy `agents/readme-generator.md` into your Claude Code agents directory:
   - macOS/Linux: `~/.claude/agents/`
   - Windows: `C:\Users\<you>\.claude\agents\`

2. Restart Claude Code.

3. Verify:
   ```
   /agents
   ```
   You should see `readme-generator` in the list.

## Usage

In Claude Code, on any project root:

```
readme-generator, write a README for this project
```

Or just describe what you want:

```
Generate a README for the codebase in this folder.
The project is a CLI tool, primary user is technical.
```

The subagent will:
1. Glob the project files
2. Read the manifest (pyproject.toml / package.json / Cargo.toml / etc.)
3. Read entry-point modules and a sample of central files
4. Read existing README if any (to preserve user customizations)
5. Output the new README

## Anti-patterns the subagent refuses

- ❌ Marketing copy ("blazing", "lightning-fast", "revolutionary", "industry-leading", "best-in-class")
- ❌ Empty `Limitations` section
- ❌ Inflated feature lists (3 capabilities turned into 12 by rephrasing)
- ❌ Generic "Contributing" boilerplate copied from a template
- ❌ Fake benchmarks ("10× faster than X")
- ❌ Made-up architecture diagrams (no code-reading = no diagram)
- ❌ Emoji-spam in headings
- ❌ "TODO: add example" placeholders in published output

## Style rules built in

- Past tense for what was built ("Built by X")
- Active voice ("Reads X" not "X is read by")
- Numbers over adjectives ("~10k events/sec on M1" beats "high-performance")
- No corporate "we"
- English by default, Russian if RU comments/locale detected

## Limitations

- **No image generation.** It won't create logos, banners, or social-card images.
- **No real benchmarking.** It won't run your tests or measure performance — it reads what you have.
- **No CI badges.** It won't fabricate CI status — if your README needs a build badge, you add it after.
- **English/Russian only.** It auto-detects between these two locales; other languages get English output.
- **Doesn't replace your judgment.** The user is expected to edit the generated README — this is a strong first draft, not a final.

## License

MIT — see `LICENSE`. Use it, fork it, improve the prompt and send PRs.

## Author

Built by [agentforge_ru](https://github.com/agentforge-ru) — custom Claude Code subagents, MCP servers, and Telegram bots with AI logic.

Need a custom Claude Code subagent for your specific workflow (code review, documentation, refactoring helper, etc.)? [Open an issue](https://github.com/agentforge-ru/claude-readme-generator/issues) or reach via Kwork.
