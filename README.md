# Uit de pluktuin

Website van het seizoenskookboek *Uit de pluktuin 2026*: recepten met de wekelijkse oogst van pluktuin De Gagelgaard, plus de twee eetclubmenu's met draaiboek.

Statische site, gebouwd met [Astro](https://astro.build) en gehost op Cloudflare.

## Gemaakt met AI

Dit project is gemaakt met hulp van AI:

- **Recepten**: bedacht samen met [Claude](https://claude.ai) (Anthropic), op basis van de wekelijkse oogstbrief van De Gagelgaard. Keuze, aanpassingen en eindredactie door Florian Draisma.
- **Foto's**: gegenereerd met [Gemini](https://gemini.google.com) (Google). Het zijn geen foto's van echt gekookte gerechten, maar een impressie van hoe het gerecht eruit kan zien. De prompt per foto staat in `boek/fotoprompts.json`.
- **Code**: de website, de scripts en de opmaak van het boek zijn met Claude geschreven. Commits die Claude maakte hebben Florian als auteur en Claude als committer en co-auteur (`Co-Authored-By`).

Op de site (bij de grote receptfoto, in de footer en in het voorwoord) en in de pdf (op de omslag en in het voorwoord) staat het [EU-pictogram voor AI-inhoud](https://digital-strategy.ec.europa.eu/en/policies/eu-icons-labelling-ai-generated-content) (het rondje met "AI", `public/ai.svg`).

Zie je een fout in een recept? Laat het weten via kookboek@fldr.nl of open een issue.

Op de site staat dezelfde uitleg in het [voorwoord](https://kookboek.fldr.nl/voorwoord/#ai).

## Lokaal draaien

```sh
npm install
npm run dev      # http://localhost:4321
npm run build    # bouwt naar dist/
```

## Structuur

| Pad | Inhoud |
| --- | --- |
| `src/data/recepten.json` | Alle recepten, uit de pdf gehaald (titel, tags, ingrediënten per groep, bereiding, tip) |
| `src/data/eetclub.json` | De eetclubmenu's en het draaiboek |
| `src/data/boek.json` | Voorwoord en hoofdstukken |
| `public/fotos/` | Foto's per recept, genoemd naar de slug (`slug-480/960/1600.webp`) |
| `public/og/` | Deelplaatjes 1200×630 voor WhatsApp en sociale media (`slug.jpg`) |
| `scripts/extract.py` | Haalde de eerste 90 recepten uit de oude kookboek-pdf (niet meer nodig: het boek wordt nu uit de data gebouwd) |
| `scripts/fotos.py` | Zet de originele foto's om naar webformaten |
| `boek/` | De drukversie van het boek: bouwscript, opmaak, lettertypen en fotoprompts (zie `boek/README.md`) |
| `.github/workflows/pdf-naar-r2.yml` | Bouwt bij elke push naar main de pdf van het boek en zet hem in Cloudflare R2: https://dl.fldr.nl/kookboek/uit-de-pluktuin-2026.pdf |
| `public/_redirects` | Stuurt de oude link `/kookboek.pdf` door naar de pdf in R2 |

Een recept aanpassen? Bewerk `src/data/recepten.json` en push: Cloudflare bouwt de site dan automatisch opnieuw.

## Cloudflare

De site draait als Cloudflare Worker met statische assets (zie `wrangler.jsonc`), gekoppeld aan deze repo via Workers Builds.

- Build command: `npm run build`
- Deploy command: `npx wrangler deploy`
- Worker-naam: `uit-de-pluktuin` (moet gelijk zijn aan `name` in `wrangler.jsonc`)
- Node-versie: via `.node-version` (22)
- Domein: https://kookboek.fldr.nl
- Pdf: R2-bucket `files`, eigen domein https://dl.fldr.nl. De workflow `pdf-naar-r2.yml` uploadt hem met de repository-secrets `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID` en `R2_SECRET_ACCESS_KEY`. R2 heeft geen limiet van 25 MiB per bestand, zoals de statische assets van de Worker.

## Licentie

| Wat | Licentie |
| --- | --- |
| Broncode: `src/` (behalve `src/data/`), `scripts/`, `boek/*.py`, `boek/*.sh`, `boek/boek.css` en configuratie | [MIT](LICENSE) |
| Inhoud: recepten en teksten (`src/data/`), foto's (`public/fotos/`, `public/og/`) en het boek (de pdf op dl.fldr.nl) | [CC BY-NC-SA 4.0](LICENSE-CONTENT) |
| Lettertypen in `boek/fonts/` (Lora, Playfair Display, Caveat) | [SIL Open Font License 1.1](boek/fonts/OFL.txt) |

De inhoud mag je delen en bewerken, mits je de bron vermeldt (*Uit de pluktuin*, Florian Draisma, kookboek.fldr.nl), het niet commercieel gebruikt en bewerkingen onder dezelfde licentie deelt.
