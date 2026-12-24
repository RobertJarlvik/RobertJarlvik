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
den har fallit med andelen $d$ från sin topp $M$. Doobs sats om valfri stopptid leder då till en exakt lag:

```math
P(M > x) = x^{-1/d}, \qquad E[\text{sälj}] = (1-d)\,E[M] = 1
```

Ur rent brus uppstår en Paretofördelning: många små förluster, några enorma vinnare och en snittvinst på exakt noll.
**Säljregeln ger affärerna deras form, men bara drift ger dem vinst.** Driften måste komma från aktien och dess rapport,
och därför är det viktigast att välja rätt aktie. Övertaget är då avståndet mellan hur ofta du vinner, $p$, och hur ofta
du måste vinna, $p_0$. Med snittvinsten $W$ och snittförlusten $L$:

```math
E = (p - p_0)(W + L), \qquad p_0 = \frac{L}{W + L}
```

Här är $p$ 24,3 % och $p_0$ 17,7 %, vilket ger ungefär +2,0 % per affär. Ta bort de 14 bästa av de 947 affärerna och
allt är borta. Ingen sats säger i förväg vilka 14 det blir, och det är ett gott skäl att inte sälja för tidigt.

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
