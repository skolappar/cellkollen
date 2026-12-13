# Cellkollen

Cellkollen is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://cellkollen.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/cellkollen

> Peka på cellens delar – cellkärna, cellmembran, mitokondrie, ribosom, cytoplasma och växtcellens cellvägg, kloroplast och vakuol.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Peka på cellens delar – cellkärna, cellmembran, mitokondrie, ribosom, cytoplasma och växtcellens cellvägg, kloroplast och vakuol.

![Cellkollen](public/kort.png)

**Spela:** https://cellkollen.skolappar.org · **På Skolappar:** [skolappar.org/app/cellkollen](https://www.skolappar.org/app/cellkollen) · öppen källkod (MIT)

## Om appen

Cellkollen lär ut cellens delar och vad de gör, för biologi åk 7–9. En cell ritas upp i taget och eleven pekar på rätt del. I nivå 1 står delens namn och eleven letar rätt på den i djurens cell; i nivå 2 beskrivs i stället vad delen gör (”I vilken del bildas energi genom cellandning?” → mitokondrien); i nivå 3 är det en växtcell med cellvägg, kloroplast och vakuol. Frågan skrivs och läses upp, rätt svar blir grönt och ger en stjärna, och fel svar kostar inget – efter två försök visar Kotten var delen sitter. 15 uppgifter i tre nivåer. Ingen inloggning, ingen reklam, inga länkar ut. Faktan bygger på läroböckernas cellbiologi. Tränar Lgr22, biologi åk 7–9: ”Kroppens celler samt några organ och organsystem och deras uppbyggnad, funktion och samverkan.”

## Läroplanen

Cellkollen följer Lgr22 och tränar det här centrala innehållet:

- **Biologi, åk 7–9 – Kropp och hälsa:** Kroppens celler samt några organ och organsystem och deras uppbyggnad, funktion och samverkan. (BI.7-9.2.1)

## Om Skolappar

Cellkollen är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Cellkollen körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
cd public && python3 -m http.server 8080
```

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## Verify

`node verify.cjs` – runs the app's own checks.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
