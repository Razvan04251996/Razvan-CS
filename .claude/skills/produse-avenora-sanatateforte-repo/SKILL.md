---
name: "produse-avenora-sanatateforte-repo"
description: "Baza de produs 1:1 si research de piata + Target Avatar pentru Avenora si Sanatate Forte (CardioForte, ColagenForte, Crema Venin, TaurMax si dispozitivele Sanatate Forte). Se incarca la orice creative, script sau copy pe aceste produse."
---

# Produse Avenora & Sanatate Forte - Knowledge 1:1 + Research de piata (statice + video + copy)

Scop dublu:
1. **Produsul 1:1** - fiecare produs e descris si ilustrat **exact**, ca orice creative generat (imagine sau video) sa fie **1:1 cu produsul real** - fara componente inventate (greseala clasica: o singura tija la centura in loc de 3, magneti pe exterior, manseta gresita, culoare gresita).
2. **Mesajul pe avatar** - pentru CARD, COL, VEN si TAUR exista research de piata + Target Avatar (aug 2026), sintetizat mai jos in sectiunea **Research de piata si Target Avatar**: cine cumpara, ce simte, ce a incercat, ce obiectii are, cum vorbeste, ce unghiuri merg si ce NU avem voie sa afirmam.

Acest skill **NU genereaza singur** reclame. El este **sursa de adevar** despre produse si despre clientul lor. Se foloseste ca strat de knowledge sub orice tool de generare:

- **static-ad-iterator** - recreeaza template-uri winner si genereaza reclame **statice** in Higgsfield.
- **magnific-skill** - produce reclame **video** (3 hooks + body, UGC/testimonial/authority).
- **native-ads-ro, ugc-ad-script-generator-repo, workflow-trello-magnific** etc. - scripturi, hook-uri, copy.
- **Higgsfield MCP direct** - `images_generate`, `video_generate`, `media_upload_widget`, `show_marketing_studio` etc.

> **Regula de aur (vizual):** inainte de ORICE generare (statica sau video), deschide `produse/<COD>/knowledge.md`, citeste descrierea fizica + componentele reale + sectiunea **Greseli de evitat**, si incarca pozele reale din `produse/<COD>/poze/` ca reference images. Daca lipseste o poza pe o componenta - **nu inventa**, ceri poza sau folosesti doar ce e documentat.
>
> **Regula de aur (mesaj):** inainte de ORICE script, hook sau text pe CARD / COL / VEN / TAUR, citeste sectiunea produsului din **Research de piata si Target Avatar** - mai ales **Limbajul clientului** si **Ce putem si ce NU putem afirma**.

## Coduri produse

| Cod | Produs | Magazin | Ce exista in skill |
|-----|--------|---------|--------------------|
| MAG | Centura Magnetica Forte | Sanatate Forte | knowledge.md + poze |
| POST | Corector de Postura (Spine Align) | Sanatate Forte | knowledge.md + poze |
| LIMF | Aparat de Masaj Limfatic | Sanatate Forte | knowledge.md + poze |
| TENS | Tensiometru TensioPro (de incheietura) | Sanatate Forte | knowledge.md + poze |
| MAN | Manusi Forte cu Compresie 3-in-1 | Sanatate Forte | knowledge.md + poze |
| COL | ColagenForte (2 unghiuri: ARTICULATII si RIDURI) - **formula NOUA din 19.10.2026, vezi sectiunea "COL - ACTUALIZARE 19.10.2026"** | Avenora | knowledge.md (partial depasit) + poze + research x2 |
| VEN | Crema cu Venin de Albine | Avenora | knowledge.md + poze + research |
| CARD | CardioForte (capsule: usturoi, paducel, vasc fermentate) | Avenora | doar research (fara knowledge.md / poze inca) |
| TAUR | TaurMax (spray sublingual pentru potenta) | Avenora (reclamele ruleaza de pe pagina FB "Secretele Pasiunii") | doar research (fara knowledge.md / poze inca) |

> CARD si TAUR nu au inca fisa fizica si poze in skill. Pentru vizual, ia ambalajul/produsul de pe pagina produsului de pe avenora.ro si nu inventa culori, eticheta sau forma.

## COL - ACTUALIZARE 19.10.2026 (formula reala; bate `produse/COL/knowledge.md` si research-ul de mai jos)

Pagina produsului a fost actualizata pe 19.10.2026, iar formula noua e cea reala (confirmat in echipa). Tot ce scrie mai jos in sectiune **bate** `produse/COL/knowledge.md` si research-ul din august, care inca au formula veche. Unde cele doua se contrazic, mergi pe sectiunea asta.

Surse: avenora.ro/products/colagenforte-1-plus-1-gratis (articulatii) si avenora.ro/products/colagenforte-ridurile-dispar-pielea-e-intinerita (riduri), verificate pe 19.10.2026.

- **Nume pe pagina:** "ColagenForte – Sprijin pentru oase si articulatii" (SKU AVE0005).
- **Per capsula:** colagen **bovin** hidrolizat de **tip I si II, 300 mg** + pulbere din radacina de **gheara-diavolului** (Harpagophytum procumbens), **75 mg**. Capsula vegetala din hipromeloza (HPMC).
- **Flacon:** 30 capsule vegetale / **14,19 g**.
- **NU mai contine Boswellia serrata / arbore-de-tamaie / rasina de tamaie.** Nu apare nicaieri: nici in script, nici in voce, nici in vizual, nici ca ingredient langa flacon.
- **Sursa colagenului: BOVINA.** Niciodata "colagen marin" sau "din peste".
- **Administrare:** "Adulti: 1-2 capsule pe zi, dupa masa, cu un pahar de apa plata." Cura de minim 2-3 luni. Primele imbunatatiri "in cateva saptamani". 1+1 = 60 capsule = 30-60 de zile, dupa doza.
- **Cifre de pe pagina:** "90% dintre clientii Avenora ar recomanda Colagen Forte unui prieten"; "87% simt articulatii mai suple dupa primele saptamani" (pe pagina de riduri: "87% observa pielea mai ferma dupa primele saptamani"). Daca le folosesti, le iei fix asa, ca citat de pe pagina. **-43% disconfort articular si +39% mobilitate NU mai exista pe pagina** si nu se mai folosesc. Ratingul cu stele de pe pagina nu intra in reclame.
- **Oferta:** 74,99 lei (ancorat 149,98 lei), 1+1 GRATIS, plata la primire, livrare 24-48h prin Cargus, retur 30 de zile, garantie "30 de zile: banii inapoi daca nu simti nicio diferenta".
- **Mecanism, cum il spune pagina:** colagenul hidrolizat de tip I si II hraneste cartilajele (pe pagina de riduri: pielea, fermitate si elasticitate); gheara-diavolului contribuie la mentinerea sanatatii articulatiilor si sustine flexibilitatea si mobilitatea lor. **Doua ingrediente, nu trei.**
- **Avertisment de pe pagina:** contine gheara-diavolului; cine are ulcer gastric, ia anticoagulante sau alte medicamente, e insarcinata sau alapteaza consulta medicul inainte. Nu se depaseste doza zilnica recomandata.

**Ce nu se mai foloseste din creative-urile vechi** (scripturi, hook-uri, concepte, memorie):
- "gheara-diavolului, boswellia si colagen", "trei intr-o capsula", "tamaie / arbore-de-tamaie", "3 actiuni", "calea 5-LOX", "antiinflamatoarele lucreaza pe o singura cale, tamaia pe alta";
- "colagen marin", "colagen tip I 400 mg", "gheara-diavolului 200 mg", "24 g";
- "o capsula de 2 ori pe zi" ca singura doza (acum: 1-2 capsule pe zi);
- -43% / +39%.
- La iteratiile pe reclame vechi (winnere care pomenesc tamaia sau boswellia) se rescrie partea de ingrediente pe formula noua. Daca scriptul vine scris fix in cardul Trello si contine formula veche, nu-l modifici, dar semnalezi intr-un rand sub script ca formula s-a schimbat.

**Vizual:** pozele de pe pagina (si cele din `produse/COL/poze/`) sunt din iulie 2026, cu eticheta de dinainte de schimbare (pe ea putea scrie "Arbore-de-tamaie"). Flaconul ramane cel descris (plastic alb, capac alb flip, eticheta mov + galon verde-lime cu "COLAGEN FORTE", silueta alergator). In prompturi nu ceri si nu evidentiezi scris cu tamaie pe eticheta. Langa produs, ca ingrediente, arati doar colagen (pudra / fibre) si radacina uscata de gheara-diavolului, fara rasina de tamaie. Poza de produs se ia mereu de pe site; cand apar poze noi cu eticheta noua, se folosesc alea.

## Structura skill-ului

```
skill-produse/
  SKILL.md                     (acest fisier - include si research-ul de piata + Target Avatar)
  references/
    reguli-brand.md            (logo, culori, fonturi, badge-uri, iconuri trust, certificari)
    reguli-creative.md         (reguli statice + video: formate, text, fara brand concurent etc.)
  template-uri/                (reclamele winner importate + linkuri TrendTrack, ca layout de iterat)
  assets/
    logos/                     (PNG transparent: Avenora, Sanatate Forte)
    badge-uri/                 (1+1 GRATIS, REDUCERE X%, STOC LIMITAT)
    trust/                     (livrare 24-48h, retur, ramburs, ANPC/SOL, Prufengel)
  produse/
    MAG/ POST/ LIMF/ TENS/ MAN/ COL/ VEN/
      knowledge.md             (descriere fizica, componente reale, claims, greseli de evitat, texte)
      poze/                    (poze reale, denumite NN-descriere; README = inventar + ce lipseste)
  CHECKLIST-poze.md            (ce poze exista / lipsesc, per produs)
  GHID-FOTO-depozit.md         (cum se fac pozele in depozit, per produs)
```

## Flux de folosire (la FIECARE generare, statica, video sau copy)

1. **Identifica produsul** si deschide `produse/<COD>/knowledge.md` (daca exista). Citeste descrierea fizica, componentele reale si **Greseli de evitat**. La **COL** citeste intai sectiunea **"COL - ACTUALIZARE 19.10.2026"** (formula noua, bate `knowledge.md`).
2. **Daca scrii script / hook / text pe imagine** (CARD, COL, VEN, TAUR): citeste sectiunea produsului din **Research de piata si Target Avatar**. La COL alege unghiul potrivit: ARTICULATII sau RIDURI. Foloseste limbajul clientului si unghiurile de acolo; verifica fiecare afirmatie fata de **Ce putem si ce NU putem afirma**.
3. **Incarca pozele reale** din `produse/<COD>/poze/` in Higgsfield (`media_upload_widget`) / Magnific si foloseste-le ca reference images. La dispozitive, pozele pe **componente** sunt cele mai importante.
4. **Aplica regulile** din `references/reguli-creative.md` (formate, text fara diacritice, fara brand concurent) + `references/reguli-brand.md` (logo, culori, badge-uri).
5. **Genereaza cu tool-ul potrivit**, trecand produsul real ca referinta:
   - **Statice** -> `static-ad-iterator`: medias `[template_layout, produs_real, (optional) componenta_reala]`, model `nano_banana_pro`, 4:5.
   - **Video** -> `magnific-skill`: construieste keyframe-urile din pozele reale ale produsului; produsul apare identic in fiecare cadru (vezi sectiunea Video mai jos).
   - **Direct** -> Higgsfield `images_generate` / `video_generate` cu aceleasi poze ca referinta.
6. **Verifica fidelitatea** fata de "Greseli de evitat" si fata de compliance inainte de livrare. Daca o componenta apare gresit intr-un cadru (imagine sau frame video), re-genereaza cu poza pe componenta in plus.

