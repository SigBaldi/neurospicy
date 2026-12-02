<p align="center">
  <img src="assets/logo.png" alt="A brain with a red chili pepper for a cerebellum" width="160" />
</p>
<h1 align="center">NeuroSpicy</h1>
<p align="center">
  <strong>Output rules that make coding-agent replies easy to act on for neurodivergent readers.</strong><br />
  Next action first. Numbered steps. No filler. About 500 tokens.
</p>

## What changes

<table>
<tr>
<td width="50%">

**Before**

> Great question! Let me take a look. Your modal is built from a `div` with custom key listeners and focus
> handling, which can be fragile. One approach would be to use the native `<dialog>` element instead. By the way,
> your CSS could also use some cleanup. Hope this helps! Let me know if you want to dig deeper.

</td>
<td width="50%">

**After**

> Replace the `div` modal with a native `<dialog>`.
>
> 1. Change `<div class="modal">` to `<dialog id="settings">`
> 2. Open it with `settings.showModal()`
> 3. Delete your Escape-key and focus-trap code; the browser handles both
>
> About 10 min. Next: open the page, press Escape, and check the dialog closes.

</td>
</tr>
</table>

## Install

Two ways to use it. Pick per tool.

- **Plugin / skill:** you type a command to switch it on. It stays on for that session.
- **Always on:** the rules load into every session through the tool's instructions file.

### Claude Code

Plugin:

```sh
claude plugin marketplace add SigBaldi/neurospicy
claude plugin install neurospicy@neurospicy
```

Then type `/neurospicy:neurospicy`. To remove it: `claude plugin uninstall neurospicy` then `claude plugin marketplace remove neurospicy`.

Always on:

```sh
curl -fsSL https://raw.githubusercontent.com/SigBaldi/neurospicy/main/neurospicy.md -o ~/.claude/neurospicy.md
printf '\n@neurospicy.md\n' >> ~/.claude/CLAUDE.md
```

### Codex

Plugin:

```sh
codex plugin marketplace add SigBaldi/neurospicy --ref main
codex plugin add neurospicy@neurospicy
```

Then use `$neurospicy`. To remove it: `codex plugin remove neurospicy` then `codex plugin marketplace remove neurospicy`.

Always on:

```sh
mkdir -p ~/.codex
{ echo; curl -fsSL https://raw.githubusercontent.com/SigBaldi/neurospicy/main/neurospicy.md; } >> ~/.codex/AGENTS.md
```

### Any other agent

The rules are one plain Markdown file with no tool-specific syntax. Append
[`neurospicy.md`](neurospicy.md) to whatever instructions file your agent reads:

| Agent | File |
| --- | --- |
| Gemini CLI | `~/.gemini/GEMINI.md` |
| Cursor, Copilot, Devin and others that read `AGENTS.md` | `AGENTS.md` in your project |
| Anything else | its system prompt or custom instructions |

### Turn it off

Say "no spice" or "normal mode". The agent confirms in one line and goes back to its default style.

## Layout

- `neurospicy.md`: the rules, as plain Markdown. This is the source of truth.
- `skills/neurospicy/SKILL.md`: the same rules with skill frontmatter. Keep the two bodies in sync.
- `.claude-plugin/`, `.codex-plugin/`, `.agents/plugins/`: manifests that make the repo installable as a plugin.
- `assets/logo.png`: the logo.

## Credit

Derived from [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) by Ayoub Ghriss (MIT). This version drops the
rationale, the Bad/Good examples and the pre-send checklist (about 1,700 tokens down to about 500), and keeps the rules.
The list rule follows the current upstream wording, which keeps relevant items instead of dropping them.

## License

MIT, see [LICENSE](LICENSE).
