# Pythagorasverkstan

Pythagorasverkstan is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://pythagorasverkstan.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/pythagorasverkstan

> Bygg kvadrater på triangelns sidor och se att a² + b² = c². Räkna sidor, avstånd på kartan, stegar och tv-skärmar.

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

Bygg kvadrater på triangelns sidor och se att a² + b² = c². Räkna sidor, avstånd på kartan, stegar och tv-skärmar.

![Pythagorasverkstan](https://www.skolappar.org/images/a9e1ffbff9d392c0c9292e5fb56d346e.png)

**Spela:** https://pythagorasverkstan.skolappar.org · **På Skolappar:** [skolappar.org/app/pythagorasverkstan](https://www.skolappar.org/app/pythagorasverkstan) · öppen källkod (MIT)

## Om appen

Pythagorasverkstan låter eleverna bygga sig fram till Pythagoras sats: de drar i en rätvinklig triangel och ser hur kvadraterna på kateterna tillsammans blir lika stora som kvadraten på hypotenusan, och ett reglage flyttar fyra trianglar så att beviset syns. Sedan räknar de ut saknade sidor, avgör med räkning (inte ögonmått) om en triangel är rätvinklig, mäter fågelvägen på en karta med skala och löser vardagsproblem med stegar, tv- och mobilskärmar i tum, drakar och genvägar. I sista stationen förstoras en skuggtriangel med en skalfaktor tills den passar – likformighet. Efter ett fel kommer en riktad ledtråd och efter två fel hela uträkningen. Uppgifterna slumpas varje omgång.

Lgr22: MA.7-9.3.3, MA.7-9.3.4, MA.7-9.3.5, MA.7-9.6.3. Gratis, utan konto och utan reklam.

## Läroplanen

Pythagorasverkstan följer Lgr22 och tränar det här centrala innehållet:

- **Matematik, åk 7–9 – Geometri:** Geometriska satser och formler samt argumentation för deras giltighet. (MA.7-9.3.3)
- **Matematik, åk 7–9 – Geometri:** Skala vid förminskning och förstoring av två- och tredimensionella objekt. (MA.7-9.3.4)
- **Matematik, åk 7–9 – Geometri:** Likformighet och kongruens. (MA.7-9.3.5)
- **Matematik, åk 7–9 – Problemlösning:** Enkla matematiska modeller och hur de kan användas i olika situationer. (MA.7-9.6.3)

## Om Skolappar

Pythagorasverkstan är en av apparna på [Skolappar](https://www.skolappar.org) – enkla pedagogiska appar som föräldrar bygger för att göra lärande tillgängligt för alla barn. Apparna följer svensk läroplan (Lgr22), är gratis att använda och är öppen källkod. Pythagorasverkstan körs på [Shipholm](https://shipholm.com), som driftar appar på servrar i EU.

## Kör lokalt

Vanlig HTML, CSS och JavaScript utan byggsteg. Servera mappen med valfri webbserver:

```bash
python3 -m http.server 8080
```

## Stationerna

1. **Kvadraterna** – dra kateterna och bygg en triangel där kvadraten på hypotenusan får en given area.
   "Varför stämmer det?" visar ett bevis: fyra likadana trianglar som skjuts runt i en kvadrat med
   sidan a + b – den vita ytan är först c², sedan a² + b².
2. **Saknad sida** – en rätvinklig triangel i slumpad vinkel och spegling: räkna ut hypotenusan eller
   en katet (heltal, sedan en decimal). Sifferknappar på skärmen.
3. **Rätvinklig?** – dra kort med tre sidlängder till "Rätvinklig" eller "Inte rätvinklig". Nära
   missar (10, 11, 15) och snickarens 60-80-100.
4. **Kartan** – dra hörnet så att fågelvägen blir hypotenusa, räkna kateterna i rutor och avståndet i
   meter med kartans skala (1:2 000–1:25 000).
5. **Stege och skärm** – dra stegens fot till rätt avstånd och räkna höjden; tv- och mobilskärmar i
   tum, drakar, genvägar över parken, planer och banor.
6. **Skuggorna** – förstora den lilla skuggtriangeln med ett reglage tills den passar på den stora,
   och räkna ut höjden med skalfaktorn.
7. **Quiz** – åtta frågor ur en bank med 26.

Efter ett fel kommer en ledtråd (ofta riktad mot felet: "du lade ihop sidorna", "det är x²"), efter
två fel hela uträkningen. Stjärnor ges för rätt på första försöket.

## Speldata

`window.skolappar?.event(...)`: `round_start` och `level` (stationens nummer 1–7) när en omgång
börjar, `hint` vid ett fel eller när beviset öppnas, `round_done` med procent, `sound_off`.
Inget annat lämnar enheten; stjärnor sparas i `localStorage`.

## Bygg en egen app

Koppla din AI-agent (Claude, ChatGPT, Cursor med flera) till `https://www.skolappar.org/mcp`. Agenten får byggguiden, färdiga startmallar, maskoten Kotten och kontrollerna, och den skickar in den färdiga appen för granskning.

Appen kan publiceras var som helst med en publik https-adress. [Shipholm](https://shipholm.com) är gjort för det: agenten publicerar i ett steg, varje push till `main` blir en ny version och appen körs i Europa.

## Licens

Koden är öppen källkod under MIT-licensen – se [LICENSE](LICENSE).

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
