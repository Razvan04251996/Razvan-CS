---
name: "winner-mentality-razvan-test-repo"
description: "Copia de test a lui Razvan pentru winner-mentality: top 3 winnere all time + recente pe un produs de-al nostru și pe concurență, cu hook și unghi. La /winner-mentality-razvan-test-repo."
---

# Winner Mentality - copia de test a lui Razvan

Copie a skill-ului `winner-mentality` (07.12.2026). Regulile noi le adaugă Razvan doar aici, la secțiunea „Reguli adăugate de Razvan”, ca să nu se încurce cu originalul.

Primești un produs de-al nostru (ex. Tămâie Forte+) și livrezi în chat, în română:

1. **Produsul nostru:** top 3 winnere all time + top 3 winnere recente (încă active).
2. **Concurența pe același tip de produs:** top 3 winnere all time + top 3 winnere active, din TOATE produsele concurente (alte magazine, nu ale noastre).
3. **La fiecare reclamă:** unghiul + hook-ul folosit.

Nu faci fișier și nu urci nimic pe Trello, doar dacă cere userul.

## Ce înseamnă „winner”

Nu avem acces la Ads Manager (spend, ROAS, vânzări). Lucrăm doar cu date publice:

- **Metrica principală: reach UE** = „Impact” din Meta Ad Library (Transparență în funcție de locație → Livrarea reclamei în UE). Pe România se vede la toate reclamele.
- **Winner all time** = cel mai mare reach UE, reclame active + inactive, de la lansarea produsului.
- **Winner recent / activ** = reclamă încă activă, lansată în ultimele ~30 de zile, cu cel mai mare reach. Dacă o reclamă nouă are reach mai mare decât cele vechi, apare în ambele liste: spui asta.
- La egalitate sau date lipsă, folosește și zilele de rulare și numărul de versiuni („X reclame folosesc această componentă creativă”) ca semnal de scalare.
- Spune mereu, într-un rând, că e reach public, nu ROAS.

## Pasul 1: identifică produsul și magazinul

- Afli magazinul după produs (vezi skill-urile de produs: produse-bioterapia, produse-izvorul-sanatatii-repo, produse-avenora-sanatateforte-repo, produse-agrotop; Discreto, Fugo).
- Pagina de Facebook a magazinului: `mcp__Trendtrack__lookup` cu domeniul (ex. `bioterapia.ro`) → `facebook_page_id`. Cunoscute: BioTerapia = `132310946621970`, Avenora = `109205091488105`.
- Notezi categoria produsului pentru concurență (ex. Tămâie Forte+ = cremă/gel de masaj cu efect de căldură pentru genunchi, spate, articulații) și 3-6 cuvinte-cheie RO pe care le folosesc concurenții (ex. „genunchi”, „articulații”, „gel cu căldură”, „cremă masaj”, „tămâie”, „boswellia”).

## Pasul 2: datele pe produsul nostru

**Întâi TrendTrack** (`mcp__Trendtrack__search_ads`): `query` = `<domeniu>/products/<handle>` (ex. `avenora.ro/products/colagenforte`) cu `search_in=url_contains`, `status=all`, `sort_by=reach`, `reach_period=total`. Pentru recente: `status=active`, `created_after` = azi minus 30 de zile, `sort_by=reach`. Același produs poate avea mai multe landing-uri (ex. ColagenForte are unul pe articulații și unul pe piele), de aceea cauți pe începutul handle-ului.

**Dacă TrendTrack dă eroare de cotă („API member quota is exhausted”) sau nu are pagina → Meta Ad Library în Chrome** (skill chrome-browser):

1. URL, sortat după afișări:
   `https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=RO&is_targeted_country=false&media_type=all&search_type=page&view_all_page_id=<PAGE_ID>&sort_data[direction]=desc&sort_data[mode]=total_impressions`
2. Derulezi de 3-4 ori până la fund și extragi cu JS din `document.body.innerText` cardurile (split pe `\n(Activă|Inactivă)\n`): ID bibliotecă, status, date, nr. versiuni și produsul (regex pe numele produsului în text). Păstrezi doar reclamele produsului cerut; ignori reclamele de pagină (ex. „A venit toamna!” cu link fb.com).
3. **Sortarea după afișări NU e sigură** (o reclamă nouă cu reach mare poate apărea pe locul 11). Iei reach-ul „Impact” pentru toate reclamele produsului din primele ~30-40 de carduri și reordonezi tu după reach.
4. Reach-ul unei reclame: în cardul ei apeși „Vezi detaliile reclamei” (sau „Vezi detaliile rezumatului” → în dialog cardul cu același ID → „Vezi detaliile reclamei”), apoi „Transparenţă în funcţie de locaţie”, apoi citești `Impact | N`. Tot din dialog: durata video (`0:00 / M:SS`) și titlul de sub BIOTERAPIA.RO. Închizi dialogurile cu „Închide”.
5. JS-ul are timeout de 45 s: definești funcția pe `window`, o pornești pe o listă de ID-uri fără `await` (rezultatele în `window.__res`), aștepți cu `wait` și citești rezultatele. Unde iese `undefined` sau eroare, reîncerci doar acele ID-uri.
6. Nu deschide `?id=<ID>` direct: redirecționează pe pagină și citește altă reclamă.
7. Închide tab-ul la final.

