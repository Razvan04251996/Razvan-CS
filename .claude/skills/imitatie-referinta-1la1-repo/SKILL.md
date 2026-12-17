---
name: "imitatie-referinta-1la1-repo"
description: "Imitație 90-100% după o reclamă de referință: analiză la 30 fps, script cu schimbare minimă pe produsul nostru, customer journey cu cadre din referință, voce și melodie."
---

# Imitație 1:1 după o reclamă de referință

El dă un video de referință (MP4, link TrendTrack/Facebook/Drive) care se poate imita 90-100%. Tu îl analizezi în detaliu și livrezi un brief SCURT pentru editor. Principiul de bază: **nu rescrii reclama, o muți pe produsul nostru.** Tot ce se poate păstra rămâne; se schimbă doar ce trebuie.

Brief-ul se livrează **direct în chat** (în faza de test). Fără .docx. Cadrele se trimit ca imagini (SendUserFile), câte una pe pas.

## 0a. Check: a mai fost făcută referința CU ACEST SKILL? (PRIMUL pas, înainte de orice analiză)
Înainte să descarci sau să analizezi video-ul, verifici dacă referința a mai fost imitată **cu acest skill (imitatie-referinta-1la1)** și îl anunți pe el. Contează DOAR folosirile din acest skill. Dacă referința a fost folosită în alt skill sau flux (drama-ads, analiza-referinta-vizual-brief, imitatii-referinte-brief-trello, iterații, Pășunea de Reclame, carduri făcute de alții), NU contează ca „făcută” și nu o pomenești.
1. Scoți identificatorii referinței: id-ul reclamei din Facebook Ad Library (`?id=<id>`), id-ul din TrendTrack (`facebook_<id>`), hash-ul/numele MP4-ului (din URL-ul backblazeb2), brandul și produsul din referință. Dacă el a dat doar MP4-ul, găsești reclama în TrendTrack ca la 2b ca să ai și id-ul.
2. **Trello:** cauți (trelloSearch) după id-ul reclamei și hash-ul MP4, pe toate board-urile (cardul poate fi mutat la editori), inclusiv carduri arhivate/terminate. Iei în calcul DOAR cardurile făcute cu acest skill: au label-ul „Brief cu imagini” și descrierea începe cu linkurile de referință. Un card fără „Brief cu imagini” e din alt flux și îl ignori.
3. **Memorie:** te uiți DOAR în lista „Referințe făcute cu imitatie-referinta-1la1” din fișierul sistem-imitatie-referinte (vezi 2b). Fișierele de produs nu contează pentru check.
4. **Conversații:** conversation_search după id/hash, dar iei în calcul DOAR conversațiile în care s-a rulat acest skill (se recunosc după brief-ul cu cadre etichetate „SE RESPECTĂ” / „ORIENTATIV” și „Ce păstrăm obligatoriu”). Restul le ignori.
5. Îi spui rezultatul ÎNAINTE să te apuci:
- **A mai fost făcută cu acest skill** → îi dai cardul (nume, link, dată, produsul pe care s-a făcut, coloana în care e) și îl întrebi cu AskUserQuestion ce faci: „Continui pe alt produs”, „Continui oricum pe același produs”, „Mă opresc”. Nu începi analiza până nu răspunde.
- **Nu a mai fost făcută cu acest skill** → îi spui într-un rând („Referința nu a mai fost făcută cu acest skill.”) și mergi mai departe fără să aștepți. Nu pomenești dacă a fost folosită în alte fluxuri.
- **Același brand, altă reclamă făcută cu acest skill** → îi spui într-un rând ce ai găsit și mergi mai departe.
În modul volum faci check-ul pentru toate referințele la început, îi dai lista (făcută / nefăcută) și întrebi o singură dată doar pentru cele deja făcute; pe celelalte le începi.

## 0. Produsul
De obicei ți-l dă el. Dacă nu, propui tu 1 produs (+ o alternativă) și motivul în 2-3 rânduri, apoi mergi mai departe pe propunerea ta, marcând clar că e o propunere.
Încarci OBLIGATORIU skill-ul de produs al magazinului (produse-avenora-sanatateforte-repo, produse-bioterapia, produse-izvorul-sanatatii-repo, produse-femio, produse-agrotop) și citești datele, claim-urile permise și interdicțiile. Linkul produsului nu îl ceri, îl găsești.

