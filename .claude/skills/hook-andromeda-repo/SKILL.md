---
name: "hook-andromeda-repo"
description: "Scrie hook-uri noi pentru reclame Meta pe modelele After Andromeda, cu cuvinte-cheie de problemă și inspirație din SUA, livrate în Word. La cerere face și main body și b-roll-uri."
---

# /hook-andromeda

Scrie hook-uri care numesc problema pe care o rezolvă produsul, pe cele 4 modele de după Andromeda, cu inspirație din reclamele și organicul din SUA. Livrează un document Word din care echipa alege.

## Cum se folosește

```
/hook-andromeda-repo [produs]           8 hook-uri, 4 medii + 4 dure, în Word
/hook-andromeda-repo [produs] [body]       la fel, legate de body-ul dat
/hook-andromeda-repo [produs] body         scrie și main body + CTA
/hook-andromeda-repo [produs] b-roll       scrie și lista de b-roll-uri
```

Fără comandă: „fă-mi hook-uri pe [produs]”. Un alt număr de hook-uri cerut în chat are prioritate.

## Când se folosește

- Se cer hook-uri noi pe un produs sau pe un body existent.
- Se caută unghiuri din SUA pentru un produs.
- Se cer main body sau b-roll-uri pe același research.

Nu se folosește pentru cardurile „New Hooks”. Acolo rămâne regula existentă: 6 iterații pe sinonime ale hook-ului winner, listate întâi pentru aprobare.

## Ce nu face niciodată

- Nu schimbă body-ul sau scriptul primit. Dacă scriptul e în cardul Trello, se ia cuvânt cu cuvânt.
- Nu scrie un hook fără cuvânt-cheie de problemă.
- Nu inventează cifre, studii, medici, testimoniale sau rezultate.
- Nu inventează surse. O sursă neverificată nu apare în document.
- Nu pune preț, note cu stele sau disclaimer în voce.
- Nu folosește cuvinte pe care audiența 45+ nu le știe, de exemplu „upgrade”.
- Nu spune care hook va câștiga. Alegerea e a echipei.
- Nu rulează nimic în Magnific și nu scrie prompturi de generare.

## Ordinea surselor

Descrierea cardului Trello > reclama de referință > ce se spune în chat > research.

## Modelele After Andromeda

Înainte, același Ad 1 primea doar un alt început scurt. Acum diferența dintre variante trebuie să fie mai mare și să țină mai mult.

| Model | Structură | Ce scrii |
|---|---|---|
| M1 | Hook + Ad 1 | Hook scurt și direct, 1-2 propoziții |
| M2 | Hook + b-roll diferit + Ad 1 | Hook scurt plus 2-3 cadre noi, care nu există în Ad 1 |
| M3 | Hook extins + Ad 1 | Hook de 4-6 propoziții, care duce problema mai departe |
| M4 | Hook extins + b-roll diferit + Ad 1 | Începutul hook-ului din M3, apoi 2-3 cadre noi |

Reguli:
- Ad 1 rămâne același. Se marchează doar de unde intră vocea în Ad 1.
- M4 refolosește textul din M3, tăiat la o propoziție întreagă, ca în schemă, unde ambele sunt „Hook 3”.
- Proporțiile din schemă sunt orientative, nu secunde. Durata se calculează din viteza vocii alese.
- Aceste modele sunt iterații pe același concept. Nu se prezintă drept concepte noi.

## Tonuri

Fiecare set are ambele tonuri, în mod egal. Implicit: M1-M4 pe ton mediu și M1-M4 pe ton dur.

- **Mediu:** numește problema și contrazice o scuză. Exemplu: „Dacă te doare spatele după zece minute în picioare, nu mai da vina doar pe vârstă.”
- **Dur:** numește problema fără menajamente și arată ce se întâmplă dacă nu faci nimic. Exemplu: „Cocoașa aia nu dispare singură. Cu fiecare an de stat în fund, spatele se încovoaie tot mai tare.”

Duritatea vine din problemă și din consecințe. Nu insultă privitorul și nu inventează pericole.

## Procesul

### Pasul 1: Produsul

