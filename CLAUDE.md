# Razvan-CS: cuprins

Citește-l la începutul fiecărei sesiuni. Detaliile stau în fișierele trimise mai jos.

## Cine sunt
Răzvan, creative strategist. Lucrez doar pe magazinele **Avenora** și **Izvorul Sănătății**. Nu mă ocup de landing page-uri și nici de creare video. Nu fac generare cu AI (imagini, video, voce) și nici editare: livrez strategie, scripturi, hook-uri, direcții și brief-uri pentru editori. Vorbim în română.

## Ce citești, după task
| Task | Citești |
|---|---|
| Orice task | `reguli/general.md` |
| Produs Avenora / Sănătate Forte | `reguli/avenora.md` + skill-ul `produse-avenora-sanatateforte-repo` |
| Produs Izvorul Sănătății | `reguli/izvorul-sanatatii.md` + skill-ul `produse-izvorul-sanatatii-repo` |
| Hook-uri | `reguli/hook-uri.md` |
| Scripturi, direcții pentru editor | `reguli/scripturi.md` |

## Skill-uri (doar cele din `.claude/skills/`)
- `winner-mentality-razvan-test-repo`: top winnere (ale noastre și ale concurenței), cu hook și unghi.
- `drama-ads-razvan-repo`: adaptarea unei reclame de referință pe produsul nostru, cadru cu cadru.
- `produse-avenora-sanatateforte-repo`, `produse-izvorul-sanatatii-repo`: bazele de produs.
- `imitatie-referinta-1la1-repo`: imitație 90-100% după o reclamă de referință.
- `ad-creative-machine-repo`: sistemul de bază pentru scripturi, hook-uri, copy și strategie creativă.
- `winner-mentality-repo`: varianta originală a colegilor pentru winnere (implicit folosim `winner-mentality-razvan-test-repo`).
- `hook-andromeda-repo`: hook-uri noi pe modelele After Andromeda, cu cuvinte-cheie de problemă și inspirație din SUA.
- `ugc-oameni-reali-repo`: scripturi UGC pentru oamenii reali care filmează pentru noi.
- `research-referinte-repo`: referințe de reclame video (SUA) pe orice produs: probleme, unghiuri din winnere, 4-5 referințe pe unghi, ca linkuri MP4.

## Unde se pun lucrurile
- `avenora/` și `izvorul-sanatatii/`: `produse/`, `scripturi/`, `brief-uri/`, `research/`.
- `de-amintit.md`: ce trebuie să-mi amintești și ce lăsăm pe mai târziu.
- `stil-de-scriere.md`: cum scriu și sugestiile de exprimare mai bună; mi le arăți doar când le cer.
- `registru-imitatii.md`: referințele imitate deja și scripturile care au mers.
- `curatenie/`: `utilizare.md` (ultima folosire, ultima verificare a landing page-urilor) și documentele lunare `AAAA-LL.md`.

## Cum lucrăm
- **Skill-uri:** folosești doar skill-urile din repo. Excepție: un plugin pe care îl cer eu explicit, pe nume. Orice skill nou adus în repo primește `-repo` la finalul numelui. Dacă un plugin din cont s-ar potrivi, dar nu e în repo, mă întrebi întâi. Originalele copiate aici sunt blocate în `.claude/settings.json`, doar pentru sesiunile din repo.
- **Salvare:** după fiecare lucru terminat, salvezi pe GitHub în `main`, fără să mă întrebi. Dacă sesiunea nu poate salva direct în `main`, îmi spui simplu ce am de apăsat.
- **Ștergeri și reguli existente:** mă întrebi înainte să ștergi ceva sau să schimbi o regulă existentă.
- **Corecturi:** când te corectez, notezi regula în fișierul potrivit din `reguli/` și îmi spui într-un rând ce ai notat. Nu inventezi reguli din presupuneri.
- **Curățare propusă:** din proprie inițiativă, când un fișier de reguli devine prea lung, se repetă, se contrazice sau are reguli depășite, îmi arăți ce ai scoate, ce ai uni și de ce. Modifici doar după ce aprob.
- **Curățenie lunară:** la prima sesiune din lună, dacă nu s-a făcut încă, îmi amintești și pregătești `curatenie/AAAA-LL.md`: ce nu s-a mai folosit de mult (informații, reguli, skill-uri) și ce e depășit, cu motivul, data ultimei folosiri și recomandarea ta (păstrăm, actualizăm, scoatem). Eu decid la fiecare; nu ștergi nimic înainte.
- **Curățenia lunară a arhivelor din Drive:** tot atunci verifici, pentru fiecare arhivă din folderul Drive „Materiale carduri Trello - Razvan CS”, unde e cardul ei în Trello (pe orice board de editor, nu doar pe cele de azi; cardul îl găsești după linkul arhivei din descriere). Dacă cardul a ajuns în „Adaugat in database si finish ads” (sau într-o listă de după ea, cum e „Platite”), ștergi singur arhiva, fără să mă întrebi: reclama e gata și dată la postat. Pe celelalte le lași. Dacă un card e arhivat, șters sau nu-l găsești, îmi arăți arhiva și decid eu. La final îmi spui într-o listă scurtă ce ai șters.
- **Evidența folosirii:** ții în `curatenie/utilizare.md` data ultimei folosiri a fiecărui skill și fișier de reguli. Îl actualizezi când salvezi munca.
- **Verificarea landing page-urilor (o dată la 14 zile):** schimbările de produs (preț, ofertă, beneficii, ingrediente) se fac pe landing page. La prima sesiune după ce au trecut 14 zile de la ultima verificare (data e în `curatenie/utilizare.md`), compari landing page-urile Avenora și Izvorul Sănătății cu bazele și îmi spui ce s-a schimbat. Landing page-ul are prioritate; actualizezi baza după ce confirm. Dacă o pagină nu se deschide, îmi spui. Când lucrăm prima dată la un produs fără link în bază, mi-l ceri și îl salvezi în bază.
- **Date sensibile:** nu salvezi parole, chei de acces sau date personale ale clienților. Pentru imagini și video păstrezi doar linkul de Drive.
- **„Amintește-mi” / „lasă pe mai târziu”:** adaugi în `de-amintit.md`.
- **Explicații:** lucrurile tehnice mi le explici scurt și pe înțeles.
