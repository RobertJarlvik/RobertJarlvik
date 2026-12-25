# EpisodicPivotAnalyser

**Hittar episodic pivots (EP:s), aktier som gapar upp på rapport med kraftigt ökad volym, och kör köp- och säljregler på
dina bevakningslistor. Du får veta det samma dag, via mejl och notis.**

Koden ligger i ett privat repo. Det här är en översikt.

[Handla EP:s](#handla-eps) · [Arkitektur](#arkitektur)

<p>
  <img src="assets/signal-analysis.png" width="75%" alt="Signalanalys: NVDA under sex månader med pilar för köp- och säljsignaler, 10/20/50 SMA, VWAP och köptrendens bakgrund">
  <img src="assets/phone-signals.png" width="20%" alt="Signaler på en iPhone: NVDA-grafen med förklaringarna ovanför och de fem sektionerna i menyraden">
</p>

## Vad som räknas som en EP

| Mått | Minst |
|---|---|
| Upp från den senast stängda dagen | 10 % |
| Gap över den dagens högsta stängning | 9 % |
| Genomsnittlig dagsrörelse (ADR), 20 dagar | 3,0 % |
| Kurs | 2,40 |
| Volym för tiden på dagen | 1,5 gånger den vanliga |

## Handla EP:s

**Välj rätt aktie, håll förlusten liten och låt vinnaren löpa.** Indextrenden och antalet säljsignaler är mindre
viktiga.

**Var femte EP dubblades.** Av de 2 201 EP:s som dagens mejlregler släpper igenom, från januari 2022 till december 2026,
steg **440 minst 100 %** från gapdagens öppning till toppen. Det hände varje år:

| | 2022 | 2023 | 2024 | 2025 | 2026 |
|---|---|---|---|---|---|
| EP:s i mejlet | 277 | 312 | 443 | 581 | 588 |
| Steg minst 100 % | 31 | 78 | 120 | 156 | 55 |
| – utan att först bryta gapdagens lägsta | 16 | 37 | 58 | 57 | 29 |

Kurserna följs i ungefär ett år efter varje EP, så de från 2026 har haft kortare tid på sig.

**Potentialen är att fånga några av dem.** Ingen fångar alla, men med skicklighet och lite tur räcker det med ett par om
året för att göra stor skillnad. 147 av de 440 steg minst 200 %, och 72 steg minst 300 %. Några som aldrig bröt gapdagens
lägsta innan de dubblades:

| Aktie | EP | Som mest | Handelsdagar till dubbling |
|---|---|---|---|
| MNSO | november 2022 | +282 % | 53 |
| CVNA | maj 2023 | +1 138 % | 23 |
| APP | februari 2024 | +860 % | 145 |
| PLTR | augusti 2024 | +568 % | 65 |
| LITE | november 2025 | +423 % | 58 |
| DELL | februari 2026 | +334 % | 59 |
| MRVL | mars 2026 | +289 % | 34 |

De är valda med facit i hand, och toppen är den högsta kursen, inte en säljkurs någon fick. De flesta köp går minus, så
det gäller att hålla förlusterna små och inte sälja en stor vinnare för tidigt.

**Köp** på volym: minst en tredjedel av en normal dags volym under de första fem minuterna. De köpen
dubblades dubbelt så ofta som de andra. Hoppa inte över en stark EP för att index är svagt, och köp inte en svag för
att index är starkt.

**Sälj** enligt fem regler:

1. Lägg stoppet vid dagens lägsta.
2. Sälj vid första dagens stängning om aktien stänger under köpkursen.
3. Ha inget vinstmål. Vill du ta hem lite på vägen upp, håll det till en liten del.
4. Flytta inte stoppet till köpkursen för tidigt.
5. Sälj resten första gången aktien stänger under 20-dagars medelvärde.

**De stora vinnarna visar sig ofta tidigt.** Av köpen som nådde +50 % stängde 93 % över köpkursen första dagen, och tre av
fyra var upp minst 10 % efter fem handelsdagar.

> [!TIP]
> Läs ett säljmejl som "titta på aktien", inte som "sälj nu". Den som säljer när två regler slår in samma dag hade sålt
> 71 % av de stora vinnarna för tidigt.

### Matematiken bakom att låta vinnarna löpa

Ta en kurs som är ren slump: kontinuerlig, med start på 1 och utan drift, alltså utan dragning åt något håll. Sälj när
den har fallit med andelen *d* från sin topp *M*. Då följer toppen en exakt lag, för alla *x* från 1 och uppåt:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/formulas/formel-lag-mork.svg">
    <img src="assets/formulas/formel-lag-ljus.svg" width="560" alt="Sannolikheten att M är större än x är lika med x upphöjt till minus 1 genom d. Kurvan faller snabbt: när d är 20 procent fördubblas 1 av 32.">
  </picture>
</p>

Ur rent brus uppstår en Paretofördelning: många små förluster och några enorma vinnare. Ändå är
snittvinsten exakt noll. Det följer av Doobs sats om valfri stopptid: är kursen ren slump spelar det ingen roll när du
säljer, för ingen säljregel kan skapa vinst ur slump:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/formulas/formel-noll-mork.svg">
    <img src="assets/formulas/formel-noll-ljus.svg" width="560" alt="Väntevärdet av säljkursen S är lika med, parentes 1 minus d, gånger väntevärdet av M, vilket är lika med 1.">
  </picture>
</p>

**Säljregeln ger affärerna deras form, men bara drift ger dem vinst.** Driften måste komma från aktien och dess rapport,
och därför är det viktigast att välja rätt aktie. Övertaget är då avståndet mellan hur ofta du vinner, *p*, och hur ofta
du måste vinna, *p*₀, gånger snittvinsten *W* plus snittförlusten *L*:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/formulas/formel-overtag-mork.svg">
    <img src="assets/formulas/formel-overtag-ljus.svg" width="560" alt="Övertaget är lika med, parentes p minus p noll, gånger, parentes W plus L. p noll är lika med L delat med W plus L.">
  </picture>
</p>

De stora vinnarna är många, men säljregeln avgör hur många du får behålla. Av de 947 köpen slutade 9 på minst +100 % med
sälj under 20-dagars, men 63 när bara stoppet fick sälja före +100 %.

<details>
<summary>Var siffrorna kommer ifrån</summary>

947 simulerade köp vid de första fem minuternas högsta, januari 2022 till december 2026, med stoppet vid dagens lägsta,
före courtage och sämre avslut än beräknat. 396 av dem hade volymen. Aktien säljs
alltid första dagen om den stänger under köpkursen, och utan 20-dagars hålls den i högst 250 handelsdagar.
Resultatet för volymen höll alla fem åren. 20-dagars är mindre säkert: 50-dagars gick ungefär lika bra. Lagen om toppen är
en modell av en trailing-stopp, inte av exakt de här reglerna.
Siffrorna beskriver historien och är inte investeringsråd.

</details>

## Arkitektur

Allt körs på en Windows-dator mot en databas. Inget utanför datorn når databasen, och webbappen nås bara genom en
Cloudflare-tunnel bakom en inloggning. Byggt med .NET 11, SQL Server LocalDB och React 19.

![Arkitektur: programmen på servern, vägen in genom Cloudflare och de externa tjänster de är beroende av](assets/architecture.svg)

| Program | Vad det gör | När |
|---|---|---|
| **Alerter** | Söker igenom aktierna som rapporterar och mejlar EP:s | Var tionde minut i efterhandeln och förhandeln; mejlar under 11-timmen och den timme USA öppnar (svensk tid) |
| **SignalWorker** | Kör köp- och säljreglerna på bevakningslistorna och mejlar nya signaler | Var tionde minut medan USA-börsen är öppen, och en gång efter stängning |
| **API** | REST och SignalR för Inflection, och levererar dess filer | Alltid |
| **Inflection** | Webbappen: EP-larm, portfölj, marknadsläge, signaler och träning | I webbläsaren, eller som app på en iPhone |