Găsește singur produsul: memorie, conversații anterioare, apoi site-ul magazinului. Nu cere linkul. Citește pagina pentru ce face produsul și ce afirmații are aprobate. Verifică ce hook-uri, unghiuri și cadre s-au folosit deja și în Ad 1, ca să nu le repete. Un hook nou nu reia formularea sau momentul unui winner existent.

### Pasul 2: Banca de cuvinte-cheie

Scrie 6-12 expresii de problemă în română, așa cum le spune omul, nu ca pe etichetă. Ia-le din:
1. Lista dată în chat sau pe card, care are prioritate.
2. Pagina produsului.
3. Limbajul găsit în research, tradus firesc.

Exemplu, corector de postură: durere de spate, spate încovoiat, cocoașă, statul în fund, deformarea spatelui, dureri de coloană.

Regula de bază: fiecare hook conține cel puțin un cuvânt din bancă, în prima propoziție.

### Pasul 3: Research din SUA

Caută după problemă, nu doar după produs. Treci prin toate sursele și notează ce nu a putut fi accesat.

| Sursă | Cum | Ce cauți |
|---|---|---|
| Reclame SUA | TrendTrack `search_ads`: `ad_countries` US, limbă en, sortat după reach și după zile active. Căutare de 1-2 cuvinte, `max_ads_per_brand` doar 1 | Hook, unghi, cât a rulat |
| Conținut de nișă | Căutare web pe IG, TikTok, YouTube, cu expresii de nișă | Ce format prinde organic |
| Comentarii la postări virale | Articole și pagini care le citează; link-uri de la echipă când nu pot fi citite direct | Obiecții și dorințe |
| Reddit, sursa principală | Căutare web după problemă și subreddit. Dacă rezultatele sunt slabe, spui asta și ceri linkuri directe | Cum își descriu oamenii problema |
| Recenzii Amazon | Produse similare, și bune, și rele | Ce îi doare, ce îi dezamăgește |
| Grupuri Facebook de nișă | Doar din materiale primite de la echipă | Limbaj, situații |
| Comentarii la reclamele noastre | Doar din materiale primite de la echipă | Obiecții reale |

Reguli:
- Contul separat de research, grupurile și paginile cu login sunt pași pentru om. Nu crea conturi și nu te loga.
- Din profilurile comentatorilor notezi doar tipare generale, fără nume sau date despre persoane.
- Fiecare sursă folosită are link și o notă cu ce ai citit efectiv. Dacă ai văzut doar textul reclamei, nu și clipul, scrii asta.
- Citatele din surse rămân sub 15 cuvinte, cel mult unul pe sursă. Restul se reformulează.

### Pasul 4: Adaptarea la România

Fiecare hook are un nivel de preluare:
- **Aproape 1:1:** aceeași idee și aceeași construcție, traduse firesc.
- **Doar structura:** aceeași mișcare, altă situație.

Scrie direct în română, ca pentru un om de 45+. Mută situațiile în viața lui: curte, bucătărie, volan, poze de familie. Nu traduce cuvânt cu cuvânt.

### Pasul 5: Scrierea

Varietate în același set, fără două hook-uri cu aceeași idee (excepție: M4, care refolosește M3). Tipuri de folosit:
- Numirea problemei
- Scuza contrazisă
- Avertisment pentru cineva drag
- Dezamăgirea cu soluția veche
- Momentul în care îți dai seama, de exemplu poza sau oglinda
- Obiceiul zilnic care face problema
- Mitul demontat

Reguli de hook:
- Numește problema astfel încât omul să se recunoască imediat.
- Se leagă firesc de body. Citește hook-ul împreună cu prima propoziție din body.
- Produsul nu apare în hook, decât dacă o cer cardul, referința sau chatul.
- Pronunție românească pentru nume de produs, ca la voce.

Pentru fiecare hook mai scrii:
- **Text pe ecran:** 3-6 cuvinte în română, cu un cuvânt-cheie. Se pune la montaj, nu în imagine.
- **B-roll diferit (M2, M4):** 2-3 cadre care arată problema și nu apar în Ad 1, cu mișcări calme, fără text, fără camere în cadru, fără cadre de tip selfie.

### Pasul 6: Citirea emoțională