## Video (magnific-skill / Higgsfield video) - cum ramane produsul 1:1

Knowledge-ul si pozele reale sunt sursa de adevar si pentru video, nu doar pentru statice.

- **Keyframe din poza reala:** cadrul de start (si cadrele in care produsul e in prim-plan) se construiesc pornind de la pozele reale din `poze/` - nu dintr-un produs "imaginat" de model. Asa produsul intra corect in clip.
- **Fidelitate pe tot clipul:** "Greseli de evitat" se aplica **fiecarui cadru**. Produsul **nu se transforma / nu se deformeaza** intre cadre (aceleasi componente, aceeasi culoare, acelasi numar de tije/magneti/butoane).
- **Prim-planuri de produs / componente:** cand clipul arata detaliul (magnetii, degetele taiate, ecranul tensiometrului, textura cremei), foloseste **poza pe componenta** ca referinta, exact ca la statice.
- **Formate video:** 9:16 (Reels / TikTok / Stories) principal; 4:5 sau 1:1 pentru feed daca e cazul.
- **Restul (script, hooks, voce, montaj):** raman treaba `magnific-skill`. Acest skill garanteaza ca **produsul aratat e cel real** si ca **mesajul respecta avatarul si compliance-ul**.

## Reguli rapide (valabile mereu - vezi reguli-creative.md pentru detalii)

- **Intotdeauna:** componente/ingrediente reale din knowledge; text in romana **fara diacritice**, mare, lizibil (public varstnic, COD); itereaza template-uri winner la statice.
- **Niciodata:** fara nume de **concurent** (compari cu "obisnuit" / "fabricat in China"); nu copia produsul/textul reclamei de referinta; nu livra text stricat de AI - re-genereaza.

## Research de piata si Target Avatar (aug 2026) - cum se foloseste

Sursa: documentele "Market Research" + "Target Avatar" facute pe CardioForte, ColagenForte (2 probleme: articulatii si riduri), Crema cu Venin de Albine si TaurMax (aug 2026), sintetizate fidel mai jos.

- **Ordinea de prioritate ramane:** descrierea cardului Trello > reclama de referinta > ce se spune in chat > research-ul de aici. Daca scriptul e deja scris in card, se ia cuvant cu cuvant; research-ul nu il rescrie. Research-ul se foloseste cand construim noi scriptul, hook-urile, textele si alegem unghiul/personajul.
- **Compliance-ul e plafonul.** Agresivitatea sta in HOOK (simptom, scena, emotie), corpul reclamei foloseste verbe cosmetice/de sustinere ("sustine", "ajuta", "contribuie", "estompeaza aspectul"). Orice afirmatie din lista "NU putem afirma" nu intra in creative, nici daca apare intr-o reclama mai veche sau pe pagina.
- **Avatarul da personajul.** Varsta, oras, situatie, haine modeste, decor real (bucatarie, sufragerie, curte) vin din "Avatar principal". Citatele din "Limbajul clientului" sunt material pentru hook-uri, testimoniale si dialog - adaptate fara diacritice in text.
- **Medici, asistente si halate albe SUNT permise** in reclame (decizie 15.12.2026, suprascrie regula veche). **Singura regula: avatarul nu spune ca e doctor/medic/asistenta/farmacist** (nici "sunt medic", nici "Dr. X", nici "in cabinetul meu"). Raman interzise: procente fara sursa, recenzii/cifre de clienti inventate, cronometre si "stoc limitat" false, nume de competitori.
- **Cand research-ul contrazice `knowledge.md` sau pagina** (pret, doza, garantie, sursa colagenului etc.): nu alege singur - foloseste formularea sigura sau intreaba; lista de conflicte e mai jos.

### Conflicte si lacune de rezolvat (semnalate de research, de verificat pe pagina/eticheta)

- **COL (rezolvat pe 19.10.2026, vezi "COL - ACTUALIZARE 19.10.2026"):** colagenul e **bovin**, tip I si II, 300 mg + gheara-diavolului 75 mg, **fara Boswellia**; doza 1-2 capsule pe zi; cifrele de pe pagina sunt 90% / 87%, nu -43% / +39%. Raman valabile: "Tratament complet 2 luni" nu se promite (1+1 = 60 capsule = 30-60 zile, dupa doza). "Nu se gaseste in farmacii" e fals. "Dr. Alexandra Ionescu" - interzis/neverificat. Vitamina C, par/unghii, "hidrateaza intens", "fara zahar" apar in reclame, dar NU pe pagina - nu le folosi. Unghiul RIDURI foloseste aceeasi formula de articulatii (flaconul scrie "PENTRU ARTICULATII PUTERNICE").
- **VEN:** pret 59,99 lei (ancorat 129,99), nu 60 fix. Eticheta: "Fabricat in China", importator GROWTH SRL, Sibiu - fara poveste de origine romaneasca. Petele se atribuie acidului salicilic 5%, NU veninului. Alunitele - interzise complet; negii doar in hook, cu verbe cosmetice. Textul aprobat vechi "Rezultate vizibile in 2-4 saptamani" e prea optimist pentru pete (research: 2 sapt - 3 luni, median 6-8 saptamani) - foloseste-l doar pentru calmare/hidratare.
- **CARD:** doza 1 capsula/zi (pagina) vs 2 (spot video); garantie 30 zile (marketing) vs 14 (politica); "87% in prima saptamana" vs FAQ 2-4 saptamani; "nu se gaseste in farmacii" fals; "fermentat = absorbtie mai buna" gresit stiintific; mg si nr. capsule nepublicate.
- **TAUR:** Guarana in reclame, dar nu pe pagina; pret 79,99 afisat vs 140 lei in Shopify; garantie 30 vs 14 zile; "efect in cateva minute" vs "cu 30 de minute inainte"; "fabricat in Romania" (VO) neconfirmat; fara ml/mg/doze; ambalaj si culori nedescrise.

## Research per produs

### CARD - CardioForte - research (sursa: Market Research + Target Avatar, 21 august 2026)

#### Fisa produs din research
- "CardioForte - Sustine functia cardiovasculara", avenora.ro, SKU AVE0017, lansat 30.06.2026, o singura varianta.
- Forma: CAPSULE. Doza (FAQ): "Adulti: cate o capsula la mese, cu un pahar de apa, in cure de 3–6 luni".
- Ingrediente: usturoi fermentat, paducel fermentat, vasc fermentat. Cantitati (mg) si nr. capsule/flacon: NEPUBLICATE. Ambalajul/culoarea capsulei nu sunt descrise.
- Pret 89,99 lei (ancorat 179,99, -50%), oferta 1+1 GRATIS (~45 lei/cutie). Plata la primire, Cargus/Sameday 24-48h, WhatsApp, tel. 0371 231 665.
- Garantie: marketing "Ai 30 de zile garantie: banii inapoi daca nu simti nicio diferenta"; politica legala: 14 zile, retur ~20 RON pe client.
- Canal: doar Meta (pagina Avenora + persona "Ioana Petrescu") -> pagina de produs -> formular COD. 0 Google Ads, TikTok absent.
- Mecanism declarat: "in forma fermentata, pentru absorbtie mai buna" - research: GRESIT (usturoiul negru fermentat = 5% bioechivalenta de alicina vs. crud). Mecanism corect: fermentarea transforma compusii instabili, mirositori, in S-alil-cisteina (SAC) - stabila, fara miros, molecula din trialul Ried 2013 (-11,8 mmHg la 2 capsule/zi, 12 saptamani; la 1 capsula/zi fara efect). Valabil doar daca produsul chiar contine SAC.
- FAQ: "primele imbunatatiri (mai putine ameteli, somn mai bun) in 2–4 saptamani"; efect de durata la 3-6 luni.
- CONTRADICTII: doza 1 capsula (pagina) vs. "Iau doua capsule pe zi" (spot video); garantie 30 vs. 14 zile; "87% ... in prima saptamana" vs. FAQ 2-4 saptamani; "nu se gaseste in farmacii" e fals (Naturalis Cardioforte 29,40 lei, Arjuna Cardioforte 53 lei); pret 79,99 aparut temporar (cache); Dr. Andrei Petrescu, "890+ recenzii", 40/90/87/96% fara sursa; "Fabricat in Romania" fara producator, notificare, CUI.

#### Avatar principal
- Maria Ionescu, 61, oras mic-mediu (Bacau, Piatra Neamt, Craiova, Alexandria); pensionara, pensie 2.100 lei. Sot Gheorghe, 65, tot cu tensiune; copii in Bucuresti si Italia/Germania; doi nepoti.
- 3-4 ore/zi pe Facebook (retete, "Leacuri din batrani", grupul orasului). COD pentru ca "daca nu-mi place, nu-l iau de la curier"; a mai luat de pe FB crema, centura, ciorapi.
- Tensiometru pe masuta, masoara de 2-4 ori pe zi, noteaza cu pixul in carnetel. Pastile de tensiune de 6-8 ani.
- "Nu e proasta si nu e creduloasa. E doar obosita sa se teama."
- Secundar (~35%): Gheorghe, 65 - comanda sotia; cand comanda el, pe ascuns; boala = nu mai e barbatul care era.
- Persone research: Vasile 64 (~50%), Mihaela 52 (ingrijitoare, ~30%), Andrei 47 (anxios, ~20%).

#### Problema centrala + emotii
- Tensiunea oscileaza (14 cu 9 dimineata, 17 cu 10 seara), ameteli la ridicare, se opreste pe palier, isi numara bataile noaptea. Pastilele "tin", doctorul mareste doza: "o luati toata viata". Si-a pierdut increderea in propriul corp. Research: efectele adverse ale pastilelor domina plangerile (~4:1).
- Emotii: frica cronica ("ca un frigider care bazaie"); neputinta (face tot, tensiunea tot urca); rusine nerecunoscuta; resemnare ("Asta e varsta"); invidie pe femeia de varsta ei care cara doua plase.

#### Frici profunde (3 noaptea)
- Sa moara in somn: "Cine o sa-i spuna fetei mele la telefon?"
- Nepotii n-o vor tine minte: "O sa ma tina minte ca pe o fotografie de pe frigider."
- AVC si povara: "Mai bine ma ia dintr-o data decat sa ajung sa ma spele fii-mea."
- Sa-si ruineze copiii: "Daca ajung eu la pat, el vine inapoi si pierde tot."
- E prea tarziu: "Poate e prea tarziu si eu stau aici si-mi fac ceaiuri."

#### Dorinte / transformarea visata
- Liniste in cap la trezire; se ridica din pat fara ameteala.
- Carnetel cu coloana dreapta: 13 cu 8, 13 cu 8, 14 cu 8.
- Urca la etajul doi cu doua plase fara sa se opreasca pe palier.
- Doarme fara sa numere batai; se joaca pe covor cu nepotul, il duce pe scari.
- Doctorul: "Ramaneti pe doza asta." Fraza de fond: "Mai am timp. Nu se termina acum."
- INSIGHT: nu cauta inlocuitor de medicament, ci un ALIAT care sa opreasca urcarea dozei. Research: "Sa nu mai fiu un om care e gestionat."

#### Ce a incercat si de ce n-a mers
- Pastile: "Le iau de opt ani. Ce am rezolvat? Nimic."
- Fara sare: "e ca si cum ai manca hartie... si tot am facut 16."
- Leacuri: usturoi cu lamaie ("Mirosea toata casa"), ceai de paducel, vasc, tei, leustean.
- Suplimente de pe FB: "Cutia goala e si acum in dulap, o tin ca sa-mi aduc aminte sa nu mai fiu proasta."
- Fir rosu: n-a vazut niciodata cifra mai mica pe aparat. Nu vrea: sa renunte la masa de duminica, sala, spitale, cure complicate ("Trebuie sa fie ceva simplu"), sa dea multi bani inainte, sa lase pastilele.

