# Internetske platforme

Otvori `index.html` za pregled svih vježbi. Svaki zadatak ima svoju mapu i datoteku `index.html`.

| Predavanje | Mapa | Zahtjev | Stranica PDF-a |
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

## Kratki podsjetnik

- HTML određuje strukturu: `head` sadrži metapodatke, a `body` vidljivi sadržaj. `title` je naslov kartice, `h1` naslov stranice.
- Poveznice koriste `href`, slike `src` i `alt`. Relativna putanja kreće od trenutne datoteke, apsolutna ima cijeli URL.
- Tablice: `table`, `tr`, `th`, `td`. Liste: `ul`, `ol`, `li` te `dl`, `dt`, `dd`.
- `div` grupira blok, `span` dio retka. Entiteti prikazuju posebne znakove, npr. `&lt;`, `&amp;`, `&copy;`.
- `video` i `audio` koriste `source` i `controls`; YouTube se ugrađuje kroz `iframe`. Favicon se povezuje elementom `link` u zaglavlju.
