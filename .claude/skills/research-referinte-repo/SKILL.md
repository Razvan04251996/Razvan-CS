---
name: "research-referinte-repo"
description: "Research de reclame video de referință (SUA) pe orice produs Avenora sau Izvorul Sănătății: probleme → unghiuri din winnere → referințe ca linkuri MP4, 4-5 pe unghi. TrendTrack pentru reclamele reale, Upspring pentru cele animate. Doar video, niciodată statice. La /research-referinte-repo sau când Răzvan cere referințe de reclame pe un produs."
---

# Research de referințe pe produs

Face DOAR referințe de reclame. Nu face research complet de produs (avatar, piață): acela se face în alt chat. Se oprește după livrarea referințelor; Răzvan alege ce duce mai departe.

## Reguli fixe
1. Doar reclame **video**. Niciodată statice (imagine, carusel).
2. Referințele se dau **în chat**, ca linkuri directe **MP4**. Nu se salvează în fișier.
3. Nu se începe căutarea până nu a răspuns Răzvan la toate întrebările de la pasul 3.
4. Credite Firecrawl: peste 50 pe cerere, se spune costul estimat și se așteaptă OK-ul. TrendTrack: se spune la final cât s-a consumat.
5. Unghiurile se numesc după regula de mai jos. Etichete abstracte nu.

## Regula de denumire a unghiurilor
- **Numele = scena de intrare**, 2-5 cuvinte concrete, ceva ce se poate filma (obiect, loc, persoană, moment). Ex.: „Frigiderul de la 10 seara”, „Trusa de insulină a mamei”, „Fiica comandă pentru mama”.
- Fără cuvinte abstracte în nume: frică, vină, emoție, mecanism, sceptic, poveste.
- **Ideea** (ce crede omul la final) stă într-un rând separat, sub nume.
- Un unghi nou primește nume doar după ce s-a verificat că nu există deja unul cu aceeași idee în fișierul de unghiuri al produsului.
- Formatul (real, claymation, 3D) NU e unghi: e ambalajul. Același unghi poate fi făcut în orice format.

## Fișierul de unghiuri
`<magazin>/unghiuri/<produs>.md` (ex. `izvorul-sanatatii/unghiuri/berberina.md`). Pentru fiecare unghi: nume, idee, problema de care ține, cine l-a propus (Răzvan / Claude), status (netestat / în test / merge / nu merge). Fără linkuri de referințe. Se citește la pasul 1; unghiurile noi se adaugă doar după ce Răzvan le aprobă.

## Pașii

### Pasul 1. Produsul
1. Identifici produsul și magazinul. Citești baza de produs (`produse-avenora-sanatateforte-repo` sau `produse-izvorul-sanatatii-repo`), cu secțiunea de compliance.
2. Verifici `<magazin>/research/` și `reguli/<magazin>.md`. Dacă research-ul e marcat incomplet (ex. Berberină), îi spui.
3. Citești fișierul de unghiuri al produsului, dacă există.
4. Dacă baza nu are linkul landing page-ului, îl ceri și îl salvezi în bază.

### Pasul 2. Problemele clientului
1. Îi dai problemele existente (din bază și research), fiecare cu limbajul clientului și intensitatea.
2. Îl întrebi de fiecare dată: **facem pe problemele existente, sau caut și probleme noi?**
3. Dacă vrea probleme noi: research MIC pe comentarii, forumuri, Reddit (ex. ScrapeCreators prin Firecrawl), cu costul estimat înainte. Nu e research de produs.

### Pasul 3. Răzvan alege tot (într-un singur mesaj de întrebări)
1. Ce probleme intră.
2. Câte unghiuri vrea și câte referințe pe unghi (implicit propui **4-5 pe unghi**, ca să aibă material pentru 4-5 variații de test ale aceluiași unghi). Totalul de referințe.
3. Ce stiluri: reale, animate, claymation, 3D, Pixar etc. și în ce proporție.
4. Piața (implicit SUA).
5. Produse identice sau doar aceeași problemă și soluție.

### Pasul 4. Descoperirea unghiurilor din winnere
1. Pe problemele alese, treci rapid prin winnerele din piață:
   - **TrendTrack** `search_ads`: `media_type: video`, `ad_countries: {include:["US"]}`, `status: all`, `sort_by: reach`; semnale de winner: reach mare, `duplicates` mari (multe variante = scalat), `daysRunning` mare. Transcrierea e în `content.transcript`.
   - **Upspring** (Firecrawl `alexandria_library_read`, provider `upspring`, capability `ads/search`, options `{q, countries:"US", limit:50, include:"media"}`, 25 credite/căutare): câmpul `one_line` spune stilul.
2. Grupezi winnerele pe unghiuri și îi arăți: numele unghiului (după regulă), ideea, câte winnere îl folosesc, cât de scalate sunt. Marchezi ce e deja în fișierul de unghiuri și ce e nou. Unghiul folosit de mulți = validat de piață; unghiul pe care nu-l face nimeni = oportunitate, dar mai riscant.
3. Răzvan alege unghiurile. Abia apoi treci la pasul 5.

### Pasul 5. Căutarea referințelor
1. **Reale → TrendTrack**, sortate după reach și duplicates.
2. **Animate → Upspring** (singura sursă care spune stilul). Apoi le cauți și în TrendTrack (după brand / text), ca să verifici performanța și să iei MP4-ul durabil (`medias.trendtrack.io`). Dacă nu e în TrendTrack, rămâne MP4-ul din Upspring (`storage.googleapis.com/.../tmp/`) și spui că poate expira.
3. Câte 4-5 referințe pe fiecare unghi: aceeași idee, dar diferite prin hook, personaj sau format.
4. Fără duplicate între unghiuri. Doar video.

### Pasul 6. Verificarea
Deschizi fiecare MP4 (ex. `curl -s -o /dev/null -w '%{http_code}' -r 0-0 <url>`, 200/206 = merge). Ce nu merge, înlocuiești.

### Pasul 7. Livrarea (în chat, fără fișier)
1. Grupat pe unghiuri (a, b, c), cu numele unghiului și ideea într-un rând.
2. Sub fiecare unghi, referințele numerotate: brand, stil (real / animat / claymation...), hook scurt, link MP4.
3. Marchezi referințele „apropiate” (alt organ / altă problemă, dar același format) și promisiunile care nu se copiază (verifică compliance-ul din baza de produs).
4. La final: sursele folosite și creditele consumate (Firecrawl și TrendTrack).
5. Propui adăugarea unghiurilor noi în fișierul de unghiuri; le adaugi doar după aprobare.
6. **Te oprești aici.**