#### Obiectii la cumparare + cum se raspunde
- "Inca o teapa" -> ramburs, garantie clara, oameni reali (nume, oras, varsta), ton fara "MINUNE"; CUI, producator, notificare.
- "Iau deja pastile, nu se bat cap in cap?" -> nu inlocuieste tratamentul, se ia pe langa, discuta cu medicul (creste conversia).
- "Daca era bun, era in farmacie" -> nu ataca doctorii; medicament vs. supliment; diferenta e forma fermentata, doza, livrarea la usa.
- "Ce sa-mi faca niste capsule cu usturoi?" -> promisiune calibrata; forma era gresita, nu planta.
- "E mult pentru pensie" -> bani pe zi vs. cafea/ceai/drum la spital; plata la usa. Nu compara cu pastila compensata.
- "Dureaza prea mult" -> sapt. 1 masori baza, sapt. 2-3 prima valoare diferita, sapt. 8-12 efect complet; research: garantie 60-90 zile.
- "Pot renunta la pastile?" -> "Nu. Nu opri niciodata tratamentul prescris fara medic."

#### Limbajul clientului (citate verbatim)
- Gramatica: "19 cu 9", "23" - niciodata mmHg; "puseu", "mi-a sarit tensiunea", "imi joaca feste", "mi se face negru inaintea ochilor", "vlaguit", "de la Plafar", "e de la nervi".
- Durere: "am luat ieri tensiunea la o vecina si am avut 17 cu 9, azi am avut-o 19 cu 8. ce pot sa iau sa scata tensiunea?"
- Durere: "Cel mai rau e noaptea. Ma trezesc si-mi bubuie inima si stau asa pana la trei."
- Frustrare: "Am taiat sarea de tot, merg pe jos in fiecare zi, am dat jos sapte kile. Si tot 15 cu 9 am."
- Frustrare: "Mi-a mai adaugat una. Deci merge din ce in ce mai rau, nu mai bine."
- Dorinta: "Dar daca e ceva care sa ma ajute pe langa, ca sa nu-mi mai creasca doza — aia as lua."
- Dorinta: "Se pote administra un tratament naturist care sa regleze tensiunea."
- Neincredere: "tzeapa romaneasca 100%"
- Neincredere: "Daca ma pacalesc inca o data, nu banii ma doare — ma doare ca iar am fost proasta."
- Neincredere: "Teoretic exista, dar cu eficienta aproape zero! Poate pentru efectul Placebo!"
- Ingrijitor: "Nu ma inteleg cu el sa mearga la doctor… Insa imi e teama ca va pati ceva."
- Traditie: "ceai de leustean, asta folosea bunica"
- Timp: "Efectul se vede in timp, nu de pe o zi pe alta."
- Dupa: "Ba, femeie, tu ai intinerit. Da-mi si mie din alea" / "Bine. Chiar bine." / (EN) "I thought my blood pressure device was broken"

#### Competitie si sofisticarea pietei
- Schwartz NIVEL 4 (piata dezamagita), segmente de nivel 5. Awareness majoritar 1-2 (15,7% se declara hipertensivi vs. 46% masurat) -> simptomul ("ameteli, oboseala") bate "tensiune".
- 19/20 reclame CardioForte au titlul "1+1 GRATIS... 89,99 lei" pe trafic rece; oferta e pentru retargeting. Alocare: 60% awareness 1-2, 25% nivel 3, 15% nivel 4-5.
- Aceeasi formula in farmacie: Bano 27,49 lei, Favisan 25,50 lei ("83,33mg din fiecare ingredient"), Pro Natura 72,95 lei. Formule de farmacie pt. tensiune 20,49-53,99 lei.
- Scam COD: 129-169 lei "cu -50%", 512-795 lei la telefon, doctor inventat; DIICOT mai 2026: 196 de site-uri blocate.
- Concurent direct: Cardio Balance - aceleasi 3 plante, COD, 210 reclame, 29,9M reach, "Fabricat in Romania", nu revendica fermentarea.
- Spatiu liber: transparenta (mg, notificare, producator); recenzii reale (zero in categorie in RO); fermentare/SAC fara miros; ingrijitorul; calm/somn/palpitatii "de la nervi"; belief-challenge pe tensiune (nimeni nu-l ruleaza).
- Format castigator: UGC talking-head 36-41s, voce de la secunda 0, bucatarie reala, femeie 50-65 (ipoteza); ~70% emotional; serios, zero umor; targetare 45-65.

#### Unghiuri, mecanism si hook-uri recomandate
- Carnetelul (avatar): "Am tinut un carnetel 8 ani. Uitati-va la ultimele 3 saptamani."
- Doza nemarita: "Prima data in 8 ani cand doctorul nu mi-a marit doza."
- Palierul: "Ma opream pe palier si ma prefaceam ca-mi caut cheile."
- 3 dimineata: cel mai puternic si cel mai riscant; ca stare, nu amenintare.
- Pe langa pastila, nu in locul ei: cel mai bun pentru retargeting.
- C1 "Nu e vina ta" (galben), stem validat din spotul propriu (70.886 reach): "Iei pastile de tensiune de ani de zile si tot iti sare? Nu e vina ta."
- C2 "Ce scrie pe eticheta" (verde), static cu mg/notificare/producator: "Cate miligrame iei de fapt? Noi iti spunem."
- C3 "Treizeci de dimineti" (verde), caiet de 30 de zile in colet: "Nu-ti cerem sa ne crezi. Iti cerem 30 de dimineti."
- C4 "Inima care bate de la nervi" (verde, cel mai sigur), paducelul seara: "Te trezesti la trei noaptea si iti bubuie inima?"
- C5 "Pentru tata" (galben), comanda pe adresa parintelui: "Tata are 84 de ani si nu vrea la doctor. Stiu exact cum e."
- C6 "Picaturi simbolice" (galben), demonteaza tiparul de teapa, doar cu landing curatat: "Doze eficiente, nu picaturi simbolice."
- Altele: "Usturoiul bunicii avea dreptate. Doar forma era gresita." / "Fara miros. Fara gust. Fara sa te feresti de nimeni."

#### Ce putem si ce NU putem afirma (compliance)
- INTERZIS: "scade/normalizeaza tensiunea"; "trateaza/previne/vindeca"; "previne infarctul/AVC-ul"; "inlocuieste medicamentul"; "garantat"; comparatii cu medicamente.
- INTERZIS: orice sugestie de oprire sau reducere a medicatiei.
- INTERZIS: hook-uri care presupun boala ("Ai tensiune mare?") - politica Meta; deschide pe comportament.
- Personaj in halat (medic/asistenta ca look) permis; INTERZIS ca personajul sa spuna ca e doctor/medic/farmacist. INTERZIS: inainte-dupa cu valori tensionale, cifre de tensiune lizibile; infarct, ambulanta, ECG plat.
- INTERZIS: "fermentarea creste absorbtia"; mesaje construite pe vasc (EMA: "nu exista dovezi de eficacitate clinica"); procente inventate; "nu se gaseste in farmacii"; cronometru, contor de comenzi.
- PERMIS: sustine, ajuta, contribuie la, sprijina functionarea normala, mentine; "pe langa tratament", cu sfatul de a vorbi cu medicul; promisiune masurata.
- Paducel (EMA): "palpitatii, senzatie de batai suplimentare din cauza anxietatii usoare" si "stres mental usor ... pentru a ajuta somnul" - teritoriul cel mai sigur.
- Disclaimer: "Acesta este un supliment alimentar. Nu inlocuieste un tratament medical. Cititi cu atentie informatiile de pe ambalaj."
- Avertismente: usturoi + anticoagulante; oprire cu 7 zile inainte de operatie; paducel - medic imediat la edem al gleznelor, durere toracica, greutate la respirat.
- Tensiune intre documente: unghiurile din avatar (carnetel 13 cu 8, doza nemarita, "mai putine salturi in 3-4 saptamani") cad sub interdictiile din research. Folosite doar ca stare/jurnal, fara cifre si fara promisiune.

#### Lacune / de verificat
- mg per ingredient, nr. capsule, nr. de notificare, producator, CUI - negasite.
- Daca produsul contine SAC masurabil.
- Doza: 1 sau 2 capsule; garantia: 30 sau 14 zile; pretul 89,99 vs. 79,99 (nerezolvat fara backend).
- Daca Dr. Andrei Petrescu, pagina "Doctor Victor Damian" si cifrele 890+/96% au oameni reali in spate.
- Lipsesc: recenzii romanesti, Amazon, Reddit, comentarii sub reclame, Google Trends RO.

---

### COL - ColagenForte, unghi ARTICULATII - research (sursa: Market Research + Target Avatar, 20 aug 2026)

#### Fisa produs din research
> **Formula din fisa asta e VECHE.** Formula reala din 19.10.2026: colagen bovin hidrolizat tip I si II 300 mg + gheara-diavolului 75 mg, fara Boswellia, 30 capsule / 14,19 g, 1-2 capsule pe zi (sectiunea "COL - ACTUALIZARE 19.10.2026"). Restul research-ului (avatar, emotii, limbaj, obiectii) ramane valabil; tot ce tine de Boswellia / tamaie / "3 actiuni" nu se mai foloseste.
- Supliment alimentar, Avenora, "produs in Romania", doar online, ramburs, trafic Meta. 30 capsule vegetale/flacon, 14,19 g (formula noua; research-ul avea 24 g).
- Per capsula (formula noua): colagen bovin hidrolizat tip I si II 300 mg; pulbere din radacina de gheara-diavolului 75 mg. (Formula veche din research: colagen tip I 400 mg, gheara-diavolului 200 mg, Boswellia 50 mg - NU se mai foloseste.)
- Administrare (pagina, 19.10.2026): "Adulti: 1-2 capsule pe zi, dupa masa, cu un pahar de apa plata." Cura de minim 2-3 luni.
- 74,99 lei taiat de la 149,98, 1+1 GRATIS, cronometru 15:00; 60 caps = 30-60 zile = ~1,25-2,50 lei/zi, dupa doza. Cargus 24-48h, plata la primire, retur 30 zile "Banii inapoi". 4,8 stele "peste 892 recenzii" (fara text). Tel 0371231665, WhatsApp, badge ANPC/SOL.
- Aspect confirmat: flacon plastic alb mat, capac alb flip, eticheta mov degrade, panou verde-lime cu "COLAGEN FORTE" alb italic, silueta alergator, capsule bej/maro translucid. Niciodata borcan de sticla, capac auriu, softgel, pastile albe, citrice/fructe de padure.
- Mecanism pe pagina: "Corpul cere colagen". Pe formula noua: 2 actiuni - colagenul hidrolizat tip I si II = structura (hraneste cartilajele; tendoane, ligamente, os, piele); gheara-diavolului = mentine sanatatea articulatiilor, sustine flexibilitatea si mobilitatea. (Varianta veche cu "3 actiuni" si Boswellia pe calea 5-LOX nu se mai foloseste.)
- DE SEMNALAT:
  - Sursa colagenului: rezolvat, e **bovina** (pagina, 19.10.2026). Nu "marin".
  - Cifre: pe pagina sunt "90%" (ar recomanda) si "87%" (articulatii mai suple dupa primele saptamani); -43% / +39% nu mai exista.
  - Reclame vechi: "tratament complet 2 luni" nu se promite; VSL "O capsula pe zi si in 30 de zile" - acum doza e 1-2 capsule pe zi, deci 1+1 = 30-60 zile.
  - "Produs unic, nu se gaseste in farmacii" = FALS (formula identica in farmacii). Target Avatar il vede ca arma; research cere eliminare.
  - "Dr. Alexandra Ionescu": Target Avatar o da ca autoritate; research = interzis CNA 573/2025.
  - "Pastrezi produsul" la retur apare doar in reclame, nu pe pagina.
  - Dozele sunt sub pragurile din studii.