## Pasul 3: concurența pe tipul de produs

- Concurent = orice alt advertiser care vinde același tip de produs în România. Excluzi toate magazinele noastre (BioTerapia, Izvorul Sănătății, Sanatate Forte, Avenora, Discreto, Fugo, AgroTop, Femio, Ham și Miau) și paginile care trimit pe site-urile noastre chiar dacă au alt nume (ex. „Doctor Victor Damian”, „Secretele Pasiunii” → avenora.ro; „Rasfatul Blanosilor” → hamsimiau.ro). Te uiți mereu la landing, nu doar la numele paginii.
- **TrendTrack:** `search_ads` cu `ad_languages=["ro"]`, `keywords` = cuvintele-cheie din pasul 1, `keyword_mode=any`, `status=all` + `sort_by=reach` pentru all time; `status=active` + `created_after` = azi minus 30 de zile + `sort_by=reach` pentru active. `max_ads_per_brand=1` (alte valori dau eroare). Verifici în copy/landing că e chiar același tip de produs.
- **Fallback Ad Library:** căutare pe cuvânt-cheie în RO, toate paginile: `https://www.facebook.com/ads/library/?active_status=all&ad_type=all&country=RO&media_type=all&q=<cuvânt>&search_type=keyword_unordered&sort_data[direction]=desc&sort_data[mode]=total_impressions`. Faci 2-4 căutări cu cuvinte diferite, strângi candidații, iei reach-ul la fiecare (ca la pasul 2) și reordonezi.
- Pentru „active”: `active_status=active`.
- Din topul concurenței păstrezi max 1-2 reclame pe același advertiser, ca să vezi unghiuri diferite.

## Pasul 4: unghiul și hook-ul fiecărei reclame

- **Hook** = ce se spune și ce scrie pe ecran în primele ~3 secunde. Îl scrii exact, în română, între ghilimele. Surse, în ordinea asta:
  1. transcrierea primelor secunde (TrendTrack `scan_ad` dacă are transcript, altfel videoul descărcat + faster-whisper, ca la referințele de card);
  2. textul de pe ecran din primul cadru (screenshot / zoom în dialogul reclamei, cu videoul pornit la 0-3 s);
  3. prima frază din copy, dacă e imagine statică (și textul de pe imagine).
  Menționezi de unde e hook-ul: voce / text pe ecran / imagine. Dacă transcrierea iese fără sens sau e o melodie, spui asta și iei hook-ul din copy.
- **Unghiul** = argumentul principal care vinde, într-o propoziție (ex. „tămâia de la biserică devenită ritual de masaj”, „sertarul cu tuburi care n-au mers”, „autoritate: om în halat recomandă borcanul”, „demonstrație de căldură în un minut”). Pe produsele noastre folosești unghiurile din skill-ul de produs când se potrivesc.
- Adaugi formatul: talking head / UGC / halat / b-roll cu VO / static / whiteboard etc. și durata.

## Livrarea (în chat)

Patru tabele scurte, în ordinea asta:

1. **[Produs] – top 3 winnere all time**
2. **[Produs] – ultimele 3 winnere (active)**
3. **Concurență [tip produs] – top 3 all time**
4. **Concurență [tip produs] – top 3 active**

Coloane: Reclamă (link `https://www.facebook.com/ads/library/?id=<ID>`) · Advertiser (doar la concurență) · A rulat / A pornit · Reach UE · Format · Hook · Unghi.

După tabele, max 3-4 bullet-uri cu ce se repetă la winnere (unghiul dominant, tipul de hook, formatul, lungimea) și ce fac concurenții și noi nu facem. Un rând cu sursa datelor (TrendTrack / Ad Library) și că e reach public, nu ROAS.

## Reguli

- Nu inventa cifre: fiecare reach vine din TrendTrack sau din „Impact” în Ad Library. Unde n-ai putut citi reach-ul, scrii „–” și spui de ce.
- Același creativ cu mai multe versiuni: spui că reach-ul e pe reclamă, nu pe tot creativul. Dacă două reclame din listă sunt același creativ (același hook, aceeași miniatură), păstrezi una și o iei pe următoarea diferită.
- Nu reproduce scripturile întregi ale concurenților, doar hook-ul (scurt) și unghiul pe scurt.
- Dacă produsul nu are încă reclame sau are sub 3, spui câte sunt și dai ce există.

## Reguli adăugate de Razvan

(Razvan adaugă aici reguli noi pe măsură ce lucrează. Regulile de aici au prioritate față de restul skill-ului.)

- 09.12.2026: la copiere s-au corectat din prima rulare pe ColagenForte: numele tool-ului TrendTrack (`mcp__Trendtrack__`), căutarea pe produsul nostru pe `url_contains` (filtrul `tracked_pages` dă eroare), `max_ads_per_brand=1`, paginile noastre cu alt nume la excluderi și reclamele duplicate.