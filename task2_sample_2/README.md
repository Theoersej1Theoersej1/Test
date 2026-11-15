# Task 2 – sample 2 (Asger)

| Fil | Indhold |
|---|---|
| `Task2_sample2_Asger_answer.xlsx` | **Svar:** de oprindelige kolonner plus kolonnen `codes` for alle 150 events (koder adskilt med komma) |
| `Task2_sample2_Asger_coded.xlsx` | Samme koder plus kodenavne, sekundære koder til review og en kort begrundelse for hvert event |

Kolonnen `secondary_codes_for_review` er *ikke* en del af svaret. Den viser forsvarlige alternativer.

## Events uden kode (9)
Beskrivelsen understøtter ikke direkte nogen af de 32 koder i disse events:
- row 1650: Hashd-kommandant vs. amerikanske tropper. Intet indhold rettet mod regeringen.
- row 729: Holdningen er kun refereret af et nyhedsmedie, ikke udtalt af aktøren.
- row 1304: Løfte om demokratisk overgang. Uden baggrundsviden passer ingen kode.
- row 2114: Advarsel om økonomien uden kritik, krav eller trussel.
- row 1493: Aktøren "Vargas" optræder ikke i beskrivelsen.
- row 925 og 926: Personlige eller faglige bemærkninger uden illoyalt indhold.
- row 1049: Lækagen tilskrives ikke aktøren.
- row 2025: Tom beskrivelse.

## Andet at være opmærksom på
- **Row-id'er er ikke unikke på tværs af samples.** Row 173, 293 og 372 findes også i sample 1, men med andet indhold. `overall_id` er unik.
- **Tekster, der går igen fra sample 1,** er kodet ens: rows 1249, 1667, 532, 1366, 87 og 32.
- **Aktørens berettigelse er tvivlsom** ved fængselsbetjente (rows 1570, 1529, 1532), ANC-veteraner (row 2087), Sadrs "blue caps" (row 1665) og ministre (rows 1051, 1282).