#### Avatar principal
- Maria Dobre, 61 (fereastra 52-70, miez 55-67); ~68% femei, cumpara si pentru sot. Oras mic (Buzau, Focsani, Deva, Slobozia, Pitesti) sau comuna. Pensionara, 35 ani muncit in picioare, pensie 1.800-2.600 lei. Sot Ion, 64. Copii plecati (Bucuresti/Cluj, Italia/Germania/Anglia), 3 nepoti vazuti de 2-3 ori/an. Scara de 8 trepte = dusmanul ei.
- FB 2-4 ore/zi, text marit; fara card online -> ramburs. Crede vecina "care a luat si i-a trecut". A cumparat de 2-4 ori de pe FB, restul in sertar ("Sertarul ala e cel mai mare concurent al nostru").
- Research (Doamna Elena, 63, ~45% volum): gonartroza bilaterala 5-15 ani, rigiditate matinala 20-40 min, mai rau toamna.
- Secundari: Gheorghe, 67 (~25%, munca fizica); Ioana, 42, fiica (~20%, card, comanda pentru parinte, fara creative dedicat in piata); Cristina, 47 (~10%, frumusete, 1.030.995 reach in 31 zile).

#### Problema centrala + emotii
- Durere si intepeneala (genunchi, sold, spate, maini) care nu mai pleaca - dovada ca "a inceput sa se strice si ca nu se mai repara". Se teme de panta, nu de durere; durerea i-a stricat si caracterul.
- Frustrare: "O bucata de os idioata imi conduce viata."
- Frica lenta: "si daca peste doi ani nu mai pot sa ma ridic singura din pat?"
- Rusine: "Cand cobor din masina imi trebuie trei incercari."
- Furie pe medici: "Pai daca as putea sa fac miscare, veneam la tine?"
- Doliu: "Nu mai sunt aceeasi femeie si nimeni nu observa asta in afara de mine."

#### Frici profunde (3 noaptea)
- Sa o spele copiii: "Mai bine mor decat sa ma vada copilul meu asa."
- Caminul: "Nu vreau sa ajung o problema pe care si-o paseaza intre ei la telefon."
- Nepotii o tin minte asezata: "Vreau sa ma tina minte ca pe un om, nu ca pe un obiect din camera."
- Pacient, nu femeie: "Cand a fost ultima data cand m-a luat in brate si nu ca sa ma ajute sa ma ridic?"
- Ceva grav: "Uneori mi-e frica sa ma mai duc la analize."
- Research: operatia, caderea, sa fie pacalita online.

#### Dorinte / transformarea visata
- Scene, nu "sa nu ma doara": se ridica din pat fara noptiera; coboara scara cu un picior pe treapta; sta o ora in genunchi la straturi; il prinde pe nepot si il invarte; "hai sa mergem pana la manastire"; danseaza o melodie la nunta. Esential: "s-a intors panta".
- Research: ridicare de pe scaun fara sprijin, scari fara balustrada, primul pas din pat, somn intreg, fara operatie, independenta. Nepotii doar specific: "ca sa nu te mai uiti de pe banca cum se joaca altii cu ei".

#### Ce a incercat si de ce n-a mers
- Antiinflamatoare/geluri: merg cateva ore, distrug stomacul ("dar cu Controloc dupa").
- Injectii (Alflutop, acid hialuronic, cortizon): ajuta temporar, apoi mai rau.
- Colagen praf, glucozamina: gust, abandon dupa o luna.
- Kineto/bai: bine cat faci, apoi ca inainte. Remedii babesti: "Toate mi-au tinut vreo saptamana."
- Concluzia: "Eu nu mai vreau ceva care sa-mi taie durerea. Vreau ceva care sa repare." Nu vrea proteza, "chimicale", sala, card online - si mai ales sa mai spere degeaba.

#### Obiectii la cumparare + cum se raspunde
- "Am mai luat colagen" -> nu e doar colagen, e colagen tip I si II + gheara-diavolului: "Ai luat doar caramizile, dar constructia ardea in continuare."
- "Colagenul e doar aminoacizi" -> nu contrazice tehnic; muta pe gheara-diavolului si pe tip I si II = cartilaj, tendoane, ligamente, os, piele.
- "75 de lei pentru 30 de capsule" -> 1+1 = 60 capsule, una-doua luni dupa doza, ~1,25-2,50 lei/zi, mai putin decat o cafea; consultatia 350 lei.
- "Nu e in farmacie = teapa" -> produs in Romania, ramburs, 30 zile, telefon; ramburs in primele 10 secunde.
- "La mine e os pe os" -> testimonial "si eu credeam ca la mine e prea tarziu"; research: nu promite.
- "Iau alte pastile / stomac / inima" -> dupa masa, contraindicatii spuse onest ("teparii nu-si trec contraindicatii").
- "Cat dureaza?" -> primele semne 10-14 zile, efect deplin 6-8 saptamani.
- Tacuta "si daca iar nu merge?" -> "Nu ai cum sa pierzi decat 30 de zile in care oricum te-ar fi durut."

#### Limbajul clientului (citate verbatim)
- Durere: "Doua minute in care sunt o baba." / "trosnesc asemenea unor lemni uscati" / "parca is doua lemne care se ciocnesc" / "o redoare la genunchiul stang daca stau in repaus" / "dureri ingrozitoare si noaptea" / "ma dor oasele infiorator cand se schimba vremea"
- Frustrare: "il calmeaza de moment si apoi ii este mai rau" / "medicamente clasice cu pumnul, care ii fac stomacul...praf" / "N-am gasit nimic care sa TINA."
- Dorinta: "nu mai vreau medicamente si ingectii ajunge vrau ceva natural" / "acum pot urca scarile fara probleme"
- Neincredere: "Mama, iar ai dat bani pe prostii de pe Facebook?" / "Am comandat ceva si am primit altceva. Acum nu mai raspunde nimeni" / "Mai bine nu incerc, decat sa mai incerc o data si sa nu mearga."
- Copil adult: "Mi-ar dori sa-mi pot ajuta mama"
- Dupa: "Bunica mea alearga. Si face si placinta." / "Zi-mi si mie ce iei, ca imi iau si eu." / "Nu m-am facut mai tanara. M-am facut iar eu."

#### Competitie si sofisticarea pietei
- Sofisticare nivel 4 (urban 35-55 la 5). Constientizare: ~30% nivel 2, ~45% nivel 3 -> hook pe simptom.
- Clone de farmacie: Alevia Articlar Colagen (33,90 lei/30 cps), Doctor Herb (49 lei/60). COD: Doza de Sanatate (gheara 100 mg, fara Boswellia, 3,09 lei/zi, retur 14 zile - pe formula noua avem si noi gheara 75 mg fara Boswellia, deci nu mai batem pe doze; ramanem pe pret/zi, retur 30 zile si colagen tip I si II); Faunus Plant (lichid, "89.8%").
- Indirect: creme, plasturi pelin (cel mai periculos: 22 lei, instant), infiltratii, kineto, balneo, "nu fac nimic" (se castiga cu risc zero).
- Toti promit "reduce durerea, reda mobilitatea, regenereaza cartilajul". Spatiu liber: cronologie dubla, garantia in hook, copilul adult, somnul, post-balneo, capsula fara gust/miros.
- Control Avenora (470 zile): "Te dor articulatiile la fiecare miscare? Simti ca oasele iti «scartaie»...?"
- In creative: fara nume de competitori, doar categorii.

#### Unghiuri, mecanism si hook-uri recomandate
- C1 "Doua lemne uscate" (P0, UGC bucatarie): "Iti trosnesc genunchii ca doua lemne uscate care se freaca?" / "Am crezut ca e de la vreme. Nu era de la vreme."
- ~~C2 "Calea pe care pastilele nu o ating"~~ - NU se mai foloseste: se baza pe Boswellia (calea 5-LOX), care nu mai e in formula din 19.10.2026.
- C3 "Pentru mama ta" (P0, fiica + mama): "Mama nu-mi mai spune ca o dor genunchii. Ca sa nu ma ingrijoreze." / "Una pentru ea, una pentru tata."
- C4 "Ai muncit o viata" (P2, barbat 62-70): "Nu ma doare de batranete. Ma doare de munca."
- C5 "30 de zile" (P0, retargeting): "Nu-ti cerem sa ne crezi. Iti cerem 30 de zile."
- C6 "Intre doua serii de bai" (P2, sezonier): "La Felix ti-a fost bine. Trei luni mai tarziu, esti de unde ai plecat."
- C7 "Pielea ta stie prima" (P1): "Am inceput sa-l iau pentru ten. Am ramas pentru genunchi."
- Target Avatar: "Daca pui ambele picioare pe aceeasi treapta cand cobori, articulatiile tale iti cer ajutor de mult." / "Cate minute iti ia dimineata sa pornesti?" / "Ai luat colagen si nu a mers? Uite de ce." / "Nu-ti taie durerea. O repara." / "Nu dai niciun ban pana nu-l ai in mana". "Nepotul care nu mai cere" doar UGC, cu grija.
- Altele: "Unguentul te calmeaza de moment. Si apoi iti e mai rau. De ce?" / "Durerea care te trezeste la 3 dimineata nu e «de la vreme»."
- Checklist 300+ zile: intrebare pe simptom, o propozitie de mecanism, cronologie, testimonial nume+varsta+oras, ramburs in creative, pret taiat. Vizual: balustrada, ridicare de pe scaun fara maini, curier platit cash. Persoane de 60+ reale, UGC, ton serios-cald. Onoreaza munca, nu varsta; nu ataca medicul.

#### Ce putem si ce NU putem afirma (compliance)
- Aprobate: doar ce e pe pagina (19.10.2026): "90% dintre clientii Avenora ar recomanda Colagen Forte unui prieten", "87% simt articulatii mai suple dupa primele saptamani", "sustine articulatiile, mobilitatea si confortul". -43% / +39% nu se mai folosesc.
- Sigure: declaratii compozitionale (colagen bovin hidrolizat tip I si II 300 mg, gheara-diavolului 75 mg per capsula); gheara-diavolului "folosita traditional pentru confort articular" / "contribuie la mentinerea sanatatii articulatiilor" (atenuat); "Se comanda direct de la producator - fara adaos de farmacie." Nimic despre Boswellia / tamaie: nu mai e in produs.
- Interzise: trateaza/vindeca artroza, artrita, sciatica; regenereaza/reface cartilajul; reduce inflamatia; "alternativa naturala la antiinflamatoare"; fara efecte secundare / natural deci sigur; garantat; minune; 100%; inlocuieste medicamentele; previne artroza; evitarea operatiei (doar "pana la operatie"); "studiat clinic"; "rezultate in 5-7 zile" fara AKBA; piele ca promisiune de brand (doar observatie personala); "nu se gaseste in farmacii"; "tratament complet 2 luni".
- Personaje in halat / cu look de medic sau asistenta sunt permise (15.12.2026), dar nu spun ca sunt doctori/medici/asistente. Fara celebritati; fara "sanatatea se deterioreaza fara supliment". Disclaimer obligatoriu: "Acesta este un supliment alimentar. Cititi cu atentie prospectul/informatiile de pe ambalaj."
- EFSA: niciun claim autorizat pentru colagen (articulatii, piele, par, unghii).
- Avertismente: ulcer gastric/duodenal activ, anticoagulante sau alte medicamente, sarcina/alaptare, sub 18 ani, calculi biliari; efecte GI. Colagenul e bovin (nu marin).

