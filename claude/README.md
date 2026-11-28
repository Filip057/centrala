# Konfigurace Clauda (verzovaná)

| Soubor v repu | Napojení v systému |
|---|---|
| `claude/CLAUDE.md` | symlink `~/.claude/CLAUDE.md` |
| `claude/skills/` | (plán) vlastní skilly → symlinky do `~/.claude/skills/` |
| `claude/agents/` | (plán) vlastní subagenti → symlink `~/.claude/agents` |

## Nový počítač
```bash
git clone <repo> ~/Dokumenty/centrala
ln -s ~/Dokumenty/centrala/claude/CLAUDE.md ~/.claude/CLAUDE.md
# + symlinky skills/agents podle tabulky
```
