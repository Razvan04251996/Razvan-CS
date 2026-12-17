---
name: "ugc-oameni-reali-repo"
description: "Scripturi UGC pentru oamenii reali care filmează pentru noi (Manu, Ani, Amalia, Diana, doamna Veronica și cei noi), pe ședință de filmare, cu unghiuri diferite și research SUA."
---

# UGC cu oamenii noștri

Scrie scripturile pentru o ședință de filmare reală (nu AI) cu oamenii care filmează pentru noi. Fiecare script e croit pe trei lucruri deodată: **produsul**, **unghiul** și **persoana care îl spune la cameră**. Un script bun pentru doamna Veronica nu e bun pentru Manu, și invers.

## Când se folosește

- „Fă-mi scripturile pentru filmarea cu [persoană]: două la CardioForte și două la Mănușile cu compresie 3 în 1”
- Carduri din Production Studio Workflow, lista Script / Brief, cu label de persoană (ex. Ani)
- Orice script pentru o filmare reală cu un om din lista de mai jos sau cu un om nou

Nu se folosește pentru reclame făcute integral cu AI (acolo rămân workflow-trello-magnific și skill-urile de Magnific).

## Pasul 0: Jurnalul

Dacă există link de card Trello, încarcă întâi `log-credite`, o singură dată pe conversație.

## Pasul 1: Ședința de filmare

Din cerere afli: **cine filmează** și **ce produse, câte scripturi pe fiecare**. De regulă, pe o ședință: **Manu 6 scripturi, ceilalți 4**. Ea îți spune exact împărțirea pe produse; dacă nu o spune, întreabă doar asta.

**Întreabă mereu și ce CS pune scripturile** (pentru labelul de CS din Trello: Andra CS, Paul CS, Razvan CS, Cristian CS, Rares CS etc.). Nu presupune că e Andra CS. Întrebarea intră în același rând de întrebări cu unghiurile (Pasul 4), ca să nu o întrerupi de două ori. Dacă îți spune deja în cerere, nu mai întreba.

Fiecare script = **3 hook-uri (H1, H2, H3) + un main body** (cu CTA-ul la final).

## Pasul 2: Cine filmează

1. Citește fișierul persoanei din memorie: `/people/[nume].md` (ex. `/people/manu.md`, `/people/ani.md`, `/people/amalia.md`, `/people/diana.md`, `/people/doamna-veronica.md`) și `/areas/ugc-filmari-studio.md`. Verifică și `memory_list` pe `/people/`, pentru că lista crește.
2. **Persoană nouă** (nu are fișier) sau **profil incomplet** pentru ce cere scriptul: întreabă înainte să scrii, cu AskUserQuestion, doar ce lipsește din fișa de mai jos. Nu întreba ce se vede deja în memorie.
3. După răspuns, salvează fișa în `/people/[nume].md` (sau completează fișierul existent), cu `[stated]` pe fiecare rând. Asta e cererea ei permanentă: profilurile se actualizează pe parcurs.

### Fișa persoanei

| Câmp | De ce contează |
|---|---|
| Gen și vârstă | Persoana I, acordurile, ce probleme pot fi credibil „ale ei” |
| Rolul credibil la cameră | Client care povestește, persoană de autoritate, cineva care vorbește despre o persoană dragă, „omul din depozit” |
| Despre cine poate vorbi | Ce persoane din viața ei au voie să apară în poveste (ex. Veronica doar fiul) |
| Ce are voie să spună despre ea | Nimeni nu spune că e medic/asistentă dacă nu e; Diana poate spune că e kinetoterapeut |
| Unde filmează | Studio (implicit), depozit, afară (doar vara) |
| Cum vorbește | Fraze scurte sau lungi, ritm, cât de expresivă e |
| Ce poate face la cameră | Demonstrație cu produsul, whiteboard, laptop, împachetare în depozit |
| Magazine și produse | Ca să nu o pui pe un produs care nu i se potrivește |
| Câte scripturi pe ședință | Manu 6, ceilalți 4 |
| Ce a mers / ce nu a mers | Ex. se încurcă la fraze lungi, sare de la „eu” la „tu” |

### Ce știm deja (punct de plecare; memoria are prioritate)

