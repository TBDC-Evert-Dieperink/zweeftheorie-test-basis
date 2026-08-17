# CLAUDE.md

Dit bestand geeft Claude (Claude Code, de @claude GitHub-bot en andere AI-sessies)
de spelregels voor deze repository. Volg ze altijd.

## Wat dit is

De website **Zweeftheorie**: Testwebsite voor de theoriecursus van de zweefvliegclub
Statische site, gebouwd met **Hugo extended** (versie vastgezet in de
deploy-workflow). Geen database, geen npm, geen server-side code.

## Taal en stijl

- **Alles in het Nederlands**: content, commit-berichten, antwoorden op issues en PR's.
- **Nooit em-dashes** (gebruik `-`, `·`, `:` of herschrijf de zin).
- Kleuren staan als CSS-variabelen bovenaan `themes/basis/static/css/main.css`
  (`--primair`, `--accent`, enz.); hergebruik die, voeg geen losse kleurcodes toe.

## Architectuur

- `content/`: alle pagina's als Markdown, eventueel met inline HTML (unsafe
  rendering staat aan).
- `themes/basis/`: het enige thema. `layouts/` (templates),
  `static/css/main.css` (het complete ontwerp), shortcodes.
- `static/`: bestanden die letterlijk worden gekopieerd (afbeeldingen enz.).
- `hugo.toml`: siteconfig; onderaan staat uitleg over het menu.

## Conventies (belangrijk)

- **Menu via front matter**, niet centraal: `menu.main` met `weight` (volgorde),
  `parent` (dropdown), `identifier` (nieuwe dropdown). Zie de uitleg onderaan
  `hugo.toml`.
- **Interne links en afbeeldingen altijd via `{{< url "/pad/" >}}` of relatieve
  paden**, nooit een volledige domein-URL hardcoden (breekt lokaal en bij
  domeinwijziging; de baseURL verschilt per omgeving).
- Herhaalde gegevens (contactinfo e.d.) horen in `[params]` in `hugo.toml`,
  ontsloten via een shortcode; nooit op losse pagina's hardcoden.
- Verborgen pagina's (niet in menu of zoekmachines): zet
  `robots: "noindex, nofollow"` en `_build: {list: never, render: always}`
  in de front matter.

## Git en deploy

- Push naar `main` triggert `.github/workflows/hugo.yml`: bouwt de site en
  publiceert automatisch naar de `gh-pages` branch. Na 1 à 2 minuten live.
  **Bewerk `gh-pages` nooit handmatig.**
- **Commit nooit** `public/` of `resources/`: dat is gebouwde output.
- Commit-berichten: kort onderwerp in de sitetaal dat de wijziging beschrijft.
- Werk als bot altijd via een pull request; push nooit rechtstreeks naar `main`.

## Lokaal testen

```
hugo server --bind 0.0.0.0 --port 1313 --baseURL http://localhost:1313/
```

Voor de GitHub-bot is bouwen niet nodig: de deploy-workflow bouwt zelf na een merge.