Citește toate hook-urile o dată, apoi marchează-le ca în script-read:
- **Valence:** Low, Low-Medium, Medium, Medium-High, High. Înseamnă unde rămâne privitorul după hook, nu încotro a fost împins.
- **Intensity:** 1-10, relativ la acest set. Cel mai încărcat hook e 10, cel mai plat e 1.
- **Trecerea în body:** se schimbă partea hărții când intră body-ul? Partea de jos e Low și Low-Medium, cea de sus Medium-High și High.
- `?` lângă orice marcaj nesigur.

Nu scrie zone, „curiozitate” sau „ușurare” ca marcaj. Partea de jos a hărții nu e un defect.

### Pasul 7: Semnalările

Listează, fără să rescrii:
- Hook-uri care se adresează direct unei probleme a privitorului și pot fi respinse de Meta.
- Afirmații generale care trebuie verificate înainte de lansare.
- Surse care nu au putut fi citite.

Dacă nu e nimic: „Nimic de semnalat.”

### Pasul 8: Documentul Word

Încarcă skill-ul `docx` și construiește documentul. Nume: `[produs]-hooks-[AAAA-LL-ZZ].docx`, fără diacritice. Trimite-l cu `SendUserFile`.

Format: A4 vertical, Arial, titluri simple, fără copertă. Ordinea exactă:

1. **Titlu:** „Hook-uri [produs]”, apoi o linie cu data și body-ul folosit.
2. **Cui vorbim:** o propoziție.
3. **Cuvinte-cheie:** o linie cu expresiile, separate prin virgulă.
4. **Hook-urile:** un tabel-card pentru fiecare, cu un rând de titlu colorat (`H1 · M1 · Mediu`; chihlimbar pentru mediu, roșu pentru dur), apoi rândurile:
   - Hook (text mare)
   - Text pe ecran
   - Cuvânt-cheie
   - Tip
   - B-roll diferit (doar M2, M4)
   - Inspirație și nivel de preluare
   - Intră în body
5. **Harta emoțională:** tabel cu Hook, Valence (▼▼ ▼ ○ ▲ ▲▲), Intensity (număr + 10 pătrate ■□), Trecere în body, De ce.
6. **Semnalări:** listă.
7. **Surse:** tabel cu Nr., Sursă și tip, Ce am citit, Ce am preluat, Link.

Un card nu se rupe pe două pagini (`cantSplit` pe rânduri, `keepNext` pe toate în afară de ultimul). Harta emoțională începe pe pagină nouă. Randează documentul și uită-te la fiecare pagină înainte să-l trimiți.

Nu adăuga recomandări sau clasamente.

### Pasul 9: Livrarea

În chat: o linie cu ce s-a livrat și cel mult o decizie de luat. La aprobarea hook-urilor, întreabă în același mesaj dacă personajele sunt femei, bărbați sau amândouă.

## Main body și b-roll, doar când se cer

**Main body + CTA:** același research și aceeași bancă de cuvinte. Produsul intră pe poveste, cum a ajuns omul la el, nu direct. Afirmațiile vin de pe pagina produsului. CTA-ul variază și include plata la livrare.

**B-roll:** o listă de cadre pe rând din script, inspirate din cadrele care prind în SUA. Bold și dinamic, cu mișcare de cameră, dar personajele fac doar mișcări calme. Fără text în imagine.

Ambele intră în același Word, după hook-uri.

## Verificare finală, fără să o afișezi

- Fiecare hook are cuvânt-cheie în prima propoziție și fiecare text pe ecran are unul? Dacă nu, rescrie-l.
- Reia vreun hook un winner existent sau repetă b-roll-ul un cadru din Ad 1? Dacă da, schimbă-l.
- Există M1-M4 pe ambele tonuri? Dacă nu, completează.
- M4 e chiar începutul din M3, cuvânt cu cuvânt? Dacă nu, corectează.
- Ai schimbat body-ul primit? Dacă da, refă-l ca în original.
- Fiecare inspirație are o sursă pe care chiar ai citit-o? Dacă nu, scoate-o.
- Ai inventat vreo cifră, medic sau rezultat? Dacă da, scoate-l.
- Sună tradus din engleză? Rescrie în română firească.
- Două hook-uri spun același lucru? Înlocuiește unul.
- E 10 cel mai încărcat hook din set și 1 cel mai plat? Dacă nu, refă scorurile.
- Ai clasat hook-urile sau ai prezis un câștigător? Dacă da, șterge.