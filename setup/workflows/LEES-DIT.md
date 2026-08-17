# Workflows nog activeren

De twee workflow-bestanden in deze map horen in `.github/workflows/`, maar
konden daar niet automatisch worden neergezet: het GitHub-token op de
machine waarmee deze repo is opgezet mist de `workflow`-scope (GitHub
weigert dan elke push die workflow-bestanden aanmaakt of wijzigt).

## Zo activeer je ze (eenmalig, ca. 2 minuten)

Optie A, via de terminal:

```
gh auth refresh -h github.com -s workflow
git clone https://github.com/TBDC-Evert-Dieperink/zweeftheorie-test-basis
cd zweeftheorie-test-basis
mkdir -p .github/workflows
git mv setup/workflows/hugo.yml setup/workflows/claude.yml .github/workflows/
git commit -m "Workflows activeren"
git push
```

Optie B, via de GitHub-website (ingelogd als TBDC-Evert-Dieperink): open elk
`.yml`-bestand in deze map, klik op het potlood, wijzig bovenin de
bestandsnaam in `../../.github/workflows/hugo.yml` respectievelijk
`../../.github/workflows/claude.yml` en commit.

Daarna bouwt elke push naar `main` de site automatisch (`hugo.yml`) en
reageert de bot op issues met `@claude` erin (`claude.yml`, mits de app en
het secret zijn ingesteld, zie de README).

Tot die tijd staat er een handmatig gebouwde versie van de site op de
`gh-pages` branch; die blijft gewoon werken maar wordt niet automatisch
ververst. Deze map (`setup/`) kan na het activeren weg.
