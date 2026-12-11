# mistral-review-workflows

Központi, újrahasználható GitHub Actions workflow **Mistral Vibe-alapú automatikus PR code review-hoz**.

A repó **publikus** és **titkokat nem tartalmaz** — ez szükséges, mert public célrepókból is hívható a reusable workflow.

## Tartalom
- `.github/workflows/mistral-review.yml` — reusable workflow (`workflow_call`), `pull_request` eseményre.
- `review-prompt.md` — a magyar nyelvű, szigorú review prompt, amit a Vibe CLI megkap.

## Használat egy célrepóban

`.github/workflows/mistral-review.yml` a célrepóban:

```yaml
name: Mistral Vibe PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  mistral-review:
    name: Mistral Vibe review
    uses: matt1111-hash/mistral-review-workflows/.github/workflows/mistral-review.yml@<TELJES_COMMIT_SHA>
    secrets:
      MISTRAL_API_KEY: ${{ secrets.MISTRAL_API_KEY }}
```

**Fontos (biztonság):** a `uses` hivatkozást teljes 40 karakteres commit SHA-ra pineld,
ne `@main`-re vagy mozgó tagre — így a központi repó esetleges kompromittálódása esetén
sem kerül a `MISTRAL_API_KEY` ellenőrizetlen kódhoz. A központi workflow frissítésekor
a SHA-t frissíteni kell a hívókban (egy sor repónként).

Megjegyzés: `secrets: inherit` csak ugyanazon org/enterprise alatt működik, ezért user-owned
repók között a secretet explicit módon kell továbbítani, ahogy a fenti példában.

A célrepóban be kell állítani a `MISTRAL_API_KEY` repository secretet (Vibe API kulcs):

```bash
gh secret set MISTRAL_API_KEY --repo <owner>/<repo>
```

## Működés
1. `pull_request` (opened / synchronize / reopened) eseményre indul.
2. A workflow telepíti a hivatalos Mistral Vibe CLI-t, majd headless módban (`--prompt-file`, `--model`, `--max-turns`, `--time-limit`, `--max-price`) lefuttatja a review-t **csak olvasási eszközökkel** (`read_file, ls, glob, grep`).
3. A prompt tartalmazza a PR metaadatait és a teljes diffet; ha a célrepó gyökerében van `REVIEW_RULES.md`, a prompt utasítja a modellt annak figyelembevételére.
4. Az eredményt `gh pr comment` posztolja a PR alá; ha már létezik `<!-- mistral-vibe-review -->` jelölővel ellátott bot-komment ugyanazon a PR-en, azt **frissíti** (nem spamel).

## Inputok (opcionális)
| Input | Alapérték | Jelentés |
|---|---|---|
| `model` | `mistral-large-4-0` | Vibe modell neve (friss CI telepítésben elérhető: `mistral-large-4-0`, `zai-glm-5-3`, ...) |
| `max_turns` | `20` | Maximális agent körök |
| `time_limit_seconds` | `600` | Futásidő limit |
| `max_price_usd` | `3` | Költséglimit |
