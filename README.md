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

**Köp** på volym: minst en tredjedel av en normal dags volym under de första fem minuterna. De affärerna gav +5,1 % i
snitt, de andra −0,2 %. Hoppa inte över en stark EP för att index är svagt, och köp inte en svag för att index är starkt.

**Sälj** enligt fem regler:

1. Lägg stoppet vid dagens lägsta.
2. Sälj vid första dagens stängning om aktien stänger under köpkursen.
3. Ha inget vinstmål. Vill du ta hem lite på vägen upp, håll det till en liten del.
4. Flytta inte stoppet till köpkursen för tidigt.
5. Sälj resten första gången aktien stänger under 20-dagars medelvärde.

**Räkna med detta:** ungefär var fjärde affär går plus, och ungefär var tionde når +50 %. De få stora vinnarna betalar för
alla små förluster, så förluster på 1–4 % passar bra ihop med metoden. Det dyra misstaget är att sälja en stor vinnare
för tidigt.

**De stora vinnarna kommer varje år.** En affär av 24 minst fördubblades på vägen, och det hände varje år från 2022 till
2026. Affärerna som nådde +50 % gav 47 % i snitt, trots att 20-dagars aldrig säljer på toppen. De visar sig ofta tidigt:
93 % stängde över köpkursen första dagen, och tre av fyra var upp minst 10 % efter fem handelsdagar.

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

Ur rent brus uppstår en Paretofördelning: många små förluster och några enorma vinnare. Ändå säger Doobs sats om valfri
stopptid att snittvinsten är exakt noll:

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
    <img src="assets/formulas/formel-overtag-ljus.svg" width="560" alt="Övertaget är lika med, parentes p minus p noll, gånger, parentes W plus L. p noll är lika med L delat med W plus L. Med siffrorna från de 947 köpen blir det ungefär 2,0 procent per affär.">
  </picture>
</p>

Ta bort de 14 bästa av de 947 affärerna och allt är borta. Ingen sats säger i förväg vilka 14 det blir, och det är ett
gott skäl att inte sälja för tidigt.

<details>
<summary>Var siffrorna kommer ifrån</summary>

947 simulerade köp vid de första fem minuternas högsta, januari 2022 till december 2026, med stoppet vid dagens lägsta och
sälj under 20-dagars medelvärde, före courtage och sämre avslut än beräknat. Snittet är +2,0 % per affär, med ett
95-procentigt intervall från +0,6 till +3,6 %. Resultatet för volymen höll alla fem åren. 20-dagars är mindre säkert:
50-dagars gick ungefär lika bra. Lagen om toppen är en modell av en trailing-stopp, inte av exakt de här reglerna.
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
