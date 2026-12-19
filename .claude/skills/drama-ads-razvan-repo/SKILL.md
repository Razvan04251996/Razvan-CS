---
name: "drama-ads-razvan-repo"
description: "Adapteaza o reclama de referinta (TrendTrack/Drive/Facebook) pe produsul nostru: analiza video cadru cu cadru, script pas cu pas, hook-uri, audio, brief intern si brief pentru editorul AI."
---

# Drama ads Razvan - adaptarea unei reclame de referinta pe produsul nostru

Se foloseste cand el trimite o reclama de referinta (de obicei din SUA) si vrea aceeasi idee si acelasi format, mutate pe un produs de-al nostru. Raspunsurile sunt in romana. Scripturile, hook-urile si analizele se dau direct in chat, nu ca fisier .docx.

## Regula de lucru cu el

El conduce. Cand spune ca are intrebari si ca iti spune el cand treci la actiune, raspunzi doar la intrebari si nu produci nimic pana nu iti da drumul. Cand iti da optiuni de ales, propui variante si il lasi pe el sa aleaga. Cand corecteaza un rand, schimbi doar randul acela si iti dai pasii modificati, nu rescrii tot.

## Pasul 1. Descarci videoul

Din link-ul TrendTrack iei media URL-ul reclamei (scan_ad) si descarci MP4-ul in workspace. Il trimiti si lui daca cere. Daca nu se poate descarca, ii ceri fisierul.

## Pasul 2. Analizezi videoul cadru cu cadru

1. Verifici cate cadre pe secunda are videoul. Il analizezi la frame rate-ul lui real, cadru cu cadru (el cere 30fps; daca videoul e la 24fps, analizezi toate cadrele la 24 si ii spui, fiindca la 30 ar iesi doar cadre dublate).
2. Detectezi toate taieturile (schimbarile de scena) si numeri cadrele si durata medie pe cadru.
3. Faci planse cu cate o imagine din fiecare cadru si te uiti la toate, ca sa intelegi stilul, personajele, metaforele vizuale, textul de pe ecran si unde apare produsul.
4. Masori miscarea din fiecare cadru (apropiere, departare, glisare stanga/dreapta, fix) comparand inceputul cu finalul cadrului. Chiar daca sunt poze statice, montajul are de obicei zoom-uri si miscari de camera, si tiparul lor trebuie inteles.
5. Extragi vocea si o transcrii (faster-whisper; daca biblioteca de audio da eroare, ii dai audio-ul ca array numpy). Compari transcrierea cu subtitrarile de pe ecran si corectezi numele gresite.
6. Asculti si audio-ul: cine vorbeste (barbat/femeie, varsta aproximativa, ton, cat de repede, cate cuvinte pe minut), daca exista muzica (ce gen, cat de tare fata de voce, unde se schimba) si unde sunt efecte sonore.

## Pasul 3. Ii explici cum e facuta reclama

Spui pe scurt, fara tabele:
- formatul, stilul vizual si personajele;
- montajul: cat tine un cadru, ce miscari se repeta, cum sunt facute cadrele de titlu, subtitrarile;
- audio-ul: vocea, muzica, efectele sonore;
- la drama ads: cum e aplicat PAS (problema, agitare, solutie), prin ce stari trece privitorul scena cu scena si ce tehnici se folosesc (vezi sectiunea "Drama ads si structura PAS");
- scriptul pe bucati, cu rolul fiecarei bucati. Exemplu de tipar (Resilia): hook scurt la subiect + problema grava + explicat ca pentru un copil de 5 ani; pasul unu = o poveste reala, socanta, cu data, loc si om, care stabileste regula; pasul doi = o descoperire sau un secret; pasul trei = anatomie cu o cifra, din care ies semnele; pasul patru = greseala pe care o face toata lumea, intr-o imagine simpla; pasul cinci = originea ingredientului si transformarea lui; pasul sase = produsul, langa variantele care nu au ce trebuie (nu X, nu Y); transformarea pe saptamani; revenire la povestea de la inceput; CTA cu urgenta.

## Drama ads si structura PAS

