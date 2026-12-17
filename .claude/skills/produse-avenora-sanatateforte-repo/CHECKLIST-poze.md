# Checklist poze (per produs)

Legenda: [x] am poza + documentat in knowledge.md · [ ] lipseste
Numele pozelor sunt standardizate (`NN-descriere`). Vezi inventarul exact in fiecare `produse/<COD>/poze/README.md`.

| Produs | Fata/Exterior | Spate | Lateral | Componente/detalii | In-use (45+) | Ambalaj |
|--------|:---:|:---:|:---:|:---:|:---:|:---:|
| MAG Centura | [x] exterior | [x] interior-magneti | [ ] | [x] tije-spate + velcro | [ ] | [ ] |
| POST Corector | [x] | [x] spate-X | [ ] | [x] banda-X-tesuta | [ ] | [ ] |
| LIMF Aparat | [x] | [x] | [ ] | [x] unitate-control + captuseala | [ ] | [x] cutie (3 poze) |
| TENS Tensiometru | [x] produs-fata | [x] in-toc | [ ] | [x] ecran/cablu USB-C + toc | [ ] | [x] cutie (6 poze) + manual |
| MAN Manusi | [x] dos | [x] palma | [x] unghi | [x] degete taiate + dungi cupru | [ ] | [ ] |
| COL Colagen | [x] | [x] fata-unghi | [ ] | [x] capsule (deschis) | [ ] | [ ] |
| VEN Crema | [x] borcan + cutie | [x] spate ingrediente | [ ] | [x] textura galbena | [ ] | [x] cutie |

## Stadiu documentare knowledge.md
- [x] Toate cele 7 produse documentate 1:1 din poze reale + oferta/claims de pe pagina.
- Corectii aplicate: TENS = tensiometru **de incheietura** (nu de brat); VEN = ingrediente reale de pe eticheta (acid salicilic + melaleuca + borneol, nu propolis/camfor).

## Ce mai lipseste (prioritati)
- Poze **In-use** (persoana reala 45+, pozitie naturala) - lipsesc la TOATE. Cele mai utile pentru reclame (statice si video).
- Poze **Lateral** la MAG, POST, LIMF, COL, VEN.
- **Ambalaj** la MAG, POST, MAN.
- COL: eticheta ingrediente citita 1:1; cutie (daca exista).
- Logo-uri PNG transparent in `assets/logos/` (Avenora, Sanatate Forte).

Pasul practic urmator: strange pozele lipsa (vezi `GHID-FOTO-depozit.md`), pune-le in `produse/<COD>/poze/` cu nume `NN-descriere`, actualizeaza `knowledge.md` + README-ul folderului. Apoi skill-ul le foloseste automat ca referinta la orice generare (statica sau video).
