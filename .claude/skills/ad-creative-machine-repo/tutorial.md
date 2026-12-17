# Ad Creative Machine — Tutorial

## Ce este?

Ad Creative Machine generează reclame complete pentru e-commerce: scripturi video, concepte vizuale statice și copy Meta. Primești materiale gata de dat la editor/filmare/designer.

Default e piața românească (limba română, plata la curier, livrare 24-48h), dar se adaptează la orice piață.

---

## PRIMUL LUCRU: Folderul de produse

Skillul își ține toată memoria într-un folder numit `products/`. Fără el, pornești de la zero de fiecare dată.

### Sesiune nouă? Așa faci:

1. **Deschide Cowork / Claude**
2. **Selectează folderul** care conține `products/` (de la sesiunea anterioară)
3. **Cere ce ai nevoie** — skillul vede automat ce produse ai și ce date existente sunt

Dacă nu selectezi folderul, skillul nu are cum să știe că ai deja cercetare făcută. Va porni de la zero.

### Prima dată? Nu ai niciun folder?

Nu e nicio problemă. Spune-i skillului ce produs ai + competiția, și el creează totul de la zero. La final, salvează folderul `products/` undeva sigur pe calculator (Downloads, Desktop, Google Drive — oriunde).

### Ce e în folderul `products/`?

```
products/
  tuia-max/                    ← Un folder per produs
    product_brief.md           ← Date produs, mecanism, poziționare
    competitor_intel.md        ← Analiza competiției
    winning_angles.md          ← Ce funcționează (competiție + ale tale)
    losing_angles.md           ← Ce NU funcționează (nu se repetă)
    ad_history.md              ← Istoric reclame create
    market_research.md         ← Cercetare piață, obiecții, sezonalitate
    outputs/                   ← Toate materialele creative
      tuia-max-scripturi-2026-04-05.md
      tuia-max-scripturi-2026-04-05.docx
```

Fișierele se actualizează automat:
- Dai reclame noi de la competiție → se adaugă la `competitor_intel.md`
- Dai date de performanță → se actualizează `winning_angles.md`
- Dai date de eșec → se adaugă la `losing_angles.md`
- Generezi scripturi noi → se adaugă la `ad_history.md`

---

## Cum începi

### Produs nou — analiză completă

Dă-i:
- Un link de produs (sau o descriere)
- Reclamele competiției (transcripturi, linkuri, screenshoturi)
- Linkul landing page-ului competitorului

Exemplu:
> Produsul meu: agrotop.ro/tuia-max
> Competitorul: maestrulcasei.ro/conivita
> Reclamele lor: [paste transcripturi]
> Vreau analiză completă, cercetare profundă

### Am deja date (sesiune anterioară)

Dacă ai selectat folderul cu `products/`:
> Mai vreau 5 scripturi pe hook-ul UGC pentru Tuia Max

Sau:
> Am date de performanță noi: Script 3 a avut CTR 4.2%, Script 7 a avut 1.1%
> Iterează pe câștigătoare

---

## Ce poate face

| Cerere | Ce primești |
|--------|-------------|
| **Analiză completă** | Cercetare + 10+ scripturi |
| **Scripturi rapide** | 3-5 scripturi gata de filmat |
| **Cercetare competiție** | Analiză per-reclamă, goluri exploatabile |
| **Scripturi volum** | 5-10+ scripturi pe un angle sau mai multe |
| **Statice / Carousel** | Concepte vizuale cu direcție creativă |
| **Copy Meta** | Primary text + headline + description |
| **Iterează câștigătoare** | Analiză de ce a mers + variații |
| **Variații de hook** | 8-10 hook-uri diferite pe același script |
| **Explorează un angle** | 8-12 variații pe un singur angle |
| **Retargeting** | Scripturi pt audiență caldă / fierbinte / cumpărători anteriori |

---

## Formatul scripturilor

Scripturile sunt formatate pentru editor/creator. Textul vorbit e principal și neîntrerupt. Notele vizuale sunt grupate la final.

```
## Script 1: "Tuia Max — Fertilizantul nu e de ajuns"
Angle: Mecanism biostimulator | Hook: #12 Contrarian | Duration: 35s
Notă strategică: Primul script care introduce conceptul de biostimulare vs fertilizare.

---

[0:00-0:03] HOOK
Dacă tot dai cu fertilizant și tuia tot se îngălbenește... nu e vina ta.

[0:03-0:08] REFRAME
Problema e că fertilizantul doar hrănește pe dinafară. Tuia ta nu e flămândă — e blocată.

[...continuă...]

[FINAL] CTA
Comandă Tuia Max acum. Plătești la curier când primești coletul.

---
Visual & Production Notes:
- [0:00-0:03] Close-up tuia îngălbenită
- [0:03-0:08] Split screen fertilizant vs tuia
- [FINAL] Product shot cu link
Notă de producție: UGC feel, filmat în curte reală, bărbat 40-50 ani.
```

**Ce înseamnă Angle / Hook / Duration?** Sunt termeni de marketing în engleză (nu românește). Angle = unghiul/abordarea reclamei. Hook = ce oprește scroll-ul. Duration = durata scriptului.

---

## Cercetare profundă vs rapidă

La fiecare produs nou, skillul te întreabă:

> "Vrei cercetare rapidă sau profundă?"

**Rapidă:** Lucrează cu ce i-ai dat și generează scripturi direct.

**Profundă:** Caută pe Google, forumuri, conținut organic, recenzii. Învață cum vorbește audiența. Scripturile ies mult mai bine.

Recomandare: prima dată pe un produs, **mereu profundă**.

---

## CTA — Cum funcționează

Skillul NU pune automat "garanție 30 de zile" sau alte claim-uri în CTA. Verifică mai întâi pe pagina de produs ce oferă efectiv produsul, și construiește CTA-ul pe baza a ce face audiența să dea click — nu copiază orbește pagina de produs.

Dacă produsul tău are garanție, o pune. Dacă nu, reframează altfel (social proof, ușurință plată la curier, timeline rezultate).

---

## Modificatori

Poți adăuga la orice cerere:
- `+profund` — mai mult volum și cercetare mai profundă
- `+AI producție` — prompturi complete pt generare video/vizual AI
- `+mecanism` — focus pe scripturi care explică mecanismul
- `+focus [angle]` — concentrează-te pe un singur angle
- `+riscant` — variații mai curajoase/contrariene

---

## Flux tipic de lucru

```
Sesiune 1: Selectezi folder → Analiză completă (produs nou + competiție)
    ↓                         → Salvezi folderul products/
Sesiune 2: Selectezi ACELAȘI folder → Rezultate test → Iterează pe câștigătoare
    ↓
Sesiune 3: Script Factory (volum pe angle-urile câștigătoare)
    ↓
Sesiune 4: Variații de hook (pe scriptul #1)
    ↓
Sesiune 5: Retargeting (audiență caldă/fierbinte)
    ↓
Sesiune 6: Explorează angle nou (sau management oboseală)
```

Cu fiecare sesiune, skillul devine mai deștept pentru produsul tău — dar DOAR dacă selectezi folderul corect la început.

---

## Checklist anti-greșeli

- [ ] Ai selectat folderul cu `products/` la începutul sesiunii?
- [ ] Ai dat cercetare profundă la primul produs?
- [ ] Ai dat reclamele competiției (nu doar link-ul)?
- [ ] Ai salvat folderul `products/` la final undeva sigur?
- [ ] Când ai date de performanță, le-ai dat skillului? (CTR, CPA, ROAS)
- [ ] Când un script NU a mers, i-ai spus? (se adaugă la losing_angles)