Drama ad = reclama-poveste care arata ca un scurt-metraj. Produsul apare tarziu (la Resilia, pe la 3:44 din 5:48), dupa ce omul a fost trecut prin frica, speranta, esec si revelatie. Structura de baza e PAS, jucat in scene, nu spus.

### PAS pe scurt

- **P - Problema:** durerea in cuvintele omului, nu de marketing. Sta aproape mereu in hook, ca sa opreasca doar pe cei care o au.
- **A - Agitarea:** aici se castiga reclama. Problema doare mai tare pe straturi: consecinte, emotie si viata (ce pierzi, cine te vede), esecuri anterioare ("ai incercat X si Y"), cauza ascunsa ("nu e vina ta"), timp ("devine mai greu cu fiecare luna"). Fara agitare, produsul pare "inca un supliment".
- **S - Solutia:** produsul ca raspuns logic, cu trei componente: de ce merge (mecanismul), de ce e diferit, dovada (rezultat, testimonial, autoritate). Apoi CTA cu inversarea riscului.
- Variante: PASO (+ Outcome, cum arata viata dupa), PAS + Proof (dovada bloc separat), PASTOR (+ poveste, transformare, oferta - structura advertorialelor), BAB (inainte, dupa, pod). AIDA merge mai bine pe dorinta, PAS pe o durere clara.
- In formate: reclama de 30-50 s = P in primele 3 s, A cam 10-15 s, S restul; statica = P in headline, A in subheadline/text, S prin produs + buton; advertorial = fiecare litera o sectiune; comment-reply sau "3 greseli" = intrebarea e P, greselile sunt A, produsul e S.

### Cum arata PAS intr-un drama ad (exemplu Resilia, 5:48)

- **Actul I - Problema (0:00-1:24):** problema aratata ca eveniment (tatal duce mana la piept si cade din copac in fata copilului), apoi miza (sotia: infarct, AVC, "Koji are nevoie de tine"), diagnosticul cu cifre si termen ("trei luni"), prima alternativa eliminata (pastilele, prin povestea tatalui lui).
- **Actul II - Cautarea (1:24-3:44):** remediile naturale incercate (sfecla, ardei iute, mai putina sare) care nu misca cifra - fundul gropii; apoi mentorul (prietenul care "a fost exact unde esti tu", cu cifra lui) si mecanismul ("nu e varsta, e cimentul"), care inchide agitarea si face podul spre solutie.
- **Actul III - Solutia (3:44-5:24):** produsul si de ce e diferit (atacul pe falsuri + semne de recunoastere), indoiala rostita de sotie ("si daca nu merge?"), transformarea pe saptamani (2, 4, 8), aceeasi autoritate care valideaza rezultatul, bucla inchisa (acelasi copac, aceeasi banana, acelasi copil).
- **CTA (5:24-5:48):** voiceover care rezuma P-A-S in cate o fraza, garantie, raritate, fraza emotionala "pentru cei carora le-ar fi dor de tine".
- Agitarea ocupa cam 55% din reclama, tipic pentru drama ads.

### Starile prin care trece privitorul

Soc si frica (caderea) -> miza emotionala (familia) -> amenintare concreta + rezistenta (doctor, refuzul pastilelor) -> speranta (remediile) -> disperare (nicio schimbare) -> curiozitate si incredere (mentorul) -> revelatie "aha" (mecanismul) -> suspiciune neutralizata (falsurile) -> identificare cu decizia (indoiala) -> speranta si dorinta (saptamanile) -> triumf si usurare (validare + bucla inchisa) -> urgenta si responsabilitate (CTA).

### Tehnici tipice de drama ad