#### Lacune / de verificat
- Sursa colagenului: rezolvat (bovin, 19.10.2026). CoA cu % AKBA nu mai e relevant (fara Boswellia). Ramane: marimea capsulei.
- Cifrele de pe pagina: rezolvat (90% / 87%, 19.10.2026).
- Formularile EFSA; art. 109 CNA 573/2025; lista de plante permise; aviz juridic.
- Neverificat: Google Trends RO, recenzii eMAG, Trustpilot.
- Recomandat producatorului: vitamina C (singurul claim legal cu "colagen"), UC-II, pachet 3 luni.

---

### COL - ColagenForte, unghi RIDURI (piele) - research (sursa: Market Research + Target Avatar, august 2026)

#### Fisa produs din research
> **Formula din fisa asta e VECHE.** Pe 19.10.2026 pagina de riduri arata aceeasi formula noua ca pagina de articulatii: colagen bovin hidrolizat tip I si II 300 mg + gheara-diavolului 75 mg, fara Boswellia, 1-2 capsule pe zi (sectiunea "COL - ACTUALIZARE 19.10.2026").
- ColagenForte (Avenora), pagina "Ridurile dispar, Pielea e intinerita" (avenora.ro/products/colagenforte-ridurile-dispar-pielea-e-intinerita). Supliment oral, colagen bovin hidrolizat tip I si II.
- Pe pagina (19.10.2026): "Colagenul hidrolizat de tip I si II, bine absorbit, sustine elasticitatea, fermitatea si densitatea pielii"; "iar Gheara-diavolului sustine flexibilitatea si mobilitatea articulatiilor". Per capsula: colagen bovin 300 mg + gheara-diavolului 75 mg. (Formula veche: colagen tip I 400 mg, gheara-diavolului 200 mg, Boswellia 50 mg - NU se mai foloseste.)
- Administrare: "Adulti: 1-2 capsule pe zi, dupa masa, cu un pahar de apa plata."
- 74,99 lei 1+1 GRATIS, "tratament complet pentru 2 luni"; transport gratuit peste 170 lei; garantie 30 zile "banii inapoi daca nu simti nicio diferenta"; ramburs, 24-48h (Cargus); checkout, telefon 0371 231 665, WhatsApp.
- Pagina: "Produs unic, nu se gaseste in farmacii"; testimonial "Dr. Alexandra Ionescu"; "87% observa pielea mai ferma dupa primele saptamani", "90% dintre clientii Avenora ar recomanda Colagen Forte unui prieten", "4.8 stele, 892+ reviews".
- Mecanism declarat: "Dupa varsta de 30 de ani, productia naturala de colagen scade" -> pielea pierde elasticitate, fermitate, densitate.
- ATENTIE:
  - Aceeasi formula (sau aproape identica) se vinde si ca "Colagen Forte - Sprijin pentru oase si articulatii" (eMAG). Gheara-diavolului (pe formula veche si Boswellia) = planta de articulatii, FARA mecanism stabilit pe piele -> formula de articulatii re-unghiata pe piele. Se leaga de flaconul nostru: "PENTRU ARTICULATII PUTERNICE" + silueta alergator, nepotrivit vizual cu unghiul riduri.
  - Vitamina C: reclama live zice "Cu vitamina C pentru absorbtie maxima", dar NU e pe pagina si nici in datele noastre; conceptele din research o pun in scripturi - NU o folosim pana nu e pe eticheta.
  - Reclama live mai afirma "Hidrateaza intens", "Intareste unghiile si stimuleaza cresterea parului", "Fara zahar, fara coloranti" - neacoperite de ingredientele de pe pagina.
  - 30 capsule/flacon x 2 = 60 capsule; la 1-2 capsule pe zi = 30-60 zile. Nu promite "tratament complet 2 luni".
  - Sursa colagenului: bovina (pagina, 19.10.2026), nu marina.

#### Avatar principal
- Mariana P., "Mari", 54 ani (nucleu 48-65), oras mic/mediu (Bacau, Piatra Neamt, Focsani, Slatina) sau comuna mare. Venit 2.400-4.500 lei net sau pensie ~2.000 + ajutor de la copii. Maritata 25+ ani / divortata / vaduva; copii mari, poate nepoti; la serviciu sau proaspat pensionata. Menopauza intrata/trecuta.
- Facebook 2-3 ore/zi seara (grupuri sanatate, "Femei frumoase dupa 50"); testimoniale pana la capat.
- Nu plateste cu cardul ("nu se stie niciodata"); vede coletul, apoi plateste curierul. Cumpara din farmacie si de pe Facebook. "Un sertar in baie cu opt creme incepute si neterminate."
- Nu se considera "genul care tine la aspect" -> sufera in tacere, comanda cand sotul nu e acasa, ascunde flaconul.
- Secundar: fiica adulta care cumpara pentru mama - neevidentiat, de testat.

#### Problema centrala + emotii
- Dimineata, la lumina naturala, nu se mai recunoaste: obrajii "au curs", linii la colturile gurii (pare suparata), pleoapa cazuta, gat moale, ten gri. De fapt: a devenit invizibila, imbatranirea pare ca a accelerat brusc. Plus corpul: "mi se usuca tot din interior".
- Rusine (fuge de poze); panica de accelerare; doliu dupa femeia care a fost; invidie pe colega care arata cu 10 ani mai tanara; furie (s-a sacrificat pentru toti). Fundal: autorepros ("de ce nu m-am ingrijit la 35?").

#### Frici profunde (3 noaptea)
- Sotul nu o mai doreste: "Daca apare una mai tanara, eu cu ce ma bat? Cu 29 de ani de mancare gatita?"
- Ca a trecut definitiv: "Vreau doar sa mai simt macar o data ca cineva se uita."
- Ca i se dau ani in plus: "Cand m-a intrebat aia daca sunt bunica lui Andrei, am zambit si mi-a venit sa intru in pamant."
- Ca e prea tarziu (asta o opreste sa comande, nu pretul): "Si daca iau si asta si nu se intampla nimic? Atunci inseamna ca eu sunt cazul pierdut."
- Povara pentru copii: "Nu vreau sa ajung o povara."
- Nerostita: ca nepotii o vor tine minte doar ca pe o batrana. Research: frica de teapa cu doctor fals.

#### Dorinte / transformarea visata
- Se uita in oglinda fara sa se crispeze; maxilar clar, liniile gurii estompate, pielea are "lumina", nu mai e gri.
- Machiaj 4 minute in loc de 20; un barbat intoarce capul - "dovada ca mai exista".
- Se pune in fata la poza de grup la liceu; fiica posteaza o poza cu ea "mama mea"; sotul o cuprinde de mijloc; urca doua etaje fara balustrada.
- "Costa cat o pizza", simplu, si "nimeni nu trebuie sa stie".
- Replica dupa: "Prima data am zis ca ai slabit. Nu e asta. E fata. Ti s-a ridicat fata."

#### Ce a incercat si de ce n-a mers
- Creme scumpe: "Am dat 280 de lei pe un borcan cat o nuca. Dupa doua luni, exact aceeasi fata."
- Colagen pudra/fiole: "Plicurile alea se faceau gelatina in gat. Miros de peste."
- Diete: "Am slabit din obraji, nu din burta."
- Aparate (jad, gua sha, dermaroller): "Acum stau in sertar cu bateriile duse."
- Salon: "arat bine doua zile... 250 de lei sedinta". Botox: oprita de pret si de "fetele umflate".
- Research: esec = renuntat la 3-4 saptamani, asteptari nerealiste, doze slabe.
- NU vrea: injectii, rutina de 8 pasi, salon lunar, sa renunte la mancare, sa recunoasca public, dermatolog ("Platesc 300 de lei ca sa-mi spuna ca e normal?").

#### Obiectii la cumparare + cum se raspunde
- "Colagenul luat pe gura nu ajunge la piele, se digera" (obiectia-rege) -> explicatie de mecanism (hidrolizat, peptide, absorbtie), nu promisiuni; dovezi mai rapide (articulatii) + fermitatea prezentata ca efect lent, cumulativ.
- "E de pe Facebook, e teapa" -> ramburs, curier cunoscut, retur 30 zile, firma din Romania.
- "Am mai luat colagen si n-a facut nimic" -> motiv concret: renuntat prea devreme; seteaza 8-12 saptamani.
- "74 de lei... dar trebuie 2-3 luni, deci 225" -> calculeaza cura completa; garantia.
- "De ce nu e in farmacie?" -> fara adaos, direct de la producator, produs in Romania (de verificat).
- "Iau pastile de tensiune, am tiroida" -> administrare simpla + fraza clara de siguranta.
- "De ce are ingrediente de articulatii?" -> explicata onest, nu ascunsa.
- "Garantia exclude ramburs" / "e ieftin, deci subdozat" / "recenzii false" -> spus explicit ca garantia acopera ramburs (dupa verificare), doze exacte in mg, recenzii verificabile.

#### Limbajul clientului (citate verbatim)
- Durere: "Nu vreau sa fiu de 30. Vreau doar sa nu mai arat ca o femeie obosita de 65 cand am 54." / "In doi ani am imbatranit cu zece. Daca merge tot asa, ce fac peste inca doi?" / "Doamne, aia sunt eu in poza? Stergeti-o, va rog."
- Doliu/frustrare: "Imi lipseste femeia aia. Chiar imi lipseste, ca un om care a murit." / "Eu m-am dat toata. Uite ce a ramas din mine. Nici macar fata nu mai e a mea." / "Ea are 55 ca mine. Nu se poate. Ori face ceva, ori a furat o gena de undeva."
- Ce aude: "Da, ma, esti bine. Ce vrei la varsta noastra?" / "Mama, arati obosita. Te-ai uitat azi in oglinda?" / "Vai, ce bine arati! Mai ales pentru varsta ta." / "Voi doua sunteti surori? A... e mama ta? Scuze, scuze." / "Bunico, de ce ai linii pe fata?"
- Neincredere: "Iar ai luat vreo porcarie de pe Facebook? Iti iei si asta si tot aia ramai." / "Nu-mi bag chestii in fata. ... Prefer ridurile." / "Imi iau, dar nu spun nimanui."
- Dupa produs: "Mama, serios acum, ce folosesti? Vreau si eu." / "Cand te-am vazut ca iei chestia aia am zis ca e o prostie. Imi iei si mie un flacon cand mai comanzi?"

#### Competitie si sofisticarea pietei
- Sofisticare Schwartz 3.5/5 (saturata + inceput de deziluzie); constienta 3/5.
- Toti competitorii COD folosesc acelasi template (intrebare-durere, "dupa 30 colagenul scade", bife, bundle, garantie, stele) - inclusiv Avenora.
- Directi (doar context): 21Collagen (173 lei, garantia exclude ramburs), ColagenPlus (219 lei), Swedish Nutra (108,28 lei), Doppelherz (farmacie), Faunus Plant (TikTok educational 30.4M vizualizari). ColagenForte = cel mai ieftin (poate parea "subdozat").
- Indirecti: botox (EUR 150-600/sedinta), microneedling (310-610 lei/sedinta), retinol, masti LED, gua sha, supa de oase.
- Neincredere de canal: retele de frauda Facebook -> doctor fals -> comanda telefonica (Recorder, DIICOT).
- Spatiu liber: onestitate + dovada (timeline realist, doze transparente, medic verificabil, garantie la ramburs) - nimeni nu face asta.

