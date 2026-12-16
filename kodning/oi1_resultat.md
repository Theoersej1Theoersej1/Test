# OI1: Kodning af negative høringssvar, idéfasen (marts–april 2026)

Enhed: høringssvar-ID (Tinghøj n = 50, Lunde n = 36). Én kodning foretaget af én koder, så der findes ingen kappa.
Lunde ID 6 består kun af et bilag, som ikke er tilgængeligt, og tæller som 0.

## Koder
| Kode | Regel |
|---|---|
| Nabogener | Svaret nævner støj, lys, trafik, udsyn fra egen ejendom eller værditab/salgbarhed (kodebogen 3.2) |
| Størrelse, bred | Svaret bruger areal, højde, antal haller, omfang, "industriområde" eller landskab som argument (kodebogen 3.2) |
| Størrelse, snæver | Kun eksplicitte mål (ha, m, haller) eller skalaord brugt som argument (kæmpe, kolossal, massiv, "så stort", "af denne størrelse"). Et neutralt "stort datacenter" tæller ikke |
| Nærhed | Svaret argumenterer for, at anlægget ligger for tæt på boliger/by, eller at for mange berøres. Det tæller ikke, at afsenderen blot angiver sin egen afstand |
| Flyt / Nedskalér | Svaret kræver en anden placering / et lavere eller mindre anlæg |

## Resultat
| Kode | Tinghøj | Lunde | Forskel (svar) | Forskel (%-point) |
|---|---|---|---|---|
| Nabogener | 47 (94 %) | 25 (69 %) | 22 | 25 |
| Størrelse, bred | 43 (86 %) | 20 (56 %) | 23 | 30 |
| Størrelse, snæver | 39 (78 %) | 17 (47 %) | 22 | 31 |
| Nærhed | 35 (70 %) | 9 (25 %) | 26 | 45 |
| Flyt | 30 (60 %) | 4 (11 %) | 26 | 49 |
| Nedskalér | 4 (8 %) | 0 (0 %) | 4 | 8 |

Kun begrundede svar (uden rene "nej tak"-svar og uden svar, der udelukkende handler om USA eller job): Tinghøj 47, Lunde 28.
- Nabogener: 100 % mod 89 %
- Størrelse, snæver: 83 % mod 61 %
- Nærhed: 74 % mod 32 %
- Flyt: 64 % mod 14 %

Begge cases samlet (n = 86):
- nabogener 72 (84 %)
- størrelse, bred 63 (73 %)
- størrelse, snæver 56 (65 %)

Overlap: Alle 39 Tinghøj-svar med snæver størrelse koder også nabogener.

## Begrundelsen for krav om en anden placering (Tinghøj, n = 30)
Fil: `oi_flyt_begrundelse.csv`. Begrundelsen er den del af svaret (samme afsnit), der forklarer, hvorfor anlægget skal ligge et andet sted.

| Begrundelse | Antal |
|---|---|
| Naboer/befolkning (færre beboere, afstand til boliger, landsby, skole) | 22 |
| Størrelse (snæver regel: højde, skala, "så stort", massiv, mastodont, omfang) | 11 |
| Kun naboer, ikke størrelse | 12 |
| Kun størrelse, ikke naboer | 1 (ID 4: højden, læg det i en grusgrav) |
| Både naboer og størrelse ("så stort et byggeri op ad en landsby") | 10 |
| Hverken naboer eller størrelse (kun industriområde, landzone, screening eller turisme) | 7 |
| Industriområde/landzone nævnt | 20 |

Følsomhed: Hvis "industriområde/landzone" tælles som størrelse, sådan som den brede kodebog gør, står det 6 (størrelse eller industriområde, uden naboer) mod 5 (kun naboer). Konklusionen afhænger altså af, hvordan industriområde kodes.
Lunde har kun 4 krav om en anden placering, så sammenligningen kan kun laves inden for Tinghøj.
