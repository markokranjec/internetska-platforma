# Vježba 4_1

| Pokušaj | Početna | Snimke |
| --- | --- | --- |
| Vlastiti promptovi | [Prva verzija](vlastiti-pokusaj/index.html) | [390 px](prikazi/vlastiti-390.jpg), [1440 px](prikazi/vlastiti-1440.jpg) |
| Pripremljeni promptovi | [Završna verzija](index.html) | [390 px](prikazi/pripremljeni-390.jpg), [1440 px](prikazi/pripremljeni-1440.jpg) |

## Vlastiti promptovi

1. Složi početnu stranicu za LEGO Harry Potter Collection od priloženog bannera, favicona i teksta. Stavi Početna, O igri, Galerija i Kontakt u navigaciju. Ispod bannera prikaži dva dijela kolekcije, a na dnu dodaj autora. Koristi HTML5.
2. Na jednoj vanjskoj CSS datoteci dodaj tamnu podlogu i zlatne naglaske. Rasporedi dvije igre jednu do druge na računalu i jednu ispod druge na mobitelu.
3. Dodaj galeriju s četiri priložene slike i kratkom tablicom, zatim kontakt s imenom, e-mailom i porukom. Označi obavezna polja i nakon valjanog unosa otvori demonstracijsku potvrdu. Koristi poveznice i HTML obrazac, bez JavaScripta.

Za drugu verziju koristio sam [promptove iz nastavnih uputa](https://github.com/asimec1/web/blob/main/UPUTE_AI.md). Oba sam pokušaja radio u istom razgovoru.

## Razlike

1. U prvoj verziji širinu bannera određuje `body` (do 1000 px). U drugoj banner ide do 1440 px, a zaglavlje ostaje na vrhu dok se stranica pomiče.
2. Obje galerije imaju četiri slike. U drugoj svaka ima opis i otvara se u novoj kartici. Tablica ima naslov i zaglavlja stupaca.
3. Prvi obrazac traži ime, e-mail i poruku. Drugi dodaje temu, odabir igre i kućicu za novosti, a u poruci traži barem 10 znakova.

Za poveznicu „Preskoči na sadržaj” dodao sam `tabindex="-1"` na `main`. Fokus se tako prebaci na glavni sadržaj. Provjerio sam prikaz na 390, 768 i 1440 px te obrazac s praznim, neispravnim i valjanim unosom.
