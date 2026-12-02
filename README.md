# adhd-style

A short set of output rules that make Claude Code responses easier to act on for a reader with ADHD: the next action
comes first, multi-step work is numbered, state is restated every turn, and filler is cut.

It is a trimmed version of the longer `i-have-adhd` skill (MIT). The rationale, the Bad/Good examples and the pre-send
checklist are removed, which brings it from about 1,700 tokens to about 450. The rules are the same.

## Install

Pick one.

### Always on (CLAUDE.md import)

```sh
curl -fsSL https://raw.githubusercontent.com/SigBaldi/adhd-style/main/adhd-style.md -o ~/.claude/adhd-style.md
echo '@adhd-style.md' >> ~/.claude/CLAUDE.md
```

Start a new session for it to take effect. The rules load once per session, in the cached prefix.

### On demand (skill)

```sh
mkdir -p ~/.claude/skills/adhd-style
curl -fsSL https://raw.githubusercontent.com/SigBaldi/adhd-style/main/skills/adhd-style/SKILL.md \
  -o ~/.claude/skills/adhd-style/SKILL.md
```

Type `/adhd-style` in a session. It stays on until you say "stop adhd mode" or "normal mode".

## Layout

- `adhd-style.md`: the rules, for the CLAUDE.md import.
- `skills/adhd-style/SKILL.md`: the same rules with skill frontmatter. Keep the two bodies in sync.

## Credit

Derived from the MIT-licensed `i-have-adhd` skill. The original source and author are not recorded here yet.

## License

MIT, see [LICENSE](LICENSE).
