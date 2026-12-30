---
type: reference
tags: [howto]commti
---

# Git-huskeliste

Kjør i Git Bash, én kommando om gangen. Du må stå inne i repoet, altså der prompten viser `(main)`.
Høyreklikk på mappen i Utforsker og velg "Open Git Bash here".

## Hver gang

```bash
git pull                          # 1. Før du begynner: hent det som er nytt
# ... jobb i Obsidian ...
git status                        # 2. Se hva som er endret (valgfritt)
git add -A                        # 3. Ta med alle endringer, også slettinger
git commit -m "hva du gjorde"     # 4. Lagre lokalt med en kort melding
git push                          # 5. Send til GitHub
```

Commit-meldingen er bare en lapp til fremtidige deg om hva du gjorde. Den skal ikke liste filer.
Eksempler: `notes: add sadplant`, `notes: weekend batch`, `ttl: add Tweak class`.

## Når noe er rart

| Hva du ser | Hva det betyr | Hva du gjør |
|---|---|---|
| `Everything up-to-date` etter push | Du glemte `git commit` | Kjør `git commit -m "..."` og så `git push` |
| En editor med `COMMIT_EDITMSG` åpner seg | Du glemte `-m` | Skriv meldingen på linje 1, lagre og lukk fanen |
| `not a git repository` | Du står utenfor repoet | `cd /c/Trickology/skateboard-trickology` |
| `LF will be replaced by CRLF` | Forskjell i linjeskift mellom Windows og Linux | Ignorer |
| `rejected ... fetch first` ved push | Noen har endret på GitHub, kanskje du selv i nettleseren | `git pull`, og så `git push` igjen |

## Nyttig av og til

```bash
git rm fil.md                     # slett en fil og registrer slettingen
git mv gammel.md ny.md            # gi en fil nytt navn eller flytt den
git restore fil.md                # angre endringer i en fil du ikke har committet
git commit --amend -m "ny tekst"  # rett siste commit-melding (før push)
git log --oneline                 # se historikken
```

## Konvensjoner i dette repoet

- Filnavn i lower kebab case: `smith-grind.md`, ikke `Smith-grind.md`. Visningsnavnet står i `label`.
- `.obsidian/` committes ikke. Den ligger i `.gitignore`.