- **Personaje neasteptate (ex. maimute):** opresc scroll-ul, scad rezistenta (nu vezi un om bolnav), universale.
- **Copilul / familia ca miza:** aversiunea la pierdere lucreaza mai tare prin altcineva; martorul esecului si al victoriei.
- **Bookend (oglinda):** hook-ul si finalul sunt aceeasi scena; bucla inchisa = poveste completa.
- **Specificitate numerica:** cifre exacte, varste, durate - par adevar.
- **Dusmanul comun:** o alternativa respinsa si falsurile; privitorul e de partea eroului.
- **Eliminarea alternativelor:** remediile care nu merg inchid toate usile in afara de una.
- **Mecanism unic + ingredient unic:** cauza noua cere solutie noua; diferentiatorul explica de ce nu-l gasesti oriunde.
- **Mentorul cu cicatrici:** nu vinde, marturiseste; testimonial dintr-o relatie de incredere.
- **Inocularea:** anticipezi obiectia ("gasesc si eu online") si o distrugi inainte sa apara.
- **Autoritatea care se intoarce:** cine a dat sentinta valideaza rezultatul.
- **CTA:** inversarea riscului (garantie), urgenta, fraza care muta decizia de la "eu" la "familia mea".

### Ce face drama ad-ul in plus fata de un PAS obisnuit

- **Mini-PAS in fiecare scena:** fiecare scena are propria bucla problema-agitare-"solutie", ca sa tina tensiunea.
- **Solutia falsa ca parte din agitare:** o speranta spulberata (remediile care esueaza) agita mai tare decat lipsa sperantei.
- **Problema revine la final ca dovada:** scena din hook devine victoria de la final.

### Greseli frecvente cu PAS

- Agitare prea scurta: produsul apare inainte ca omul sa simta miza.
- Problema scrisa in limbaj de marketing, nu in cuvintele audientei.
- Agitare fara iesire: solutia apare ca inca o sarcina, nu ca usurare.
- Solutie fara mecanism: nu explici de ce merge acum, cand restul n-au mers.
- Agitare prin claim-uri medicale (blocaje, boli, cifre clinice): pe Meta e mai sigur sa agiti prin viata (ce nu mai poti face, ce pierzi) decat prin diagnostic.

## Pasul 4. Adaptezi scriptul

- Iei scriptul lor bataie cu bataie, pe aceeasi idee educativa, si schimbi doar continutul pe produsul nostru. Nu inventezi o structura proprie.
- Daca referinta explica ca pentru un copil de 5 ani, si al nostru: propozitii scurte, comparatii din casa (furtunul de gradina, caloriferul, butoiul cu muraturi), fara cuvinte de doctor sau cuvinte pe care audienta nu le stie.
- Povestile trebuie sa fie la fel de captivante ca ale lor si REALE. Le cauti, le verifici pe surse si propui 2 variante pe pas, ca el sa aleaga. Nu folosesti mituri (exemplu: Mother Hutton e inventata de o firma in 1928).
- Daca un semn/problema din referinta nu se potriveste produsului sau publicului, ii dai o lista de semne din care sa aleaga (el alege cate unul pe hook). Fiecare cu exemplul de hook pe tiparul lor.
- Hook-urile: scurte, la subiect, semnul + consecinta grava + "cu ani inainte de doctor" + "Explicat ca pentru un copil de cinci ani". El prefera varianta agresiva. Ii dai si varianta sigura, daca exista risc de respingere.
- Cand ii dai hook-urile spre aprobare, il intrebi in acelasi moment daca personajele sunt femei, barbati sau amandoi.
- Orice ingredient e prezentat inainte sa spui "celelalte". Daca pomenesti mai multe, spui intai cate sunt.
- Produsul se introduce subtil, ca raspuns la efort: bunicile stiau ingredientele, dar nimeni nu le-a pus la un loc; produsul le pune la un loc, gata facute, intr-o forma usoara.
- Pasul cu "nu X, nu Y" ca in referinta: variante care nu merg, fara nume de concurenti.
- Transformarea: saptamanile din referinta + scena-dorinta legata de sezon (ex. Craciunul cu familia).
- Cifrele se iau doar de pe pagina produsului, exact cum sunt acolo. Daca el cere o cifra care nu e pe pagina, ii spui si propui varianta de pe pagina.
- CTA: revenirea la povestea de la inceput + garantia + urgenta adevarata, legata de sezon (de sarbatori se comanda mult si stocul se termina repede; daca mai vezi butonul, inca mai e). Fara motive de raritate inventate si fara oferta concreta (1+1, -50%).
- Nu pomenesti niciodata pastila sau tratamentul de la medic.
- Personajul care explica poate avea halat, ca in referinta, cat timp nu spune ca e medic si nu recomanda produsul ca medic.
- Respecti compliance-ul produsului din skill-ul de produs (ex. produse-avenora-sanatateforte-repo).

