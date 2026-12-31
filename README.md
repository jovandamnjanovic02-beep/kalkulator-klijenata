# Kalkulator: koliko klijenata ti treba

Besplatan kalkulator na srpskom za frilensere i male agencije. Uporedi dve cene i vidi koliko klijenata, razgovora, poruka i sati rada traži isti mesečni cilj.

*A free, single-file calculator in Serbian that helps freelancers and small agencies compare two prices and see how many clients, calls, messages and hours a monthly income goal requires.*

**[Otvori kalkulator](https://jovandamnjanovic02-beep.github.io/kalkulator-klijenata/)**

## Kako se koristi

Otvori link iznad, ili preuzmi `index.html` i otvori ga u pregledaču. Nema instalacije ni spoljnih biblioteka, a kalkulator ne čuva i ne šalje podatke.

## Kako se računa

| Rezultat | Formula |
|---|---|
| Klijenti | mesečni cilj ÷ cena, zaokruženo naviše |
| Razgovori | klijenti × razgovora za jednog klijenta |
| Poruke | razgovori × poruka za jedan razgovor |
| Sati rada | klijenti × sati po klijentu |
| Satnica | cena ÷ sati po klijentu |

Rezultat je procena. Računa se da je odnos poruka, razgovora i klijenata isti za obe cene, što u praksi ne mora da važi. Troškovi i porez nisu uračunati.

## Prilagođavanje

- **Boje:** promeni vrednosti u `:root` na početku `index.html`.
- **Početne brojke:** promeni `value` u poljima za unos.
- **Valuta:** zameni znak `€` u `index.html`.

## Doprinosi

Prijavi grešku ili predlog kroz Issues, ili pošalji pull request. Za izmenu računice navedi primer sa ulaznim brojkama i očekivanim rezultatom.

## Licenca

[MIT](LICENSE)
