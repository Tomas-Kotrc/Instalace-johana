# Instalace Johana — elektroinstalace chaty

Kompletní podklady pro elektroinstalaci chaty (sklep + přízemí + patro), TN-C-S, přívod zemí, fakturační jištění 3×20 A.

## Soubory

| Soubor | Obsah |
|---|---|
| `chata_elektroinstalace.xlsx` | Seznam okruhů, kusovník rozvaděče (Schrack), instalační materiál, rozpočet |
| `chata_elektroinstalace_dokumentace.docx` | Technický popis — koncepce jištění, okruhy, pokyny k zapojení, rozpočet |
| `schema_rozvadec.svg` | Jednopólové schéma rozvaděče |
| `schrack_objednavka_chata.csv` | Import do košíku schrack.cz (obj. číslo;množství) |

## Koncepce

- Vstup: selektivní chránič **BC064130** (40/4/0,3 A+S) = hlavní vypínač + protipožární ochrana
- Přepěťová ochrana **T2** (IS010448) — přívod zemí, T1 netřeba
- Každý okruh vč. světel na vlastním **RCBO 30 mA** (BO668616 / BO668610)
- Lednice (F5) samostatně — zůstává pod napětím při odjezdu
- Sporák (F4) jen 3P B16; 3f zásuvka sklep (F10) za chráničem 25/4/0,03 (BC652103)
- Rozvodnice **BK080003** (zapuštěná 3×12 = 36 M), obsazeno 27 M, rezerva 9 M
- Sklep povrchově v PVC trubkách, přístroje IP44; zbytek pod omítku, nové KU68, ABB Tango (dvojzásuvky)

## Rozpočet (červenec 2026, ceny schrack.cz)

| | bez DPH | s DPH |
|---|---|---|
| Rozvaděč | 13 893 Kč | 16 810 Kč |
| Instalační materiál | 11 883 Kč | 14 378 Kč |
| Rezerva 10 % | 2 578 Kč | 3 119 Kč |
| **Celkem materiál** | **28 354 Kč** | **34 308 Kč** |

Nezahrnuje práci, vnitřní svítidla a výchozí revizi (ČSN 33 2000-6).