Daca referinta e o melodie (Singing Ad) (Razvan, 19.12.2026): cand in referinta textul e cantat, reclama noastra ramane tot melodie. NU transformi versurile intr-un script vorbit normal.
- Scrii versuri de cantat: acelasi numar de versuri, cam acelasi numar de silabe pe vers, ca sa intre pe aceeasi linie melodica, si rima acolo unde o are referinta. Refrenul ramane refren si se repeta unde se repeta in referinta.
- Adaptarea pe produs, pe audienta si pe compliance se face tot in versuri, cu rima si ritm, nu in proza. Hook-urile sunt tot versuri cantate, pe aceeasi melodie.
- La audio: vocea = cine canta (gen, varsta), stilul de cantat si starea; melodia = genul, tempo-ul si instrumentele, dupa referinta (nu instrumentala sub voce).
- Pe card pui si label-ul „Singing Ad”.

## Pasul 5. Audio

Aici scrii doar directia de audio pentru editor. Nu generezi voce sau muzica.

Vocea:
- Pornesti de la vocea din referinta: acelasi gen, aproximativ aceeasi varsta, acelasi ton si acelasi ritm. Daca personajul nostru e altul (ex. barbat in loc de femeie), vocea se potriveste personajului.
- Pe formatul educativ ca pentru un copil de 5 ani: voce calda si calma, de povestitor, nu grabita, dar fara pauze lungi.
- Numele de produs si prescurtarile se pronunta pe romaneste; verifici diacriticele si punctuatia, ca vocea sa respire unde trebuie.

Melodia:
- Instrumentala, pe starea referintei si a sezonului (ex. calda, de sarbatori, in decembrie).
- Mereu mult sub voce; fara melodie puternica in zona vocii si fara percutie care acopera vorbele.
- Se poate schimba pe momentul de transformare (ex. se incalzeste cand apare produsul sau pe pasul cu transformarea).

Efecte sonore:
- Doar pe momentele-cheie din script, scurte si discrete (ex. bataia inimii pe hook-ul cu inima, scartaitul tevii, foile de calendar).
- Nu pe fiecare cadru.

## Pasul 6. Brief intern

Cand scriptul e gata si el cere brief-ul, il faci ca document si incepi cu ipoteza: audienta, format, unghi si durere. Apoi:
1. Cine e omul: varsta, ce face, unde e (pocket-ul, nu "femei 50+").
2. Durerea si emotia, intr-o scena: ce simte, cine il vede, ce nu mai face.
3. Ce a incercat si de ce n-a mers.
4. Mecanismul, intr-o fraza.
5. Dream scenario: ce face din nou si cine observa.
6. Ce sa nu faca: explicatia standard, dovezile generice, claim-urile.
7. Ce luam din referinta (vizual, structura) si ce schimbam.
Apoi scriptul final, directiile vizuale, de edit si de audio.

## Pasul 7. Brief pentru editorul AI video

Doar ce il ajuta pe editor sa faca task-ul. Fara tabele, fara modele AI, fara pasi de CapCut. Structura:

Referinta: link (TrendTrack/Drive/Facebook, niciodata Trello)
Unghiul (de sezon, daca e cazul)
Ipoteza
Note de vizual: cateva liniute generale, nu detaliat (stilul ca in referinta, cat de repede se schimba cadrele, directia de edit si miscarea, personajele, cadrele de titlu, ce apare pe pasi, produsul 1:1 de pe site, finalul). Restul e treaba editorului.
Note de audio: vocea (gen, varsta, ton, ritm), melodia (stare, volum sub voce), efectele sonore (unde).
Directie
HOOK 1 (scena in paranteza) + text
HOOK 2 (scena) + text
HOOK 3 (scena) + text
MAIN BODY
CTA