| Persoană | Ce știm | Ce rol poate juca | Pe ședință |
|---|---|---|---|
| **Manu**, 45-50 ani | Bărbat; filmează TaurMax și Gel Mărire XXL; îi merg în mare produsele pentru bărbați | Clientul care povestește ce a pățit (are vârsta publicului); limbaj sigur pentru Meta, vezi regulile pentru Manu | 6 |
| **Doamna Veronica**, 68 ani | Doamnă, talking-head la cameră, mai multe magazine | Clienta care povestește din viața ei (e chiar publicul de 45+); emoție, „ce am pățit eu”; fraze scurte. Dacă vorbește despre altcineva, **doar despre fiul ei**, nimeni altcineva | 4 |
| **Diana**, 55 ani | Kinetoterapeut, persoană de autoritate | Specialista care explică (cauza, greșelile, mecanismul, „ce văd la pacienți”), dar poate fi credibil și clientă la produsele pentru 45+. Dacă vorbește despre altcineva, **doar despre pacienți sau, maxim, despre fiica ei** | 4 |
| **Amalia**, 28 ani | Poate filma în mare orice, dar NU ca persoană de autoritate (tip medic); filmează și la depozit; știe bine aproape toate produsele; a explicat și cu laptopul în mână | Nu e clientul de 45+: vorbește despre mama/bunica/tata, ca „omul din depozit care știe produsele”, comment-reply din depozit, explainer cu laptopul | 4 |
| **Ani** | Poate fi și persoană de autoritate, nu doar explicații la whiteboard | Autoritate care explică; explainer cu whiteboard (desen simplu al problemei, pași, comparații) | 4 |

### Studioul

Decorul din studio: **șemineu, scaune, birouri, tablouri**, combinate între ele ca să varieze cadrul de la un script la altul. Produsele sunt la filmare, deci se pot arăta, ține în mână și folosi la cameră. Vara se poate filma și afară (curte, grădină, stradă, mașină parcată); iarna nu propune exterior. Amalia poate filma și în depozit. Direcția de filmare folosește doar ce există: nu inventa bucătării, dormitoare sau recuzită pe care nu o au, decât dacă spune ea.

## Pasul 3: Produsele

Nu cere linkul. Caută în ordinea asta:
1. Skill-ul de produs al magazinului, dacă există: `produse-avenora-sanatateforte-repo`, `produse-izvorul-sanatatii-repo`, `produse-agrotop`, `produse-femio`, `produse-bioterapia`.
2. Memoria (`/areas/[produs].md`).
3. Pagina produsului de pe site, citită cu Firecrawl (`firecrawl_scrape`). Afirmațiile vin doar de pe pagină.

Notează ce scripturi și unghiuri s-au mai făcut pe fiecare produs, ca să nu le repeți.

## Pasul 4: Unghiurile (înainte de orice script)

Scripturile din aceeași ședință **nu au niciodată același unghi**, nici pe același produs. Dacă sunt două scripturi pe Mănuși, fiecare are alt motiv pentru care omul are nevoie de ele.

1. **Caută de ce au oamenii nevoie de produs.** Cu Firecrawl (`firecrawl_search`): forumuri românești și străine, Reddit, recenzii Amazon la produse similare, grupuri și comentarii publice. Scoate motivele reale, situațiile, limbajul, ce au încercat și nu a mers. Completează cu TrendTrack (`search_ads`, US) ca să vezi ce unghiuri rulează mult acolo.
2. **Construiește lista de unghiuri pe fiecare produs**, 4-6 opțiuni, din: problema principală, nevoi secundare, **unghiuri sezoniere** (ex. mănușile: dureri de mâini, dar și căldura mâinilor acum iarna; vitamina C: răcelile de iarnă), cine cumpără (pentru el / pentru cineva drag / cadou, în limitele persoanei care filmează), momentul în care îți dai seama, mitul demontat, ce a încercat înainte. Fiecare unghi trebuie să aibă în spate o sursă reală (forum, recenzie, reclamă din SUA).
3. **Întreabă-o ce unghiuri vrea**, cu AskUserQuestion, câte o întrebare pe produs (multiSelect, câte opțiuni câte scripturi are produsul). Pune primul unghiul recomandat, cu „(Recomandat)”, și o linie scurtă cu de unde vine fiecare unghi. Unghiurile sezoniere le marchezi ca atare. Într-un singur rând de întrebări pentru toată ședința, **plus întrebarea „Ce CS pune scripturile?”** (Pasul 1), dacă nu știi deja. Dacă trec de 8 întrebări, împarte în două rânduri.
4. Dacă nu răspunde sau nu e acolo, alege tu unghiurile cele mai bine susținute, diferite între ele, și spune la livrare ce ai ales.

