# Rekodning af tabel 8 (nabogener) – 19.12.2026

## Fremgangsmåde

- **Kodebog:** kodebogen i opgaven. Nabogener = svaret/artiklen nævner støj, lys, trafik, udsyn fra egen ejendom eller værditab/salgbarhed. Generisk "gener" og ren nærhed tæller ikke.
- **Høringssvar:** hele svaret er læst, inklusive vedhæftede bilag. Lunde ID 6 tæller som 0, fordi bilaget ikke er tilgængeligt.
- **Artikler:** de 59 artikler, der i arket "Kodning af artikler – Tinghøj og Lunde" er kodet negative. Neg-kodningen er **ikke** rekodet.
  - Nabogener tæller, når en af de fem gener nævnes som en (frygtet eller faktisk) følge af projektet for de lokale, uanset hvem der nævner den.
  - Ord om værditab tæller kun, når de er eksplicitte (værditab, huspriser, sælge, stavnsbundet). "Kompensation" alene tæller ikke.
  - I artikler om begge projekter tæller en gene kun for den case, den knyttes til, eller for begge, hvis den nævnes generelt om begge.
  - Reglerne blev fastlagt før optællingen.
- **Koder:** én koder (Claude, AI-assisteret). Der er derfor ingen inter-koder-reliabilitet.
  - Høringssvarene er kodet to gange (16.12 og 19.12) med identiske 0-mængder: Tinghøj ID 11, 15, 23; Lunde ID 4, 5, 6, 10, 12, 14, 23, 25, 26, 30, 40.
  - I anden runde blev Lunde ID 2 og 35 først kodet 0 og rettet efter genlæsning. ID 2 skyldtes en søgefejl.

## Resultat

| | Tinghøj | Lunde | Samlet |
|---|---|---|---|
| Negative høringssvar | 50 | 36 | 86 |
| Heraf med nabogener | 47 (94 %) | 25 (69 %) | 72 (84 %) |
| Negative artikler | 50 | 28 | 59 |
| Heraf med nabogener | 25 (50 %) | 16 (57 %) | 32 (54 %) |

- **OI1:** (72 + 32) / 145 = 104/145 = 72 %. Bestået.
- **OI2:** Tinghøj 47 + 25 = 72 mod Lunde 25 + 16 = 41. Bestået.

## Forskel fra opgavens tabel 8

- **Høringssvar:** opgaven har 36/50 og 27/36; rekodningen har 47/50 og 25/36.
  - I 8 Tinghøj-svar står generne kun i det vedhæftede bilag: ID 9, 10, 17, 31, 35, 37, 43 og 56.
  - Er bilagene ikke kodet i opgavens kodning, forklarer det 8 af de 11 svar i forskellen. Det er en hypotese, ikke verificeret.
  - Lunde 27/36 svarer til at kode ID 6 og 23 som 1.
- **Artikler:** to ændringer, begge for Tinghøj og begge grænsetilfælde (se CSV):
  - C72 0 → 1
  - C120 0 → 1

## Følsomhed

- **Artikler:** afgøres alle grænsetilfælde (C72, C120, C85, C59) imod Tinghøj, bliver resultatet Tinghøj 22/50 (44 %) og Lunde 17/28 (61 %). Lunde har altså en højere andel i artiklerne under alle varianter.
- **Høringssvar:** koder man Lunde ID 6 og 23 som 1, bliver Lunde 27/36 (75 %). Tinghøj har stadig en højere andel (94 %).
- **Forbehold:** Tinghøj-svarene er oftere lange bilag fra organiserede grupper. Det øger mekanisk sandsynligheden for at nævne mindst én af fem gener.

Filer: `tabel8_artikler_rekodning.csv` (artikelniveau) og `oi1_hoeringssvar_nabogener_stoerrelse.csv` (høringssvar).
