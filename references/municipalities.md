# Swedish Municipality Codes

Used across Kolada, SCB, and Skolverket APIs.

## Largest Municipalities

| Code | Name | Code | Name |
|---|---|---|---|
| 0180 | Stockholm | 1480 | Goteborg |
| 1280 | Malmo | 0380 | Uppsala |
| 0580 | Linkoping | 1281 | Lund |
| 0680 | Jonkoping | 0880 | Kalmar |
| 1880 | Orebro | 2580 | Lulea |
| 2380 | Ostersund | 2480 | Umea |
| 0980 | Gotland | 0183 | Sundbyberg |
| 0184 | Solna | 0186 | Lidingo |
| 0114 | Upplands Vasby | 0115 | Vallentuna |
| 0120 | Varmdo | 0123 | Jarfalla |
| 0125 | Ekero | 0126 | Huddinge |
| 0127 | Botkyrka | 0128 | Salem |
| 0136 | Haninge | 0138 | Tyreso |
| 0162 | Danderyd | 0163 | Sollentuna |
| 0181 | Sodertalje | 0182 | Nacka |
| 0187 | Vaxholm | 0188 | Norrtalje |
| 0191 | Sigtuna | 0192 | Nynashamn |
| 1480 | Goteborg | 1402 | Partille |
| 1407 | Ockero | 1440 | Ale |
| 1441 | Lerum | 1462 | Lilla Edet |
| 1463 | Mark | 1481 | Molndal |
| 1482 | Kungalv | 1484 | Lysekil |

## County (Lan) Codes

| Code | Name | Code | Name |
|---|---|---|---|
| 01 | Stockholms lan | 03 | Uppsala lan |
| 04 | Sodermanlands lan | 05 | Ostergotlands lan |
| 06 | Jonkopings lan | 07 | Kronobergs lan |
| 08 | Kalmar lan | 09 | Gotlands lan |
| 10 | Blekinge lan | 12 | Skane lan |
| 13 | Hallands lan | 14 | Vastra Gotalands lan |
| 17 | Varmlands lan | 18 | Orebro lan |
| 19 | Vastmanlands lan | 20 | Dalarnas lan |
| 21 | Gavleborgs lan | 22 | Vasternorrlands lan |
| 23 | Jamtlands lan | 24 | Vasterbottens lan |
| 25 | Norrbottens lan | | |

## How to Look Up Codes

Use Kolada to search by name:
```bash
curl "https://api.kolada.se/v2/municipality?title=<name>"
```