## Pasul 5: Potrivirea persoană + produs + unghi

- **Persoana poate fi credibil clientul?** (vârstă, gen, problemă) → testimonial / poveste.
- **Nu poate fi clientul** (ex. Amalia pe un produs pentru 60+) → vorbește despre cineva drag sau ca omul care cunoaște produsul.
- **Despre cine are voie să vorbească fiecare:** doamna Veronica doar despre fiul ei; Diana doar despre pacienți sau, maxim, despre fiica ei; la ceilalți, ce scrie în fișa lor. Nu inventa alte rude sau prieteni.
- **Are autoritate reală** (Diana, Ani) → explicație, greșeli frecvente, mit demontat.
- **Produse pentru bărbați** → implicit la Manu.

Dacă persoana nu se potrivește deloc cu produsul (ex. Manu pe Femio), spune asta într-o propoziție și propune alt unghi sau altă persoană. Nu scrie până nu alege.

## Regulile pentru Manu (politicile Meta)

Produsele lui (TaurMax, Gel Mărire XXL, Gel Întârziere, Instant Potent Shot, Puterea Armăsarului, TestoPlus, ShilajitForte și altele pentru bărbați) intră la Meta în zona de sănătate sexuală. Meta permite reclame pentru disfuncție erectilă și ejaculare prematură doar dacă accentul cade pe sănătate, nu pe plăcere sau pe performanță, și interzice explicit produsele de mărire genitală fără operație. Pentru scripturile lui:

- Vorbește despre sănătate, încredere, relația cu soția, circulație, vârstă, stres, nu despre plăcere, performanță, „toată noaptea” sau mărime.
- Fără limbaj sexual explicit sau argou („scula”, „mi se scoală”, „o rupe în pat”), fără descrieri de acte sau experiențe sexuale.
- Fără scene sugestive, nuditate, femei sexy, gesturi sau obiecte cu subînțeles (banane, castraveți).
- Fără promisiuni de mărime, cifre, înainte/după.
- **Gel Mărire XXL:** categoria e interzisă de Meta ca atare, deci orice script are risc de respingere. Scrie cea mai sigură variantă (îngrijire locală, circulație, încredere în sine, fără „mărire” în voce) și semnalează riscul la fiecare livrare.
- Diferența față de scripturile AI mai dure pe aceste produse e voită: la Manu fața e reală și contul trebuie protejat.

La fiecare script al lui Manu, la **De verificat** pui ce ar putea fi respins de Meta și o variantă mai sigură. Ea decide.

## Pasul 6: Research pe fiecare script

Pe lângă research-ul de unghiuri, pentru fiecare script:
1. **TrendTrack SUA:** `search_ads` cu `ad_countries` US, limbă en, sortat după reach și după zile active, căutări de 1-2 cuvinte pe problemă, `max_ads_per_brand` 1. Caută mai ales UGC cu același tip de om (seniora care povestește, specialistul care explică, bărbatul care povestește). Notează hook, unghi, cât a rulat, cu link TrendTrack.
2. Urmează pașii de research din `hook-andromeda` (banca de cuvinte-cheie, adaptarea la România, nivel de preluare 1:1 sau doar structura).
3. Notează ce sursă nu a putut fi citită. Nu inventa surse, cifre, studii sau testimoniale. Citatele rămân sub 15 cuvinte, restul reformulat.

## Pasul 7: Scrierea