#### Unghiuri, mecanism si hook-uri recomandate
- Strategie 90 zile: produs superior/onest + depozitionare non-defensiva (fara "spre deosebire de brandurile-teapa"). Ordine: durere -> mecanism onest -> dovada -> oferta; hook pe problema, rezolvare in primele 10 secunde; ton cald, serios, fara umor.
- Format: 70/30 UGC/profesional; femei reale 35-65 acasa; 15s rece + 45-60s retargeting.
- Din avatar: vinde "OGLINDA DIMINEATA", nu "ridurile"; da-i permisiunea ("nu e vanitate, e ce ti-a luat menopauza inapoi"); cremele lucreaza la suprafata, problema e sub piele - ia-i vina de pe umeri; dovada sociala cu varsta si oras; articulatiile = al doilea front.
- 1 "Momentul oglinzii" (poza veche langa reflexia de azi): "Am vazut o poza de la nunta si pentru o secunda nu m-am recunoscut." / "Nu ridurile ma deranjeaza. Ma deranjeaza ca arat mai obosita decat ma simt."
- 2 "Ce simt primul" (jurnal pe saptamani, articulatii intai, piele apoi; transforma formula in avantaj): "Genunchii mei au simtit diferenta inainte sa o vada pielea mea. Iata de ce conteaza."
- 3 "Doctorul real" (licenta pe ecran; necesita medic real): "Nu sunt platita sa spun ca e un miracol. Sunt aici sa-ti spun adevarul despre colagen."
- 4 "Matematica" (static/carusel, tabel pret/timp/invaziv): "Ai calculat vreodata cat ai cheltuit anul asta pe creme care n-au facut nimic?" / "Nu-ti promitem ca inlocuim Botoxul. Iti promitem un prim pas onest, la un pret onest."
- 5 "Da-i 8 saptamani" (jurnal video datat): "Am renuntat la colagen prima data dupa 3 saptamani. A doua oara, am asteptat 8. Diferenta a fost uriasa."
- Alte hook-uri: "Ridurile si lipsa de elasticitate te fac sa pari mai obosita decat te simti?" (al Avenora, dovedit) / "Nimeni nu-ti spune de ce cremele antirid nu ajung niciodata sub piele"
- Sezon: sept-nov "incepe inainte de sezonul rece".

#### Ce putem si ce NU putem afirma (compliance)
- Sigur: "sustine", "vizibil"; colagenul scade cu varsta; dozele exacte de pe pagina (300 mg colagen bovin tip I si II, 75 mg gheara-diavolului per capsula); 1-2 capsule pe zi dupa masa; 8-12 saptamani pentru piele ("nu peste noapte"); confort articular ca beneficiu al gherii-diavolului; garantie 30 zile.
- NU:
  - "Ridurile dispar", "in doar cateva saptamani" (inversare + timeline optimist).
  - Claim-uri de boala, comparatii de eficacitate nedovedite (politica Meta).
  - Ca gheara-diavolului actioneaza pe piele; orice mentiune de Boswellia / tamaie (nu mai e in produs); ca un colagen aplicat local "patrunde" in piele.
  - Doctori falsi/neverificabili sau celebritati neautorizate (tiparul retelelor de frauda); "Dr. Alexandra Ionescu" neverificat.
  - Vitamina C, unghii/par, "hidrateaza intens", "garantie si la ramburs", "produs in Romania" - doar dupa verificare. "87% observa pielea mai ferma" e pe pagina (19.10.2026): doar citat exact. Stelele nu intra in reclame.
  - "Inlocuieste botoxul"; nume de competitori; atac explicit la "branduri-teapa"; countdown-uri false.
- Siguranta: gheara-diavolului are contraindicatii reale (ulcer gastric, anticoagulante sau alte medicamente, sarcina/alaptare) - fraza clara pentru cine ia medicamente.

#### Lacune / de verificat
- Formula de articulatii pe unghi de piele (acelasi produs ca SKU-ul "oase si articulatii") - reformulare sau cadru onest "whole-body".
- Vitamina C: in reclama, nu pe pagina.
- Daca garantia de 30 zile acopera comenzile ramburs.
- "Dr. Alexandra Ionescu" - negasit ca dermatolog.
- "87%"/"90%" fara metodologie; "4.8 stele, 892+ reviews" - neverificabile.
- Cumparare unica vs abonament - de confirmat. Confuzie de nume cu BioColagen Forte.

---

### VEN - Crema cu Venin de Albine - research (sursa: Market Research + Target Avatar, 21 august 2026)

#### Fisa produs din research
- VENINalbine - Crema hidratanta, borcan 60 g, Avenora. Ingrediente: venin de albine, 5% acid salicilic, melaleuca, borneol (borneolul doar pe eticheta fizica, nu pe pagina). Procentul de venin NU e publicat.
- Pagina, verbatim: "Venin de albine - Sustine regenerarea si elasticitatea pielii"; "Acid salicilic - Exfoliaza bland si ajuta la estomparea aspectului petelor"; "Ulei de arbore de ceai - Calmeaza pielea predispusa la iritatii"; "Estompeaza petele pigmentare"; "Calmeaza inflamatiile si iritatiile"; "Buna pentru toate tipurile de piele".
- Pret: 59,99 lei, ancorat la 129,99 (-50%), countdown "50% REDUCERE Expira in 15:00". Garantie "30 zile retur si banii inapoi". Cargus 24-48h, ramburs, transport gratuit peste 170 lei, telefon 0371231665.
- Pagina: 4.9 / "peste 1.341 recenzii" dar zero recenzii afisate; "87% vad pielea mai curata..." fara metodologie; testimonial "Dr. Elena Vasilescu" neverificat.
- Canal: Facebook/TikTok -> landing COD, 45-70 ani, rural + peri-urban. Winner Avenora pe venin: 564 zile, 1,31M reach.
- Mecanism realist: pete = acidul salicilic, NU veninul; calmare = venin + melaleuca + borneol. Timpi: calmare/hidratare = zile; excrescente = zile - 4 saptamani; pete = 2 saptamani - 3 luni (median 6-8 saptamani). Se comunica separat.
- DE SEMNALAT vs date existente:
  - Eticheta din spate: "Fabricat in China", importator GROWTH SRL, jud. Sibiu -> fara poveste de origine romaneasca.
  - Pret 59,99 (nu 60 fix); scripturile din research zic "59 de lei".
  - Pagina: "Calmeaza inflamatiile si iritatiile" vs ambalaj "calmeaza iritatiile".
  - Negii: avatarul ii face ancora secundara; research-ul cere reducerea lor in corpul reclamei.
  - Garantie 30 zile aici vs 14 zile la Crema Puterea Albinei (acelasi magazin).
  - Ambalaj/culori confirmate identic (cub negru, faguri si albina aurii, borcan ambra, crema galben-canar opaca, NU alba).

#### Avatar principal
- Maria Vasilescu, 58 ani (banda 45-70, nucleu 52-65); oras mic (Ramnicu Valcea, Barlad, Alexandria) sau sat mare langa oras. Pensie 1.900-2.600 lei / salariu 3.000. Copii mari, unul afara; nepoti pe WhatsApp.
- Pe Facebook (grupuri de retete, "leacuri babesti"); ramburs ("am auzit ca-ti fura banii de pe card"); nu returneaza din rusine.
- Simptome: pete maro pe fata si dosul mainilor (ultimii 3-4 ani, se inmultesc); "negi" pe gat/subrat/piept care se agata in lantisor; piele uscata care o mananca iarna.
- A incercat: creme farmacie 30-80 lei, leacuri babesti, Gerovital/Farmec/Doina, dermatolog/laser, ascunderea.
- Secundare: Elena 47 (pete pe pometi, ser de 190 lei esuat, vrea mecanism logic); Doamna Ioana 71 (piele subtire, vanatai, comanda telefonic, cel mai bun LTV); Fiica 34 (cumpara pentru mama, cu cardul, neexploatata).

#### Problema centrala + emotii
- Pielea arata mai batrana decat se simte ea. Ridurile le-a acceptat; petele "arata a neglijenta", negii "a boala, a ceva ce se ia". S-a retras: mainile sub masa, maneca lunga in iulie, fara poze.
- Rusine: "Parca-s nespalata."
- Panica sub prag ca nu e de la soare.
- Doliu dupa fata ei: "Aia eram eu. Asta cine e?"
- Furie ca a fost pacalita.
- Resemnare: "Lasa, ca la varsta mea..."

#### Frici profunde (3 noaptea)
- Ca e cancer de piele ("Cat timp nu m-am dus, inca nu am nimic.") - NU se foloseste in copy.
- Ca sotul nu se mai uita la ea: "Cine s-ar mai uita la asta?"
- Ca a devenit doar "batrana": "Am devenit mama-mare si nici nu m-a intrebat nimeni."
- Ca lumea o crede murdara/molipsitoare: "A vazut. S-a ferit."
- Ca da iar 60 de lei degeaba: "Iar ai luat de pe internet, mama?"
- Plus: ca se inmultesc, ca o arde si ramane cicatrice, ca revin, alergie la albine.

#### Dorinte / transformarea visata
- "Sa ma trezesc si sa nu ma mai gandesc la fata mea. Sa fiu doar eu, curata si ingrijita, nu femeia cu pete."
- Scene: aprinde lumina mare in baie fara sa inspecteze; isi pune lantisorul nepurtat de doi ani; maneca scurta in iulie; da banii in palma vanzatoarei; sta in fata la poza de familie; nepotul ii ia mana si nu observa nimic.
- Confirmarea altora: sotul "Ce-ai facut? Arati altfel."; vecina "Ai fost la laser?". Devine cea care recomanda.
- Fara fond de ten pe maini, fara clinica, ceva natural, un singur borcan.

#### Ce a incercat si de ce n-a mers
- Media 4-8 solutii, 3-10 ani: "Nu mai am incredere in nimic... Dar tot ma uit, ca poate..."
- Creme de farmacie: "Am pus-o doua luni. Nimic." Marci romanesti: "bune de hidratat, dar pe pete nu fac nimic."
- Leacuri (lamaie, otet, rostopasca, ulei de ricin): "Cu lamaie m-am ars... pata a ramas acolo."
- Dermatolog: "250 de lei consultatia... 700 de lei sedinta, si trebuie 4-5. De unde?"; recidiva dupa laser.
- Tipare: prea slabe (fara exfoliant) sau prea agresive (ard pielea din jur), abandon la saptamana 3, fara SPF.
- NU accepta: dermatolog, rutina cu multi pasi, cardul, coji/arsura, 6 luni de asteptare ("Daca in trei-patru saptamani nu se vede NIMIC, l-am aruncat").

#### Obiectii la cumparare + cum se raspunde
- "Am mai luat creme" -> recunoaste in hook + motiv mecanic diferit (acid 5% + venin calmant vs hidratanta).
- "Sunt alergica la albine" -> test pe incheietura 24h, mod de utilizare clar, "potrivita pentru toate tipurile de piele".
- "O sa ma arda" -> acidul lucreaza, veninul calmeaza + "evita conturul ochilor".
- "60 de lei? E ceva la mijloc" -> plata la primire + comparatia cu clinica; nu vorbi de gramaj.
- "E o teapa" -> telefon RO in reclama, firma reala, retur, ANPC/SOL, recenzii cu nume, varsta, oras.
- "Cat trebuie?" / "Nu vad nimic in 3 saptamani" -> orizont explicit + semn intermediar (furnicatura, ziua 3) + arcul "s-a inrautatit, apoi a scazut".
- "Borcanul e mic" -> in mana, langa o moneda, plin.
- "Miroase" -> "miros natural de plante, dispare in cateva minute".
- "Revine" -> onest: petele revin fara protectie solara.
- "Poate e cancer" -> spune-o primul (vezi compliance).

