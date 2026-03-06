# Team Copilot Config

Template for team-spesifikk GitHub Copilot-konfigurasjon. Brukes med [`@navikt/copilot-cli`](https://github.com/navikt/copilot-cli).

## Kom i gang

1. Klikk **"Use this template"** → **"Create a new repository"**
2. Gi repoet et navn (f.eks. `mitt-team-copilot-config`)
3. Kjør `ccli init` og pek til dette repoet
4. Tilpass filene under `copilot-config/` for ditt team

## Struktur

```
copilot-config/
├── all/                      ← Synkes til ALLE repos med teamets copilot-topic
│   ├── instructions/         ← .instructions.md-filer for .github/instructions/
│   ├── prompts/              ← .prompt.md-filer for .github/prompts/
│   └── copilot-instructions.md  ← Appendes under delte plattform-instruksjoner
├── repos/                    ← Per-repo overrides (mappenavn = GitHub-reponavn)
│   └── eksempel-repo/
│       └── instructions/
│           └── spesial.instructions.md
└── agents/                   ← Installeres lokalt via `ccli setup`
    └── min-agent.agent.md
```

### Mappeforklaring

| Mappe | Synkes til | Beskrivelse |
|-------|-----------|-------------|
| `all/` | Alle team-repos | Filer som gjelder hele teamet |
| `all/instructions/` | `.github/instructions/` | Instruksjoner Copilot bruker i alle repos |
| `all/prompts/` | `.github/prompts/` | Slash-kommandoer for Copilot Chat |
| `repos/{navn}/` | Kun det repoet | Per-repo overrides og tillegg |
| `agents/` | Lokal maskin | Agenter for Copilot Chat (installeres med `ccli setup`) |

### Merge-rekkefølge

Når `ccli sync` kjører, settes filene sammen slik:

1. **Delte instruksjoner** fra [navikt/copilot-config](https://github.com/navikt/copilot-config) (basert på detektert tech stack)
2. **Team-instruksjoner** fra `all/` (dette repoet)
3. **Per-repo overrides** fra `repos/{reponavn}/` (dette repoet)

`copilot-instructions.md` er spesiell — team-versjonen **appendes under** den delte, slik at teamet får plattform-kontekst pluss egne tillegg.

## Bruk

```bash
# Installer CLI
npm install -g @navikt/copilot-cli

# Sett opp (pek til dette repoet)
ccli init

# Forhåndsvis
ccli sync --all --dry-run

# Synk
ccli sync --all

# Installer agenter
ccli setup
```