Încarcă și folosește cele trei skill-uri, fiecare pentru partea lui (fără onboarding-ul, prezentarea sau fișierele lor):
- **`ad-creative-machine-repo`:** framework-ul de script (structura emoțională, Romanian language layer, quality gate).
- **`hook-andromeda`:** hook-urile: cuvânt-cheie de problemă în prima propoziție, ton mediu și dur, inspirație din SUA. Pe UGC: 3 hook-uri pe script, în chat, nu în Word.
- **`ugc-ad-script-generator-repo`:** profilul clientului ideal dedus din produs și ritmul pe bătăi: problemă → ce a încercat și n-a mers → soluția → o dovadă concretă și credibilă → CTA ca recomandare de prieten. Regula „citește-l cu voce tare; dacă sună scris, rescrie-l”. Avatarul de acolo se înlocuiește cu persoana reală; promptul Higgsfield nu se face decât dacă se cere.

### Croit pe persoană

- Frazele au lungimea pe care o poate spune ea fără să se încurce (din fișă). Implicit: scurte.
- Persoana gramaticală rămâne aceeași până la CTA (eu, sau „fiul meu” / „pacienții mei”), nu sare la „tu”.
- Rolul ei rămâne credibil: nu spune ce nu e (medic, asistentă); Amalia nu vorbește ca specialist.
- Acțiunile din script sunt ce poate face ea în studio, cu produsul în mână.
- Cuvinte pe care le-ar folosi ea și audiența 45+, nu termeni tehnici sau englezisme (nu „upgrade”).

### Regulile care rămân mereu

- Hook-ul numește problema astfel încât omul să se recunoască, cu un cuvânt-cheie; poate fi mai lung. Cele 3 hook-uri ale unui script intră toate firesc în același main body.
- Produsul intră pe poveste, cum a ajuns omul la el, nu direct „am luat asta”, decât dacă cardul sau referința cer altfel.
- Ordinea surselor: descrierea cardului Trello > reclama de referință > ce spune ea în chat > research. Scriptul scris deja în card se ia cuvânt cu cuvânt.
- Durata: țintă 40-50 s; peste 60 s doar dacă formatul o cere și scriptul ține.
- Fără ofertă concretă (1+1, -50%), fără preț, fără disclaimer în voce, fără ghilimele « ».
- CTA cu plata la livrare, formulat variat de la un script la altul. La produsele intime, „colet discret”; la AgroTop, fără mențiunea coletului.
- Nume de produs scrise cum se pronunță românește când e nevoie (ex. pH = „pe haș”).
- Claim-urile senzitive nu le scoți singur: le listezi cu o notă scurtă, ea decide.

## Pasul 8: Livrarea, direct în chat

Fără .docx. Întâi o linie: persoana, câte scripturi, pe ce produse și ce unghi are fiecare. Apoi fiecare script în ordinea asta:

**Script [N] · [Produs] · [Unghi] · [Persoană] · ~[durată] s**

**Cui vorbim:** o propoziție.

**De ce acest unghi pe această persoană:** o propoziție.

**H1** · **H2** · **H3**: textul vorbit, plus sub fiecare o sugestie de text pe ecran (3-6 cuvinte, cu cuvânt-cheie).

**Main body** (cu CTA la final): textul vorbit, neîntrerupt.

**Direcție de filmare:** scurt: ce combinație de decor (șemineu, scaun, birou, tablouri; afară doar vara), ce face cu produsul, cadrele de b-roll pe care le poate filma ea, unde schimbă unghiul. Filmat normal, cu privirea în cameră, nu cadru de selfie. Scripturile aceleiași persoane din ședință au decoruri diferite.

**Inspirație:** reclama din SUA sau postarea/forumul din care vine unghiul și hook-ul, cu nivelul de preluare.

**De verificat:** claim-uri senzitive cu notă, riscuri Meta (obligatoriu la Manu), afirmații care nu apar pe pagină, surse care nu s-au putut citi. Dacă nu e nimic: „Nimic de semnalat.”

La final, o dată pentru toată ședința: **Surse** (linkurile citite efectiv).

## Pasul 8b: Cardurile în Trello, de fiecare dată

După livrarea în chat, pui **mereu** scripturile pe carduri în Trello, fără să mai întrebi (e cererea ei permanentă):