#### Limbajul clientului (citate verbatim)
- Durere: "papilomi, negi.. cum s-or mai numi, astia fac viata un chin." / "sunt ca nisti viermisori" / "ca un colier la baza gatului" / "Parca-s nespalata." / "nici nu stiu ce sunt"
- Frustrare: "Pun fond de ten peste si tot se vede." / "Vara port bluza cu maneca lunga. Transpir, dar nu ma vede nimeni." / "Mainile ma dau de gol, nu fata." / "ma lupt si eu de aproximativ 3 ani de zile"
- Ce aude: "Lasa, mama, ca la varsta ta e normal." / "Bunicoo, ce ai pe mana?" / "Tu chiar crezi ca o crema de 60 de lei face ce nu face laserul?"
- Neincredere: "Eram putin sceptica in privinta veninului de albina, dar chiar functioneaza." / "Eu platesc cand primesc. Punct."
- Dorinta: "Dati-mi UN borcan si spuneti-mi cand sa-l pun."
- Dupa produs: "Doamna Maria, dumneavoastra intineriti, nu altceva." / "Eu ti-am zis ca-i aruncare de bani. Recunosc ca m-am inselat."
- Termeni: "pete maronii", "pete inestetice", "alunite", "negi", "sa mi le arda".

#### Competitie si sofisticarea pietei
- Sofisticare 4 (spre 5) pe problema; 2-3 pe mecanismul "venin" in RO = arbitrajul. Awareness 3 (constient de solutie).
- 27 SKU-uri cu venin in RO: COD 49,99-98 lei (geaman de formula venin + acid salicilic la 69,99; spray venin 57; lider negi la 74); marketplace 100-120 g la 69-79; in farmacie veninul e categorie de articulatii.
- Indirecti: dermato-cosmetice pigmentare 136-218 lei; antiveruci de farmacie 27,99; clinica 450-700 lei total (consultatie 270-330); remedii gratuite (otet, rostopasca, tea tree).
- Promit: "elimina negii", "fara durere, fara doctori", "fara injectii", procente, cifre de clienti inflate.
- Spatiu liber: mecanismul "acid + calmant"; mostenirea apicola; maini/gat/decolteu; vanatai pe piele subtire; 1+1 (nimeni in categorie); targetare 50-65 (nimeni).

#### Unghiuri, mecanism si hook-uri recomandate
- Mecanism: "Acidul salicilic 5% inmoaie si exfoliaza bland stratul intarit de deasupra petelor. Veninul de albine tine pielea calmata cat timp acidul lucreaza. De asta o poti folosi in fiecare zi, si pe fata - fara sa te arda ca produsele de farmacie."
- C1 "Acidul lucreaza. Veninul calmeaza." (principal): de ce n-a mers nimic. Hook: "Ori prea slaba, ori te arde. De asta nu ti-a mers."
- C2 "Ziua 1. Ziua 3. Ziua 7." (volum): aceeasi mana/lumina, fara filtru, furnicatura la ziua 3. Hook: "14 zile. Aceeasi mana, aceeasi lumina, fara filtru."
- C3 Mostenire apicola (advertorial 49-65): "Bunicile stiau. Noi am uitat." Fara origine inventata.
- C4 Maini: "Fata poti sa o machiezi. Mainile, nu."
- C5 Saptamana 3 (onestitate, scade retururile): "Saptamana 3 e cand majoritatea renunta. Si e exact cand incepe sa se vada."
- C6 1+1 GRATIS 99 lei (recomandare, nu oferta existenta): "Al doilea borcan e pentru cine vrei tu."
- De testat: vanatai pe piele subtire (zero risc, zero competitie); piele uscata iarna; "ia-i mamei tale".
- Hook-uri verbatim: "Anul trecut era unul. Acum sunt sapte." / "280 de lei consultatia. Inainte sa te atinga cineva." / "Furnicatura din primele minute? Aia e semnul ca lucreaza." / "Stiu. Ai mai auzit asta. De cinci ori." / "Nu platesti nimic pana nu tii borcanul in mana." / "Crema e galbena. De aia." / "60 de grame. Doua luni. 60 de lei." / "Mi-am dat seama ca imi tin mainile sub masa" / "M-am uitat la pozele de Craciun si nu eram in niciuna" / "Nu tu ai gresit. Cremele obisnuite doar hidrateaza suprafata"
- Executie: incepi cu pielea/mecanismul, niciodata cu borcanul; UGC feminin "Am descoperit" sau faceless cu text mare; 15-25s; real, serios; dovezi: crema galbena macro, borcan langa moneda, maini reale cu vene, sigiliu, curier + cash. Vina mutata de pe ea pe exterior. Furnicatura pre-incadrata: usoara, trece.

#### Ce putem si ce NU putem afirma (compliance)
- Aprobate: claim-urile de pe ambalaj (reduce petele pigmentare, calmeaza iritatiile, hidrateaza in profunzime) + "potrivita pentru toate tipurile de piele". Citatele din avatar sunt voce de prospect, nu claim-uri.
- Regula: agresivitatea in HOOK; corpul doar verbe cosmetice (estompeaza aspectul, calmeaza, inmoaie, exfoliaza, hidrateaza, ajuta, sprijina, poate).
- Petele se atribuie acidului salicilic 5%, NU veninului (literatura: veninul creste melanocitele - claim neaparabil). Veninul doar pe calmare, confort, regenerare.
- INTERZIS: alunite (deloc); "elimina negii", "remover", "corector de alunite"; "fara doctori"; "fara cicatrici"; procente de succes / "0 riscuri" / "100% sanse"; "Recomandat de dermatologi"; promisiuni "in 3 zile"; orice aluzie la cancer in copy; origine romaneasca inventata; statistici neverificabile; personajul (chiar in halat) nu spune ca e dermatolog/medic; "Stoc limitat" fals.
- Formulari sigure: "inainte sa ajungi la clinica, incearca asta"; "nu mai lasa lucrurile asa cum sunt"; "cand ai observat ultima data ca s-a facut mai mare?"; "Inmoaie si exfoliaza pielea intarita".
- Negi: cel mult in hook, verbe cosmetice dupa, reducere progresiva.
- Avertismente: test patch 24h; evita conturul ochilor; SPF; "Daca o pata isi schimba forma, culoarea sau sangereaza, mergi la medic."
- Pretul din reclama = pretul incasat de curier.

#### Lacune / de verificat
- Procentul de venin; testimonialul "Dr. Elena Vasilescu" si "87%".
- Sourcing "Fabricat in China" - decizie de brand.
- Garantia 30 vs 14 zile; formularea "chiar daca ai deschis borcanul".
- Lipsesc: ANPC/SOL, recenzii individuale, insert in romana, aplicator. Risc de miros (borneol + melaleuca).
- Neaccesate: Reddit, comentarii TikTok/Instagram (de cules manual ~30), eMAG, Trustpilot, Q&A Amazon; influenceri RO 45+ neverificati; hashtag-uri RO netestate; unele preturi concurenti neverificate (ex. Gerovital 83,96).

---

### TAUR - TaurMax - research (sursa: Market Research + Target Avatar, 21 august 2026)

#### Fisa produs din research
- Produs: TaurMax - Spray pentru potenta, spray sublingual; "supliment lichid pe baza de plante, nu un medicament". SKU AVE0016, vendor Avenora.
- Magazin: **Avenora** (avenora.ro/products/taurmax-spray-pentru-potenta). Reclamele ruleaza de pe pagina FB separata "Secretele Pasiunii" (firewall de brand), nu de pe pagina Avenora. Prima reclama: 16 iulie 2026.
- Ingrediente: Damiana (Turnera diffusa), Ginseng rosu (Panax ginseng), Ginkgo Biloba, Tribulus terrestris (Coltii-babei), in alcool etilic farmaceutic 37% (solvent). **Fara cantitati nicaieri**: fara ml, mg, raport de extract, nr. de doze, producator, nr. de notificare.
- ATENTIE: copy-ul reclamelor Meta listeaza si **Guarana** ("Formula cu Ginseng, Guarana, Damiana, Ginkgo Biloba si Tribulus Terrestris"); pe pagina nu apare. De verificat pe eticheta.
- Utilizare: "4-5 pufuri sub limba, cu aproximativ 30 de minute inainte"; "cura de 2-3 saptamani, repetata". Pagina spune simultan "efect in cateva minute" (contradictie).
- Pret: 79,99 lei afisat, "de la 140 lei", "-50% DOAR AZI Expira in 15:00" (reducere reala 42,9%). In Shopify varianta = 140,00 lei, compare_at nesetat; nu se stie ce se incaseaza. O singura unitate, fara bundle/upsell. Transport gratuit peste 200 lei; taxa sub prag nedeclarata.
- Garantie: pagina "30 de zile garantie: banii inapoi daca nu simti nicio diferenta"; politica reala: 14 zile, produs nefolosit, retur ~20 RON platit de client (contradictie).
- Canal: ramburs (si card), comanda principala pe WhatsApp/telefon 0371231665, Cargus/Sameday, "Colet 100% discret: ambalaj neutru, fara nimic scris despre continut", livrare 24-48h (FAQ: 1-3 zile; T&C: 2-5 zile).
- Mecanism declarat: absorbtie sublinguala ("nu trece prin stomac", "se absoarbe rapid si direct") + ginkgo "sustine circulatia". Nedovedit pentru produs.
- Ambalaj/culori: nedescrise (research-ul nu a vazut imagini).
- Dovezi de pe pagina = sintetice/riscante (4.8, "peste 4.000 recenzii", 96%, 98%, 90%, "Dr. Andrei Georgescu" neverificabil). NU se refolosesc.
- Reclama VO spune "E fabricat in Romania" - pe pagina TaurMax nu apare; de verificat.

#### Avatar principal
- Marian Dobre, 54 ani (banda 45-68, varf 50-60). Oras mic/comuna, casatorit 20-30 ani, 2 copii mari. Sofer, sudor, paznic, mic patron; 3.500-6.000 lei. Burta, tensiune, poate glicemie, 1-2 pastile dimineata, fumeaza, bere.
- Online: Facebook/TikTok in pat, seara tarziu. Plateste doar ramburs; nu intreaba la farmacie, nu merge la doctor "pentru asa ceva".
- Research: nucleu "Barbatul care refuza verdictul" (Vasile, 56, ~45% din vanzari); cumparatori ~70-75% barbatul, 25-30% partenera.
- Secundar: **Sotia care rezolva** (Mihaela, 51, ~25%, cel mai rapid in crestere) - cumpara pe ascuns, il lasa pe noptiera. Tert: incercatorul serial (Cristian, 44, ~20%). Tanarul 27 ani - nu se vizeaza.

#### Problema centrala + emotii
- "Nu mai poate cand vrea. Si a inceput sa evite sa vrea, ca sa nu se faca de ras." Rutina de evitare: se culca dupa ea, se preface obosit, adoarme la meci, se cearta pe fleacuri. Durerea reala: momentul in care el vede ca ea a vazut.
- Rusine adanca: "Sunt un barbat care nu poate. Asta sunt acum."
- Frica anticipativa: "Doamne, sa mearga. Te rog sa mearga."
- Umilinta: ea se intoarce cu spatele: "lasa, nu-i nimic".
- Furie pe corp: "Am 54 de ani, nu 84."
- Resemnare: "Poate s-a terminat partea aia din viata mea."

