# Zweeftheorie

Statische website, gebouwd met [Hugo](https://gohugo.io/). Elke push naar
`main` wordt automatisch gebouwd en gepubliceerd via GitHub Pages
(zie `.github/workflows/hugo.yml`). Na 1 à 2 minuten staat een wijziging live.

> **Let op:** de workflows staan tijdelijk in [`setup/workflows/`](./setup/workflows/)
> en moeten nog eenmalig naar `.github/workflows/` worden verplaatst;
> zie [`setup/workflows/LEES-DIT.md`](./setup/workflows/LEES-DIT.md).
> Tot die tijd wordt de site niet automatisch opnieuw gebouwd.

## Wijzigingen aanvragen met AI

Open een [issue](../../issues) en beschrijf in gewone taal wat er anders
moet, **met `@claude` in de tekst**. De AI maakt dan een pull request met de
wijziging; na controle en een klik op Merge staat het live. De AI kan nooit
rechtstreeks iets op de site zetten.

Spelregels voor de AI staan in [`CLAUDE.md`](./CLAUDE.md).

## Zelf bewerken

De inhoud staat als Markdown in `content/`. Bewerk een bestand via het
potlood-icoon op GitHub, commit naar `main`, en de site wordt automatisch
opnieuw gebouwd.

## Lokaal draaien (optioneel)

```
hugo server --bind 0.0.0.0 --port 1313 --baseURL http://localhost:1313/
```