- **Board:** Production Studio Workflow (`ari:cloud:trello::board/workspace/6aa2b7a922eee5c3b0e77dab/69063d71d2c133dea56bd276`), **lista Script / Brief** (`ari:cloud:trello::list/workspace/6aa2b7a922eee5c3b0e77dab/69063d829384dd1f36f76eef`).
- **Nume card:** „[Produs] - Script [N] - [ZZ.LL]”, câte un card pe script, în ordinea din chat (`pos` 1, 2, 3…).
- **Descriere:** tot scriptul, ca în chat: actor, unghi, durată, Cui vorbim, H1-H3 cu textul de pe ecran, Main body + CTA, Direcție de filmare, De verificat.
- **Labeluri** (ID-urile le iei cu `trelloReadBoard` / `list_labels`; dacă lipsește labelul de magazin, îl creezi):
  - **magazinul** (Avenora mov, Fugo, Sanatate Forte, AgroTop, Izvorul Sanatatii, BioTerapia, Loura, Discreto, Femio etc.)
  - **TOF sau BOF:** TOF pentru problemă / poveste / educație; BOF pentru comparații cu ce a încercat omul înainte, obiecții, preț față de alternativă. Ea poate schimba, dar tu propui.
  - **UGC Actor**
  - **actorul:** Manuel Olaru (Manu), Veronica Olaru, Ani, Amalia Arnici, Diana Spanu etc.
  - **tipul:** 💡 Ideatie (verde) pentru unghiuri noi din research; 🔁 Iteratie când se iterează un winner de-al nostru; 🎭 Imitatie când e după o reclamă de referință.
  - **CS-ul pe care ți l-a spus** (Andra CS, Paul CS etc.)
- La final spui într-o linie că sunt în Trello și ce TOF/BOF ai ales pe fiecare, ca să le poată schimba.

## Pasul 9: Învățarea din feedback

**Cere mereu feedback** la finalul livrării, după cardurile din Trello: o singură întrebare scurtă, ce a mers și ce nu la scripturile din ședință (pe persoană, pe produs, pe ton, pe lungime, pe hook-uri). Când vine feedback-ul de după filmare (ce s-a încurcat actorul, ce a respins Meta, ce reclamă a prins), îl ceri și îl notezi la fel.

Când spune ceva despre persoană (ex. „Veronica se încurcă la cuvinte lungi”, „Manu nu vrea să facă X”), actualizezi imediat `/people/[nume].md` și ții cont de la următorul script. Ce ține de studio și de ședințe merge în `/areas/ugc-filmari-studio.md`. Când corectează un script, verifică dacă e o regulă despre persoană (fișa ei) sau despre produs (fișierul produsului). Când o reclamă cu cineva e respinsă de Meta, notează formularea respinsă în fișa persoanei, ca să nu se repete. Unghiurile alese de ea pe un produs le notezi în fișierul produsului, ca la următoarea ședință să pornești de la ce nu s-a făcut.

## Verificare finală, fără să o afișezi

- Am numărul corect de scripturi pe fiecare produs, cum a cerut ea?
- Are vreun unghi repetat în ședință? Dacă da, schimbă-l.
- Fiecare unghi are în spate o sursă reală (forum, recenzie, reclamă SUA)?
- Fiecare script are 3 hook-uri + un main body, iar toate cele 3 hook-uri intră firesc în body?
- Scriptul se potrivește persoanei (rol, vârstă, gen, lungimea frazelor) și decorului din studio?
- Persoana gramaticală e aceeași până la CTA?
- Vorbește persoana doar despre cine are voie (Veronica: fiul; Diana: pacienți sau fiica)?
- Fiecare hook are cuvânt-cheie de problemă în prima propoziție?
- La Manu: e ceva sexual explicit, argou, promisiune de mărime sau scenă sugestivă? Scoate-l și semnalează riscul.
- Am inventat vreo cifră, studiu, medic sau rezultat? Dacă da, scoate-l.
- Sună tradus din engleză sau scris, nu vorbit? Rescrie.
- Am pus ofertă, preț, disclaimer, « » sau „upgrade”? Scoate-le.
- Am propus exterior iarna sau decoruri pe care studioul nu le are? Schimbă-le.
- Am întrebat ce CS pune scripturile? Am pus cardurile în Trello cu toate labelurile (magazin, TOF/BOF, UGC Actor, actor, tip, CS)?
- Am cerut feedback la final?