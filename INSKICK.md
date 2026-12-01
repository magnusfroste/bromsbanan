# Inskick – Bromsbanan

| Fält | Värde |
|---|---|
| Titel | Bromsbanan – hur långt innan bilen stannar? |
| URL | https://bromsbanan.shipholm.dev/ |
| Kort beskrivning | Räkna ut hur långt en bil hinner innan den står stilla: bromssträcka på torr och blöt asfalt och stoppsträcka med reaktionstid. Fysik åk 7–9. |
| Ämne | STEM |
| Årskurs | 7–9 |
| Typ | Öva |
| Enhet | Alla enheter |
| Lgr22 | FY.7-9.1.9 |
| Kortbild | `public/kort.png` (1200×900, nivå 2: 50 km/h på blöt asfalt, bilen stannad vid 20 m) |
| Katalograd | `23750ae2-5127-4088-bee8-e0cfd031d7dc` (pending) |
| Branded adress | https://bromsbanan.skolappar.org – certifikat klart, svarar 404 medan raden är pending; byt radens url dit efter godkännande |
| Katalogbild | `/images/e87b382e1f39d48cd49b555a8fc61aad.png` |

## Lgr22-citat (ordagrant ur Skolverkets syllabus-API)

FY.7-9.1.9: ”Krafter, rörelser och rörelseförändringar samt hur kunskaper om detta kan användas,
till exempel i frågor om trafiksäkerhet.”

## Källa

Trafikverket och NTF om stoppsträcka och reaktionstid; µ-värden för personbilsdäck på torr (0,8)
och blöt (0,5) asfalt är typvärden ur fysikläroböcker. Modellen och ett räkneexempel står i appens
vuxenavsnitt.

## Bevis (testat)

- `node verify.cjs`: 15 frågor, 33 meningar, 33 röstfiler – 0 fel (oberoende omräkning, unika
  alternativ 0–100 m, reaktion + broms = stoppsträcka, v²-sambandet, rösttäckning).
- 0 px scroll i 1024×768, 768×1024, 390×844, 1440×900 (efter startskärmen).
- Alla tre nivåer spelade till slutrutan, 15/15 stjärnor; bilen stannar på rätt meter varje gång.
- Felvägen: fel svar kostar ingen stjärna, rätt bricka blir grön och pulserar, förklaring skrivs.
- 12–33 mp3-uppspelningar i webbläsaren (riktiga `<audio>`-anrop), ingen talsyntes i koden.
- `check_app`: 17 kontroller ok, 0 fel, 0 varningar (efter att talsyntesen tagits bort).
