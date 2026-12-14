# Rozvaděč — Chata Johana

Elektroinstalace chaty, TN-C-S. Skříň **Hager Volta 3×12**, přístroje **Eaton**. Dokumentace skutečného zapojení.

## Topologie

```
HDS (fakturační jistič 3×20A)
 └─ přívod zemí (TN-C) ─> RH (Hager Volta 3×12, 35/36 mod.)
     SPD T1+T2 SPBT12-280/3 (TN-C) → rozdělení PEN → jistič 3×B20 → chránič 4P 25A/30mA
```

## RH — osazení

| Řada | Osazení |
|---|---|
| 1 | SPD SPBT12-280/3 · jistič 3×B20 · chránič PFS25/4/003-A · RCBO B16 Zásuvky patro + Z-Rozvaděč (L1) |
| 2 | Z-380V 3×B16 · Sporák 3×B16 · RCBO B16: Myčka + Z-kuchyň (L1), Ohřívač + Z-linka (L2), Vodárna + pračka (L3) |
| 3 | Zas230V Z-SD230-BS (z F1) · RCBO B16 Zásuvky 230V (L1) → B10 SV-Světla, B10 Z-Koupelna · RCBO B16 Zásuvky sklep (L2) → B10 SV-Sklep · RCBO B16 Boiler (L3) |

## Obsah repozitáře

- `rozvaděč_johana.xlsx` — specifikace: Přehled (schéma), Rozvaděč, Popisky
- `rozvaděč_johana.pdf` — tiskový výstup (A4 na šířku); popisky ve skutečné velikosti 17,5 mm/modul, tisknout na 100 %

## Poznámky

- Katalogová čísla označená `ověřit*` (PFS25/4/003-A, PL7-B10/1) potvrdit u distributora.
- Kabely převzaty z projektu 07/2026, ověřit proti skutečnosti.
- Původní projektová verze (07/2026, Schrack) je v historii gitu.
