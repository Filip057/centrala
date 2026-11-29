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

## Pluginy Claude Code
| Plugin | Proč | Instalace |
|---|---|---|
| `obsidian@obsidian-skills` (kepano, CEO Obsidianu) | syntaxe Obsidianu, hlavně Bases | `/plugin marketplace add kepano/obsidian-skills` → `/plugin install obsidian@obsidian-skills` |

Bezpečnostní kontrola SkillSpectorem 2026-11-28: riziko 14/100 (nízké), žádné spustitelné skripty.