## 0b. Mod volum (mai multe referințe deodată)
Când el dă mai multe referințe (un rând = link + produs; dacă lipsește produsul, îl propui ca la pasul 0):
- Întâi check-ul de la 0a pentru tot lotul.
- Le faci pe rând, fiecare complet (analiză, brief în chat, cadre, zip), fără să aștepți răspuns între ele.
- Maxim 3-4 referințe într-o conversație, pentru că analiza vizuală consumă mult. Pe restul i le spui la final, ca să le continue într-o conversație nouă.
- La final pui o singură dată check-ul de la 2b pentru tot lotul, apoi creezi toate cardurile.

## 1. Analiza referinței (o faci, nu o livrezi pe toată)
Lucrezi în propriul folder (ex. /home/claude/ref). Video descărcat cu curl (TrendTrack e pe backblazeb2, merge).

```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact v.mp4
mkdir -p f30 && ffmpeg -v error -i v.mp4 -vf fps=30,scale=270:-2 -q:v 5 f30/%05d.jpg      # toate cadrele la 30 fps
ffmpeg -v error -y -i v.mp4 -vf "fps=2,scale=180:-2,drawtext=text='%{pts\:hms}':x=4:y=4:fontsize=14:fontcolor=yellow:box=1:boxcolor=black,tile=8x2" -q:v 4 sheet_%02d.jpg
ffmpeg -v error -i v.mp4 -ac 1 -ar 16000 a.wav
```
- **Tăieturi:** diferența medie dintre cadrele consecutive din f30 (OpenCV, gri). Peste ~18 = tăietură sau tranziție. Numeri cadrele și vezi ritmul.
- **Vizual:** citești TOATE foile sheet_*.jpg. Notezi: format (UGC, 3D, talking-head, VO peste b-roll), personaj/mascotă, locuri, unghiuri, mișcări de cameră, tranziții, textul de pe ecran (cum arată subtitrarea), unde apare produsul, unde e om real.
- **Script:** faster-whisper „small”, int8. ATENȚIE: `av.open` dă eroare pe `metadata_errors` — dai audio-ul ca numpy (wave → int16 → float32/32768). Verifici transcrierea cu subtitrarea de pe ecran (Whisper greșește nume: „Cavanine” era „Caffeine”, a sărit „Made in Denmark”).
- **Audio:** librosa (pip install librosa --break-system-packages). Spectrograma ca imagine (o citești): vocea (bărbat/femeie din armonice), patul muzical (bas continuu, pian, beat), whoosh-uri la tranziții, unde se schimbă muzica. Chroma pe bucăți ca să vezi tonalitatea (minor = tensiune/mister, major = luminos). Spui cinstit că melodia e dedusă din analiză și el o poate confirma ascultând.

## 2. Ce livrezi (ordinea fixă)

**Produs ales** (1-2 rânduri, de ce).

**Ce păstrăm obligatoriu** — 3-5 puncte: lucrurile din care vine forța reclamei (format, mascotă, ordinea dezvăluirilor, ritmul, tipul de dovadă). Scurt.