#### Frici profunde (3 noaptea)
- Ca il inseala / o sa-l insele: "Ce sa faca, saraca? Are 50 de ani, nu 80."
- Ca e definitiv, prima dovada ca imbatraneste.
- Ca are ceva grav (inima, diabet, prostata): "Daca ma duc si imi zice ca am ceva la prostata, ce fac?"
- Ca ea vorbeste cu sora/prietena si e compatimit.
- "O sa mor fara sa mai simt asta o data."
- Research: infarct de la pastila, dependenta, sa afle curierul/farmacista, sa fie pacalit iar.

#### Dorinte / transformarea visata
- "Sa nu-mi mai fie frica seara." Vinde linistea, nu performanta.
- Scena: sambata seara, ea iese de la dus cu parul ud, el o ia de mijloc in bucatarie; dupa, "nu ma uit la ceas, nu ma rog in gand sa mearga"; a doua zi "ma barbieresc. Fara motiv."
- Sa poata cand vrea; sa reziste "cat sa nu-i fie rusine", nu ore; sa revina pofta; un "as in maneca" in sertar, stiut doar de el.
- Research: rasplata = oprirea monitorizarii; marker de succes = revenirea erectiilor de dimineata; "a doua partida" (dorinta romaneasca, libera); "ca la 20 de ani".

#### Ce a incercat si de ce n-a mers
- Pastila albastra: rusine la farmacie, durere de cap, fata rosie, frica pentru tensiune.
- Pastile din bazar cu tigru/rinocer: "Bani aruncati."
- Leacuri babesti (telina, miere cu nuci): "Am ramas cu gustul, nu cu altceva."
- Sala / lasat de fumat: abandonate. "E de la stres" - concediul n-a schimbat nimic.
- Research: 3-6 tentative (farmacie, tonice chinezesti, spray-uri care amortesc, sildenafil de la prieten). Rana: "a functionat si apoi l-au schimbat". Atitudine: resemnat-sceptic.

#### Obiectii la cumparare + cum se raspunde
- "Apa chioara, toate sunt la fel" -> om ca el, cu nume/varsta/oras; garantie testata.
- "Periculos cu tensiunea/inima" -> e pe baza de plante, ce e inauntru, consulta medicul daca iei tratament; raspuns direct.
- "La mine e mai grav / prea batran" -> om mai in varsta, cu problema mai veche, care si-a revenit.
- "Vede nevasta/curierul" -> colet neutru, spus explicit si repetat (argument de vanzare major).
- "Daca nu merge?" -> numar de telefon romanesc vizibil, conditii de retur clare, ramburs.
- "Spray-urile amortesc" (obiectia #1) -> "Sub limba. Nu pe piele. Nu amorteste nimic." in primele 5 secunde.
- "O sa fiu dependent?" -> raspuns onest; nimeni din piata nu raspunde.
- "E Viagra ascunsa?" -> buletin de laborator "fara PDE-5" (inca inexistent).
- "Recenziile sunt false / cine va plateste" -> dovezi verificabile, nespectaculoase.
- "Flaconul e mic" -> comunica doze, nu ml.

#### Limbajul clientului (citate verbatim)
- Durere: "Se scoala, dar nu tare. Sau se scoala si se lasa la jumatate." / "Ma gandesc la asta cu 3 ore inainte si deja mi-e frica." / "cand ma dezbrac, moare" / "Erectiile matinale sunt extrem de rare si foarte slabe."
- Relatie: "Lasa, nu-i nimic. Nu mai conteaza oricum la varsta noastra." / "De doi ani te uiti la mine ca la o soba." / "Sotul meu se prefacea ca doarme ca sa nu trecem prin asta iar"
- Frustrare/esec: "Poate era ciment, ma." / "Incercasem de toate, numai bani aruncati pe geam" / "au bagat Viagra in el si de asta functiona"
- Resemnare: "Trebue sa te obisnuesti cu gindul ca ce a fost nu va mai fi"
- Neincredere/discretie: "Sa-mi vina coletul, sa-l vad, sa-l pipai, si atunci platesc." / "Apa de ploaie" / "fara reteta. De unde?"
- Doctor: "Pai, domnu' Dobre, la 54 de ani cu tensiunea si greutatea dumneavoastra... e normal."
- Trigger proba: "nu prea mai am ce sa pierd"
- Dupa: "Nu s-a terminat. Am crezut ca s-a terminat si nu s-a terminat." / "nevasta-mea a zis ca se roaga pentru sanatatea celui care le-a inventat." / "m-am simtit iar barbat"

#### Competitie si sofisticarea pietei
- Sofisticare Schwartz 4/5 cu buzunare de 5; constientizare 3,5/5 (~75% la nivelurile 2-3 -> hook de simptom/credinta, nu nume de produs).
- Categorii: capsule D2C COD (toate cu 3-5 trepte de bundle), farmacii (11 din 23 SKU sub 79,99 lei), spray-uri topice 27-82 lei (amortesc), branduri CPA, sildenafil gri 2,89 lei/pastila.
- Saturat: viteza, durata, "100% natural", discretie, fara reteta.
- Liber: mecanismul sublingual (nimeni in RO), nisa 50+ cu demnitate, "a doua partida", dependenta, siguranta pentru omul cu tensiune, "aceeasi formula, mereu pe stoc", dovada de laborator.
- Pozitionare: mecanism nou ("Nu tu ai esuat. Formatul a esuat.") + identitate "taur" la volum redus + discretie/ramburs.

#### Unghiuri, mecanism si hook-uri recomandate
- Mecanism: capsula trece prin stomac; TaurMax se pulverizeaza sub limba, se absoarbe direct; nu pe piele, nu amorteste; 20 de minute. Vorbeste de ruta si senzatie, nu de biodisponibilitate.
- Structura castigatoare: hook explicit in VO, text scris igienizat ("Redescopera echilibrul si vitalitatea naturala"); final mereu pe logistica (ramburs + colet discret + garantie).
- Winnere actuale: "Sotul meu se prefacea ca doarme..." (voce feminina, scaling hard); "noptiera" cu pivot "fetelor, asta nu e pentru el, e pentru voi" (cel mai rapid); "La 55 de ani ma fac de rusine in fata ei"; static #1 "Foloseste spray natural, nu pastila albastra".
- Concepte: 1 "Capsula a esuat, nu tu" (timelapse capsula in apa vs puf sub limba); 2 "L-am lasat pe noptiera" (sotia, prioritate 1); 3 "La 58 de ani, nu la 20" (demnitatea varstei, farmacista care iti cunoaste familia); 4 "Douazeci de minute" (cronometru 00:20, ritual 4 pufuri); 5 "Ce scrie pe colet" (doar maini si cutie neutra, evergreen); 6 "A doua partida" (barbat 45, bucatarie la 1:30); 7 "Ce e in flacon" (blocat pana exista analiza); 8 "O sa fiu dependent?".
- Vizual: domestic real (dormitor, noptiera, bucatarie), barbat 55-60 fara luciu, femeie 35-55 fara machiaj, solo, 25-41 s.
- Hook-uri: "Nu tu ai esuat. Capsula a esuat." / "Sub limba, nu pe stomac. De asta se simte altfel." / "L-am comandat eu. Lui nu i-am spus nimic." / "Nu e spray din ala care amorteste." / "Nu inlocuieste pastila albastra. Nici nu incearca." / "Fara reteta. Fara farmacie. Fara sa afle nimeni." / "Multi barbati trec prin asta si nu spun nimanui." / "Prima data mergea. A doua oara - gata."

#### Ce putem si ce NU putem afirma (compliance)
- Nu exista NICIO mentiune de sanatate autorizata UE pentru erectie, potenta, libido; damiana, ginseng, ginkgo, tribulus - nerevendicabile. Ordin MS 1069/2007 art. 6(2): fara prevenire/tratare/vindecare de boala.
- INTERZIS: "vindeca", "trateaza disfunctia erectila", "erectie puternica la comanda", "erectii de fier, ore intregi", "efect in cateva minute", "creste testosteronul", "100% natural" (are 37% alcool), "miracol", "garantat 100%", "inlocuieste Viagra", superlative ("cel mai bun"), 98%/90%/40%, rating 4.8/4.000, personaj care spune ca e medic/"specialist"/sexolog (halatul e permis, declaratia nu), testimoniale inventate, nume de medicamente sau concurenti, contor fals.
- Meta: interzis "Ai probleme cu erectia?" (atribute personale), focus pe placere/performanta, imagine negativa de sine; target 18+. Registru intunecat doar empatic ("nu esti singurul"), nu acuzator.
- Reformulari sigure: "Multi barbati simt, la o anumita varsta, ca nu mai au energia de altadata"; "Sustine vitalitatea si tonusul masculin"; "Formula botanica, fara reteta"; "Se administreaza cu 20-30 de minute inainte"; "Formula pe baza de extracte de plante, in suport hidroalcoolic"; "Nu e doar in capul tau" (in loc de "Potenta nu se pierde in cap, se pierde in vasele de sange"); "bine tolerat de majoritate" (nu "fara efecte secundare").
- Sigur si adevarat: fara reteta, colet neutru, plata la livrare, fara card, administrare sublinguala, "Rezultatele pot diferi de la o persoana la alta".
- Avertismente: doar adulti; nu depasi doza; contine alcool 37%; consulta medicul daca urmezi tratament (inima, tensiune); lipseste avertismentul ginkgo/anticoagulante.
- TikTok mai strict decat Meta.

#### Lacune / de verificat
- Pretul real incasat: 79,99 sau 140 lei.
- Guarana in formula? Volum flacon (ml), mg per extract, nr. de doze.
- "Fabricat in Romania" adevarat?
- Dr. Andrei Georgescu - real si consimtit?
- Firma, CUI, Reg. Com., nr. de notificare MS - nepublicate.
- Garantie 30 vs 14 zile; taxa transport sub 200 lei.
- Advertorial in funnel? (research nu a gasit). Analiza "fara PDE-5" - inexistenta.
- Culori, eticheta - nevazute. Prevalenta DE in Romania - fara studiu; nu se publica procente.

---

## Note pentru cine instaleaza / actualizeaza

- `media_id`-urile din Higgsfield sunt specifice unui **cont** - nu se salveaza aici. La prima rulare pe cont nou, re-incarca pozele (`media_upload_widget`) si, daca e nevoie, re-scrape produsele (`show_marketing_studio fetch`).
- Skill-urile stau **local**, pe fiecare calculator - nu se sincronizeaza automat intre colegi. La fiecare versiune noua, fisierul `.skill` se retrimite si se reinstaleaza ("update and replace").
- Tine `knowledge.md`-urile scurte si exacte. Cand adaugi un produs nou: cod, descriere fizica, componente/ingrediente cu numere, claim-uri, target, greseli de evitat, texte aprobate, si pune pozele in `produse/<COD>/poze/`.
- De facut: `produse/CARD/` si `produse/TAUR/` (knowledge.md + poze reale). Cand se rezolva un conflict din lista de mai sus, actualizeaza si `knowledge.md`-ul produsului.
- De facut (19.10.2026): `produse/COL/knowledge.md` are inca formula veche (colagen marin tip I 400 mg, gheara-diavolului 200 mg, Boswellia 50 mg, 24 g, -43% / +39%). Pana se rescrie, sectiunea "COL - ACTUALIZARE 19.10.2026" din acest fisier o bate. Cand vin poze noi cu eticheta noua, se pun in `produse/COL/poze/`.
- Research-ul (aug 2026) se actualizeaza cand vin documente noi de Market Research / Target Avatar: se pastreaza aceeasi structura pe produs.