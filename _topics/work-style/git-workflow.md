---
audience: personal
scope: universal
topic: work-style
---

# Git workflow — the agent does push & pull

Selina has the agent perform git **`push` and `pull` directly**. She does **not**
use Sourcetree for syncing.

**Why:** the ai-collab carrier specs and `setup-protocol.md` forbid `git push` and
assume Sourcetree (that is *Hannes's* workflow). Selina's setup is different — she
relies on the agent to commit and sync.

**How to apply:**
- After committing in any ai-collab audience repo (or project repo) on Selina's
  machine, `pull` (rebase to stay linear) then `push` — don't leave it for a manual
  Sourcetree step.
- `git rebase`/`merge`/`reset` remain hands-off unless Selina asks; the override is
  specifically about `push`/`pull` syncing.
- This is a personal/universal override of the carrier's "never push" rule, which
  applies to Hannes, not Selina.

## Befehlsform `git -C` (14.12.2026)

In `~/.claude/settings.json` stehen Erlaubnisregeln **nur** für Git in den ai-collab-Repos:
`Bash(git -C /Users/selina/Projekte/ai-collab-edorex:*)`, `…-personal:*`, `…-team-synergies:*`.

**How to apply:** Git-Befehle in diesen Repos immer als **`git -C <Repo-Pfad> <befehl>`** schreiben, einzeln, nie als `cd … && git …` und ohne Heredoc (Commit-Nachricht mit `-m`). Nur diese Form trifft die Regel.

**Why:** Am 14.12.2026 hat die automatische Prüfung im Auto-Modus Commit/Push der Kanton-Aargau-Notizen zweimal blockiert (Push von Kundeninfos auf einen Server = möglicher Abfluss), auch nach einmaliger Freigabe. Selina musste im Terminal selbst committen und pushen und hat danach die Regeln ergänzt.

## Wo die ai-collab-Repos liegen (14.12.2026)

Die drei ai-collab-Repos liegen auf **GitHub, privat** (`noreway/ai-collab-edorex`, `noreway/ai-collab-team-synergies`, `selinaro/ai-collab-personal`), nicht auf dem edorex-GitLab. Selina bestätigt: **Kundeninfos (Preise, Offerten, GL-Einschätzungen) dürfen dort liegen**; Commit und Push ohne Rückfrage.
