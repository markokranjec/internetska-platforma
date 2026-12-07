# Internetske platforme

Otvori `index.html` za pregled svih vježbi. Svaki zadatak ima svoju mapu i datoteku `index.html`.

| Predavanje | Mapa | Zahtjev | Slajd |
| --- | --- | --- | --- |
| 1 | `predavanje1/vjezba1_1` | HTML5 predložak, meta oznake, naslov, podnaslov i dva odlomka s portala | 25-26 |
| 1 | `predavanje1/vjezba1_2` | Prethodni sadržaj i dvije slike: relativna i apsolutna putanja | 32 |
| 2 | `predavanje2/vjezba2_1` | Obje slike u figure, opisi figcaption, klik na veću sliku u novoj kartici | 16 |
| 2 | `predavanje2/vjezba2_2` | Tablica četiri proizvođača s pet modela po stupcu | 22 |
| 2 | `predavanje2/vjezba2_3` | Tablica Samsung/Apple, colspan i fotografija svakog modela | 23 |
| 2 | `predavanje2/vjezba2_4` | Uređena, neuređena, definicijska i ugniježđena lista | 31 |
| 3 | `predavanje3/vjezba7` | Prethodni zadatak proširen podnožjem s imenom, GitHubom i entitetima | 6 |
| 3 | `predavanje3/vjezba8` | Dva odlomka u div-u, dva nakon njega; svaki ima crvenu podebljanu riječ | 9 |
| 3 | `predavanje3/vjezba9` | Lokalni MP4 u video elementu i YouTube iframe | 13 |
| 3 | `predavanje3/vjezba10` | Lokalna Flaticon ikona povezana kao favicon | 16 |
| HTML5 4 | `predavanje3/vjezba11` | Ime, prezime, e-mail, radio odabir, slanje i reset | 7–9 |
| HTML5 4 | `predavanje3/vjezba12` | Kontaktna forma s državom, porukom i obaveznim poljima | 25–26 |
| CSS 1 | `predavanje1/css/vjezba1_1` | Zaglavlje, LEGO banner i navigacija | 31 |
| CSS 1 | `predavanje1/css/vjezba1_2` | LEGO klub Zagreb i oblikovanje glavnog sadržaja | 36 |
| CSS 1 | `predavanje1/css/vjezba1_3` | Tablica rasporeda radionica | 37 |
| CSS 2 | `predavanje2/css/vjezba2_1` | Kontaktna forma i pseudo klase | 16 |
| CSS 2 | `predavanje2/css/vjezba2_2` | Navigacija, selektori atributa i galerija | 25 |
| CSS 3 | `predavanje3/css/vjezba3_1` | Box model, paleta boja i Google Fonts | 18 |
| CSS 3 | `predavanje3/css/vjezba3_2` | Galerija u CSS Gridu s opisima slika | 27 |
| CSS 3 | `predavanje3/css/vjezba3_3` | Mobilni izbornik, galerija i kontakt u jednom stupcu | 45 |
| CSS 3 | `predavanje3/css/vjezba3_4` | Font naslova i boja gumba na Garminu | 48 |
| CSS 4 AI | `predavanje3/css/vjezba4_1` | LEGO Harry Potter, galerija, obrazac i usporedba promptova | 5–13 |

Pet kratkih HTML pokusa s prvog predavanja nalazi se odvojeno u `predavanje1/pokusi` (stranice 11, 15, 16, 20 i 24). Kvizovi Kahoot rješavaju se na nastavi.

## Pokretanje

Za slike s interneta i YouTube treba internetska veza. YouTube otvori preko lokalnog HTTP poslužitelja, npr. VS Code Live Server, jer otvaranje preko `file://` može onemogućiti playeru podatak o izvoru stranice.

Ako imaš Python, iz mape projekta možeš pokrenuti `python -m http.server 8000 --bind 127.0.0.1` i otvoriti `http://127.0.0.1:8000`.

Korišten je jednostavan HTML iz predavanja. Atributi `border` i `cellpadding` na tablicama prate nastavne primjere. Na iframeu je zadržan `referrerpolicy` radi YouTube playera.

## Napomene i izvori sadržaja

