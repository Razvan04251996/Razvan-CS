# Reguli de brand (asset-uri comune)

Asset-uri folosite la generare pentru un look consecvent. Cand sunt disponibile, incarca-le in Higgsfield (`media_upload_widget`) si referentiaza-le in prompt.

## Sanatate Forte (MAG, POST, LIMF, TENS, MAN)
- **Logo:** cruce medicala + flacara/frunza in degrade teal, wordmark "SANATATE FORTE". `assets/logos/sanatate-forte.png` — DE ADAUGAT (PNG transparent).
- **Culori (HEX) — extrase din logo:**
  - PRIMAR (teal-verde, wordmark "SANATATE"): **#1C9E8C**
  - ACCENT (mint/cyan stralucitor, "FORTE" + varful crucii): **#2FD9C3**
  - INCHIS (teal profund, flacara + umbre, degrade): **#0C3B38**
  - MID (teal de legatura in degrade): **#16B79F**
  - Fundal recomandat: alb #FFFFFF sau teal foarte inchis #082C2A.
- **Logica degrade:** crucea si flacara curg de la **#2FD9C3 (sus, deschis)** spre **#0C3B38 (jos, inchis)**.
- **Fonturi:** titlu = sans-serif bold, condensat, majuscule (gen Montserrat/Poppins ExtraBold); "FORTE" cu spatiere mare intre litere (tracking). _Confirma fontul exact de pe site._

## Avenora (COL, VEN)
- **Logo:** wordmark "Avenora" cu litera **A** stilizata + frunzulite. Pe ambalaje apare **auriu pe negru**. `assets/logos/avenora.png` — DE ADAUGAT (PNG transparent).
- **Culori (HEX) — brand master:**
  - PRIMAR (negru/onyx): **#0B0B0B**
  - ACCENT (auriu/honey, logo pe ambalaj): **#C9A24A**
  - Auriu deschis (highlight faguri): **#E3C36A**
- **Accente pe game de produs (variaza per produs):**
  - **VEN (Venin de albine):** negru #0B0B0B + auriu #C9A24A + galben-miere **#F4C430** (textura cremei galbene). Borcan ambra ~ **#9C4A1E**.
  - **COL (Colagen Forte):** violet **#4E2A84** (degrade pana la #6E3CB0) + verde-lime galon **#C9E04A** + alb text.
- **Fonturi:** wordmark = serif/elegant cu A custom; titlu produs = sans-serif bold. _Confirma fontul exact de pe site._

> Logo-urile in PNG transparent inca lipsesc fizic in `assets/logos/` — culorile sunt extrase vizual din logo-urile trimise (eyeballed). Cand pui PNG-urile, skill-ul le poate incarca in Higgsfield ca referinta directa.

## Badge-uri reutilizabile (`assets/badge-uri/`)
- "1+1 GRATIS"
- "REDUCERE X%"
- "STOC LIMITAT"
- "LIVRARE GRATUITA" (daca e cazul)

## Iconuri trust (`assets/trust/`)
- Livrare 24-48h
- Retur garantat
- Plata ramburs (cash on delivery)
- ANPC / SOL
- Certificari reale: **Prüfengel GmbH** (pentru MAG) — logo + nr. licenta.

## Reclame winner proprii (pentru ton vizual)
Pune 2-3 exemple proprii (sau linkuri TrendTrack) in `template-uri/` ca referinta de ton vizual.
