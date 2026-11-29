# Task 1 – sample 2 (Asger)

| Fil | Indhold |
|---|---|
| `Task1_sample2_Asger_extraction.xlsx` | 173 events fra 89 af de 100 artikler. Arket har kun artikelnummer og de fem felter (actor, action, date, location, confidence), med ordrette citater og passager adskilt med ` / ` |
| `review_notes.md` | Noter til de 72 markerede rækker og de 74 fravalgte kandidater med begrundelse. Noterne ligger her, fordi arket efter ønske kun har de seks kolonner |

## Metode
- **Alle 100 artikler er læst.** De 9 artikler, der er trykt to gange, er læst én gang.
- **Ordrette citater:** Alle citatsegmenter er maskinelt tjekket mod artikelteksten. Ingen afviger.
- **Kriterier:** Aktøren skal tilhøre sikkerhedsapparatet. Handlingen skal vise illoyalitet over for den siddende regering. Klassifikationen skal bygge på det beskrevne, ikke på observatørers spekulation. Påståede hændelser medtages, og usikkerheden noteres i confidence-feltet.
- **Én række pr. aktørgruppe og pr. hændelse:** Forskellige organisationer eller rang giver separate rækker, fx hær og politi, eller institution og chef.
- **Tilbageholdenhed:** Tilbageholdenhed, som kommandoen eller regeringen selv har beordret, og passivitet ved tilladte demonstrationer er fravalgt.

## Artikler uden events (11)
21, 41, 47, 48, 50, 72, 74, 75, 78, 83 og 99. Begrundelserne står i `review_notes.md`.

## Flag (i review_notes.md)
- **BORDERLINE (31):** Svag eller tvivlsom illoyalitet.
- **BACKGROUND-EVENT (30):** Tidligere kup eller mytterier, der kun nævnes i forbifarten.
- **ACTOR-ELIGIBILITY (10):** Det er tvivlsomt, om aktøren tilhører sikkerhedsstyrkerne, fx fængselsbetjente, tidligere officerer i politisk rolle eller ministre.
- **INCUMBENT-AMBIGUOUS (1):** Uklart, hvem der er den siddende magt.
