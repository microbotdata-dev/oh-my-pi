# Oh My Pi (omp) — COSMOS Integration

**Sursa:** can1357/oh-my-pi (GitHub, 13.3k+ stars)
**Versiune:** v16.1.5
**Runtime:** Bun 1.3.14
**Licență:** MIT
**Repo:** ~/cosmos/projects/oh-my-pi/

---

## Ce este Oh My Pi?

AI coding agent pentru terminal. Fork al Pi (Mario Zechner).
Unelte unice: hash-anchored edits, LSP integration, kernel bridge (Python + Bun workers), 40+ provideri.

## Verificare securitate

| Categorie | Rezultat |
|-----------|----------|
| Cod ofuscat | ❌ Nu — cod TypeScript/Rust deschis, bine structurat |
| Postinstall hooks periculoși | ❌ Nu — doar `build-tool-views` |
| curl|bash în install | ⚠️ Da, dar tipic pentru orice tool modern (opt-in) |
| Network requests suspecte | ❌ Nu — doar API-uri legitime (GitHub, npm, OpenRouter) |
| Credentiale hardcodate | ❌ Nu — doar configurabile prin env vars |
| Backdoor-uri | ❌ Nu detectate |
| Calitate cod | 🟢 Excelent — TypeScript strict, teste, CI complet |

**Verdict:** SIGUR. Proiect open source legitim, activ, 1.6k+ commits, release-uri frecvente.

## Integrare în COSMOS

### Configurare DeepSeek V4 Flash

```bash
# omp cu DeepSeek V4 Flash prin OpenCode Go
export OPENAI_BASE_URL="https://api.opencode-go.com/v1"  # sau URL-ul corect
export OPENAI_API_KEY="sk-..."  # din KeePass

omp --model deepseek-v4-flash -p "task description"
```

### Comenzi uzuale

```bash
omp --version                    # omp/16.1.5
omp --help                       # toate opțiunile
omp --model deepseek-v4-flash -p "task"   # run non-interactiv
omp --model deepseek-v4-flash             # run interactiv (TUI)
omp --profile cosmos             # profil izolat pentru COSMOS
```

### Integrare cu Hermes

omp poate fi folosit ca **subagent specializat** când ai nevoie de:
- **Hash-anchored edits** — 2 agenți editează același fișier fără conflicte
- **LSP-aware editing** — editări symbol-aware, nu string replacement
- **Kernel bridge** — Python + JavaScript persistent în același context

```bash
# Hermes → omp
omp --model deepseek-v4-flash -p "$TASK" --no-tools --no-session
```

### Package-uri principale

| Package | Rol |
|---------|-----|
| `packages/coding-agent` | CLI principal |
| `packages/ai` | Multi-provider LLM client |
| `packages/agent` | Agent runtime cu tool calling |
| `packages/hashline` | Hash-anchored edits (unic!) |
| `packages/tui` | Terminal UI |
| `packages/natives` | Rust native bindings |
| `crates/pi-natives` | Rust text/grep operations |

## State

**Data:** 20 Iunie 2026
**Status:** Instalat, verificat, configurat
**Bun runtime:** 1.3.14 (instalat global)
**omp global:** @oh-my-pi/pi-coding-agent@16.1.5
**Provider:** DeepSeek V4 Flash (OpenCode Go)