- Tekst u vježbama 1_1 i 1_2 kratko je prepričan prema [W3Schools HTML Introduction](https://www.w3schools.com/html/html_intro.asp).
- U primjeru tablice na slajdu 23 piše iPhone 9. U vježbi 2_3 korišten je iPhone 8 uz njegovu stvarnu fotografiju; raspored tablice ostaje isti.
- Fotografije u vježbi 2_3: [Galaxy S8 - Digit](https://www.digit.in/news/mobile-phones/twrp-recovery-now-supports-samsung-galaxy-s8-and-galaxy-s8-exynos-variants-34785.html), [Galaxy S9 - India Today](https://www.indiatoday.in/amp/technology/news/story/samsung-galaxy-s9-s9-start-receiving-android-10-update-1642730-2020-02-03), [iPhone 8 - Mac2Sell](https://www.mac2sell.net/fr/c/fr/iphone), [iPhone X - Gadgets 360](https://www.gadgets360.com/apple-iphone-x-4258).
- Izvori videa i favicona navedeni su uz same zadatke.
- Primjeri i slike za LEGO klub dolaze iz nastavnih repozitorija [CSS 1](https://github.com/asimec1/CSS_1), [CSS 2](https://github.com/asimec1/CSS_2) i [CSS 3](https://github.com/asimec1/CSS_3), povezanih u prezentacijama.

## Kratki podsjetnik

- HTML određuje strukturu: `head` sadrži metapodatke, a `body` vidljivi sadržaj. `title` je naslov kartice, `h1` naslov stranice.
- Poveznice koriste `href`, slike `src` i `alt`. Relativna putanja kreće od trenutne datoteke, apsolutna ima cijeli URL.
- Tablice: `table`, `tr`, `th`, `td`. Liste: `ul`, `ol`, `li` te `dl`, `dt`, `dd`.
- `div` grupira blok, `span` dio retka. Entiteti prikazuju posebne znakove, npr. `&lt;`, `&amp;`, `&copy;`.
- `video` i `audio` koriste `source` i `controls`; YouTube se ugrađuje kroz `iframe`. Favicon se povezuje elementom `link` u zaglavlju.

## CSS 4 AI – usporedba pokušaja

| Pokušaj | Stranica | Snimke početne stranice |
| --- | --- | --- |
| Vlastiti promptovi | [Prvi pokušaj](predavanje3/css/vjezba4_1/vlastiti-pokusaj/index.html) | [390 px](predavanje3/css/vjezba4_1/prikazi/vlastiti-390.jpg), [1440 px](predavanje3/css/vjezba4_1/prikazi/vlastiti-1440.jpg) |
| Pripremljeni promptovi | [Završna verzija](predavanje3/css/vjezba4_1/index.html) | [390 px](predavanje3/css/vjezba4_1/prikazi/pripremljeni-390.jpg), [1440 px](predavanje3/css/vjezba4_1/prikazi/pripremljeni-1440.jpg) |

### Vlastiti promptovi

1. Složi početnu stranicu za LEGO Harry Potter Collection od priloženog bannera, favicona i teksta. Stavi Početna, O igri, Galerija i Kontakt u navigaciju. Ispod bannera prikaži dva dijela kolekcije, a na dnu dodaj autora. Koristi HTML5.
2. Na jednoj vanjskoj CSS datoteci dodaj tamnu podlogu i zlatne naglaske. Rasporedi dvije igre jednu do druge na računalu i jednu ispod druge na mobitelu.
3. Dodaj galeriju s četiri priložene slike i kratkom tablicom, zatim kontakt s imenom, e-mailom i porukom. Označi obavezna polja i nakon valjanog unosa otvori demonstracijsku potvrdu. Koristi poveznice i HTML obrazac, bez JavaScripta.

Završna verzija slijedi tri [pripremljena prompta iz nastavnih uputa](https://github.com/asimec1/web/blob/main/UPUTE_AI.md). Oba pokušaja izrađena su redom u istom razgovoru.

### Tri razlike

1. U prvom pokušaju banner je ograničen na 1000 px. U završnoj verziji prikazuje se u cijelosti do 1440 px, a zaglavlje ostaje na vrhu pri pomicanju stranice.
2. U prvom pokušaju galerija prikazuje četiri slike i jednostavnu tablicu. U završnoj verziji slike imaju opise i otvaraju se u novoj kartici, a tablica ima naslov i zaglavlja.
3. Prvi obrazac provjerava ime, e-mail i poruku. Završni obrazac dodaje temu, odabir igre, kućicu za demo novosti i provjeru duljine poruke.

Nakon provjere dodan je `tabindex="-1"` na `main` kako bi poveznica „Preskoči na sadržaj” prenijela fokus na glavni sadržaj. Završna verzija provjerena je na 390, 768 i 1440 px te s praznim, neispravnim i valjanim unosom.