**Scriptul, două coloane:** originalul tradus fidel în română | scriptul nostru. Tabel pe beat-uri (un rând = o frază). Fiecare schimbare marcată cu **bold** în coloana noastră și cu motivul ei scurt într-o a treia coloană (produs / ingrediente / audiență / regulă de magazin / ofertă). Rândurile neschimbate au „—” la motiv.
Reguli de schimbare:
- Păstrezi structura frazei, ordinea și lungimea. Nu „îmbunătățești”.
- Nu înmuia din prudență frazele referinței care nu țin de produs. Ele rămân traduse fidel (ex. „asta nu e îmbătrânire”, „are o rezolvare anume, pe care cei mai mulți doctori nu o pomenesc”, „Cercetătorii au arătat că...”, „nu are o doză destul de puternică”, „Nu repară ce e stricat”, „trebuie să rezolvi X”). Dacă un claim e riscant, îl lași ca în referință, îl marchezi cu ⚠ și pui varianta mai sigură în coloana de motiv. El decide.
- NU adaugi nimic ce nu e în referință: fără comparații („ca o plasă”, „acolo unde crema nu ajunge”), fără vârste sau cifre noi („după 30 de ani”), fără beneficii în plus (dacă referința vorbește doar de piele, nu pomenești articulațiile).
- La ingrediente traduci exact ce spune referința despre ingredientul ei și pui ingredientul nostru în locul lui: unde ajunge („ajunge în stratul profund al pielii”), ce face („ajută pielea să fie mai elastică”), cât e de studiat („unul dintre cele mai studiate ingrediente pentru piele”). Nu schimbi tipul afirmației (ex. „foarte studiat” nu devine „îl are corpul tău”).
- Dacă produsul nostru are mai puține ingrediente decât referința, păstrezi numărul de beat-uri, iar fiecare beat spune ce spunea în referință (ex. peptida care „ajută pielea să arate vizibil mai netedă” devine „gheara-diavolului ajută pielea să arate vizibil mai netedă”).
- Unde trebuie reformulat (cauza, mecanismul), folosești exprimări noi, nu aceleași formule folosite des pe produs (ex. nu mereu „corpul face tot mai puțin colagen”). Copiezi forma frazei din referință (ex. „X încetinește cu timpul și Y se adună în interior” → „colagenul se rărește cu timpul și se fac goluri în interior”).
- Dovezile rămân ca în referință, ca formă și ca adresare (dacă referința spune „cele mai multe femei”, rămâne „cele mai multe femei”; termenele în săptămâni, nota cu stele și „de la peste X femei” rămân). Schimbi doar cifrele care nu sunt ale noastre (garanția 45 → 30 de zile; nota → nota de pe site-ul nostru, ex. 4,8 la ColagenForte; nr. de femei cum spune el) și numele/originea produsului („ColagenForte, fabricat în România”).
- Schimbi doar: numele și introducerea produsului, ingredientele, audiența (tineri → 45+), cifrele care nu sunt ale noastre, „made in X”, monede, locuri americane.
- Respecți compliance-ul magazinului (claim-uri permise, cuvinte interzise). Fără ofertă concretă (1+1, -50%) dacă nu e în referință; fără ghilimele « »; fără cuvinte pe care audiența nu le știe. Numele produsului pronunțat românește.
- **Fără înjurături, nicăieri:** nici în script, nici în hook-uri, nici în textul de pe ecran. Nici cele „ușoare”: fără „dracu”, „naiba”, „la naiba”, „na dracu”, fără „mama lui” și fără cuvinte vulgare despre corp. Dacă referința are înjurături, nu le traduci fidel, ci pui o exprimare românească populară, cu aceeași forță și aceeași emoție, pe gustul audienței de 45+. Schimbarea se marchează cu **bold** și motivul „fără înjurături”. Variezi exprimările, nu pui mereu aceeași. Repere:
  - surpriză / neîncredere („WTF”, „what the hell”, „holy shit”): „Ce Dumnezeu?!”, „Măi să fie!”, „Asta-i bună!”, „Nu-mi vine să cred!”, „Ce minune e asta?”, „O, Doamne!”
  - necaz / enervare („damn”, „dammit”, „shit”): „Fir-ar să fie!”, „Vai de capul meu!”, „Na, belea!”, „Ei, poftim!”, „Aoleu!”
  - când ceva e prost („it sucks”, „it's crap”): „e jale”, „e vai de capul lui”, „nu face nici cât o ceapă degerată”, „e bun de aruncat”
  - când ai dat de necaz („I'm screwed”, „f***ed up”): „am dat de belea”, „aș fi rămas cu buza umflată”, „s-a dus totul de râpă”, „am pus-o de mămăligă”
  - când ceva te scoate din fire („pissed off”): „m-a scos din sărite”, „m-a apucat năduful”, „mi-a sărit muștarul”
  - entuziasm („hell yeah”, „this shit works”, „badass”): „Așa da!”, „păi când ți-am zis!”, „minunea asta chiar merge”, „e tare de tot”
  - la produsele pentru bărbați și cuplu (TaurMax, Discreto), unde referința e vulgară despre erecție, citești fișierul de memorie taurmax-expresii și iei de acolo metaforele tradiționale, de la țară („nu-i mai cântă cocoșul”, „și-a pus pușca-n cui”, „steagul stă în bernă”, „i s-a stins focul în sobă”) sau replicile de soție fără cuvinte vulgare. Metaforele tradiționale trec cel mai ușor la aprobarea Meta. Cele agresive le ești cu ochii pe ele și le marchezi cu ⚠.
- **Fără înjurături, nicăieri:** nici în script, nici în hook-uri, nici în textul de pe ecran. Nici cele „ușoare”: fără „dracu”, „naiba”, „la naiba”, „na dracu”, fără „mama lui” și fără cuvinte vulgare despre corp. Dacă referința are înjurături, nu le traduci fidel, ci pui o exprimare românească populară, cu aceeași forță și aceeași emoție, pe gustul audienței de 45+. Schimbarea se marchează cu **bold** și motivul „fără înjurături”. Variezi exprimările, nu pui mereu aceeași. Repere:
  - surpriză / neîncredere („WTF”, „what the hell”, „holy shit”): „Ce Dumnezeu?!”, „Măi să fie!”, „Asta-i bună!”, „Nu-mi vine să cred!”, „Ce minune e asta?”, „O, Doamne!”
  - necaz / enervare („damn”, „dammit”, „shit”): „Fir-ar să fie!”, „Vai de capul meu!”, „Na, belea!”, „Ei, poftim!”, „Aoleu!”
  - când ceva e prost („it sucks”, „it's crap”): „e jale”, „e vai de capul lui”, „nu face nici cât o ceapă degerată”, „e bun de aruncat”
  - când ai dat de necaz („I'm screwed”, „f***ed up”): „am dat de belea”, „aș fi rămas cu buza umflată”, „s-a dus totul de râpă”, „am pus-o de mămăligă”
  - când ceva te scoate din fire („pissed off”): „m-a scos din sărite”, „m-a apucat năduful”, „mi-a sărit muștarul”
  - entuziasm („hell yeah”, „this shit works”, „badass”): „Așa da!”, „păi când ți-am zis!”, „minunea asta chiar merge”, „e tare de tot”
  - la produsele pentru bărbați și cuplu (TaurMax, Discreto), unde referința e vulgară despre erecție, citești fișierul de memorie taurmax-expresii și iei de acolo metaforele tradiționale, de la țară („nu-i mai cântă cocoșul”, „și-a pus pușca-n cui”, „steagul stă în bernă”, „i s-a stins focul în sobă”) sau replicile de soție fără cuvinte vulgare. Metaforele tradiționale trec cel mai ușor la aprobarea Meta. Pe cele agresive le marchezi cu ⚠, ca el să decidă.
- Ce nu poți verifica pe pagină marchezi cu ⚠ ca el să confirme.

**Hook-uri:** H1 = hook-ul referinței adaptat (schimbare minimă + cuvântul-cheie al problemei, inclusiv zona corpului vizată). H2 și H3 = ACEEAȘI IDEE ca H1 (aceeași afirmație, aceeași negație, același unghi), spusă cu alte cuvinte și altă construcție a frazei, nu unghiuri noi. Toate trebuie să se lege fix de prima frază din body. Formulări naturale și complete, nu telegrafice (corecțiile lui: „de la kilograme în plus”, nu „de la kilograme”; „fac ca pielea de pe picioare să îți atârne”, cu verbul problemei spus explicit, nu „îți lasă pielea”).

**Customer journey** — pașii prin care e trecut omul, în ordinea referinței (ex. hook → ce se întâmplă de fapt → ce s-a încercat → cauza ascunsă → soluția → transformarea → dovada reală → așteptări → dovadă socială → garanție/CTA; câți are referința, nu o listă fixă). La fiecare pas DOAR: „Pas N. Nume” + imaginea pasului (și MP4-ul, dacă are) + „Ce schimbăm:” (ce diferă față de referință, scurt; „nimic” dacă e identic). Fără explicații despre ce simte omul. FĂRĂ secunde.

**Cadrele:** câte o imagine pe pas, făcută cu scriptul de mai jos. Fiecare cadru are etichetă:
- **SE RESPECTĂ** = unghiul camerei, încadrarea, decorul și poziția personajului se refac la fel; se schimbă doar ce scrie la pas (produsul, ingredientele, vârsta oamenilor).
- **ORIENTATIV** = se ia doar ideea (ce se întâmplă), editorul alege cum o arată.
Explici asta în brief de fiecare dată (până se obișnuiesc editorii), cu textul lui: „Cadrele sunt atașate pe card (Pas 01 - Pas N, plus X clipuri de mișcare). Pe fiecare cadru vei avea scris „se respectă” și „orientativ”, mai jos ai ce înseamnă fiecare: SE RESPECTĂ (verde) = refaci același unghi de cameră, aceeași încadrare, același decor și aceeași poziție a personajului; schimbi doar ce scrie la „Ce schimbăm”. ORIENTATIV (portocaliu) = iei doar ideea, alegi tu cum prezinți vizualul.” Unde contează o mișcare de cameră sau o tranziție (intrare în piele, zoom, tunel), tai și un MP4 scurt din referință pentru pasul respectiv.

**Voce:** DOAR cum o facem noi (nu descrii referința): cine vorbește (personajul/mascota sau naratorul), gen și vârstă, cum vorbește (calm/agitat, alert/rar — descris prin comparație ușor de înțeles, ex. „ca o prezentatoare de documentar”, „ca o vecină care povestește”, NU cuvinte pe secundă), intonația (unde urcă, unde face pauză, ce cuvinte apasă), emoția, accent (de la țară sau neutru). NU scrii indicații despre cum se rostește numele produsului.

**Muzică:** DOAR ce punem noi: tipul (trist / fericit / dramatic / misterios / motivațional / suspans), dacă și unde se schimbă, cât de tare stă sub voce (mereu mai încet sub voce).

**SFX:** secțiune separată, pe rândul de sub muzică, doar dacă există efecte (whoosh, bliț sonor etc.) și unde apar. Nu le amesteci cu muzica.

**Direcții generale:** avatarele (tineri → 45+, cum arată, femei/bărbați după publicul reclamei), mascota/personajul care rămâne, fără text generat pe imagini, subtitrarea, textul pe ecran doar în română. NU scrii că e voiceover, NU scrii că folosim produsul nostru în locul celui din referință și NU scrii de unde își iau editorii produsul sau cum arată flaconul/ambalajul (sunt de la sine înțelese). Câteva rânduri. Nu specifici durata reclamei.

## 2b. Cardul Trello (când el cere)
**Check înainte de card (obligatoriu).** Dacă el aprobă scriptul fără nicio modificare (ex. „da”, „e ok”, „pune cardul”), înainte să creezi cardul îl întrebi cu AskUserQuestion: „Ai lăsat scriptul nemodificat pentru că e bun sau pentru că n-ai stat să-l modifici?”, cu opțiunile „E bun așa” și „N-am stat să-l modific”. În modul volum întrebi o dată pentru tot lotul, iar el poate răspunde și per card.
- „E bun așa” → creezi cardul și notezi în memorie (fișierul sistem-imitatie-referinte) că scriptul l-a mulțumit: tipul de referință, produsul și cum ai făcut schimbările, ca reper pentru următoarele.
- „N-am stat să-l modific” → creezi cardul, dar NU notezi nimic în memorie despre cum vrea scriptul și nu îl folosești ca reper.
- Dacă el a modificat scriptul în chat, nu mai întrebi. Modificările lui sunt reperul și se notează ca atare.

**Registrul de referințe (obligatoriu, după fiecare card creat).** Indiferent de răspunsul la întrebarea de mai sus, adaugi referința în fișierul de memorie sistem-imitatie-referinte, la secțiunea „Referințe făcute cu imitatie-referinta-1la1” (o creezi dacă nu există): id Facebook Ad Library, id TrendTrack, hash MP4, brand, produsul nostru, linkul cardului, data. Un rând pe referință. Pe lista asta se bazează check-ul de la 0a.

Board „Razvan Tomuta - Creative Strategist” (Razvan CS), coloana „Task-uri Claude”, pus sus. Nume: „[Produs] - Imitație [ce e în referință] [problema] - [zi.lună]”. Descrierea începe OBLIGATORIU cu ambele linkuri de referință: (1) linkul reclamei (Facebook Ad Library `https://www.facebook.com/ads/library/?id=<id>`, sau TrendTrack/Drive dacă el l-a dat) și (2) linkul direct la MP4. Dacă el a dat doar MP4-ul, găsești singur reclama în TrendTrack (search_ads pe brand, filtrat pe media video și durata clipului; Media URL-ul trebuie să aibă același hash ca MP4-ul primit), iar din ad id-ul ei (`facebook_<id>`) faci linkul de Facebook Ad Library. Niciodată link de Trello ca referință. Apoi link produs, apoi brief-ul final: Ce păstrăm obligatoriu / Hooks / Main body / CTA (text curat, fără tabelul cu motive) / Customer journey (explicația etichetelor + Pas N + „Ce schimbăm”) / Voce / Muzică / SFX / Direcții generale. Label-uri: 🎭 Imitatie, Brief cu imagini, magazinul (ex. Avenora), Razvan CS, problema (ex. Riduri Piele), etapa de funnel (ex. TOF), Pentru postat. „Brief cu imagini” se pune pe ORICE card făcut cu acest skill (unde se copiază referința); dacă label-ul nu există pe board, îl creezi (culoare blue) înainte să-l atașezi. NU pui Organic și Brief scurt pe cardurile de imitație. Tool-ul Trello nu poate atașa fișiere: faci din prima o arhivă .zip cu toate cadrele și clipurile (ex. „[Produs] cadre imitatie [referinta].zip”), i-o trimiți și îi spui să le tragă pe card.

## 3. Scriptul pentru cadre
Faci `pasi.json` (în folderul de lucru):
```json
[{"pas":"Hook: ...","cadre":[{"t":1.0,"tag":"SE RESPECTĂ"}]},
 {"pas":"Intrăm sub piele","cadre":[{"t":3.75,"tag":"ORIENTATIV"},{"t":4.5,"tag":"SE RESPECTĂ"}],"clipuri":[{"de_la":3.0,"pana_la":5.5}]}]
```
Alegi momente clare (nu în mijlocul unei tranziții, decât dacă tranziția e ideea). Apoi:
```bash
mkdir -p /home/claude/tools && cat > /home/claude/tools/cadre_pasi.py <<'EOF'
import sys,json,subprocess,os
from PIL import Image,ImageDraw,ImageFont
vid,spec,out=sys.argv[1:4]; os.makedirs(out,exist_ok=True)
F="/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"
fh,ft=ImageFont.truetype(F,30),ImageFont.truetype(F,22)
COL={"SE RESPECTĂ":(22,140,60),"ORIENTATIV":(225,140,20)}
W=360
for n,p in enumerate(json.load(open(spec)),1):
    tiles=[]
    for i,fr in enumerate(p["cadre"]):
        tmp=f"{out}/_t.jpg"
        subprocess.run(["ffmpeg","-v","error","-y","-ss",str(fr["t"]),"-i",vid,"-frames:v","1","-q:v","2",tmp],check=True)
        im=Image.open(tmp).convert("RGB"); im=im.resize((W,int(im.height*W/im.width)))
        cv=Image.new("RGB",(W,im.height+80),"white"); cv.paste(im,(0,80)); d=ImageDraw.Draw(cv)
        d.rectangle([0,0,W,80],fill=COL[fr["tag"]])
        d.text((12,8),f"Cadrul {n}.{i+1}",font=fh,fill="white"); d.text((12,46),fr["tag"],font=ft,fill="white")
        tiles.append(cv)
    h=max(t.height for t in tiles); head=70
    sheet=Image.new("RGB",(W*len(tiles)+12*(len(tiles)+1),h+head+12),(30,30,30))
    ImageDraw.Draw(sheet).text((14,18),f"Pas {n}. {p['pas']}",font=fh,fill="white")
    for i,t in enumerate(tiles): sheet.paste(t,(12+i*(W+12),head))
    sheet.save(f"{out}/Pas {n:02d}.jpg",quality=88); os.remove(f"{out}/_t.jpg")
    for c in p.get("clipuri",[]):
        subprocess.run(["ffmpeg","-v","error","-y","-ss",str(c["de_la"]),"-to",str(c["pana_la"]),"-i",vid,"-c:v","libx264","-preset","veryfast","-crf","23","-an",f"{out}/Pas {n:02d} miscare.mp4"],check=True)
print("ok")
EOF
python3 -I /home/claude/tools/cadre_pasi.py v.mp4 pasi.json brief
```
Trimiți toate fișierele din `brief/` într-un singur SendUserFile, apoi scrii brief-ul în chat.

## 4. Verificare înainte de livrare
- Ai pus fiecare frază din referință în tabel? Nimic sărit, nimic adăugat fără motiv.
- Fiecare schimbare are motiv; fiecare claim e pe pagina produsului sau e marcat ⚠.
- Cuvintele interzise ale magazinului nu apar.
- Nicio înjurătură (nici „naiba”, „dracu”) în script, hook-uri sau textul de pe ecran.
- Fiecare pas din customer journey are cel puțin un cadru; etichetele sunt explicate.
- Fără secunde în customer journey și fără durată în brief.
- Nicio comparație, cifră sau beneficiu care nu e în referință.
- H2 și H3 au aceeași idee ca H1.