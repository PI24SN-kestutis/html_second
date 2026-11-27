# „Aukso Barzda“ – prisitaikantis svetainės dizainas

Antro praktinio darbo tikslas – patobulinti pirmame darbe ([html_first](https://github.com/PI24SN-kestutis/html_first)) sukurtą svetainę, kad ją būtų patogu naudoti kompiuteryje, planšetėje ir telefone. Naudojami tik HTML ir CSS, be bibliotekų ar karkasų.

## Projekto failai ir paleidimas

| Failas | Paskirtis |
| --- | --- |
| `index.html` | Pagrindinis puslapis ir paslaugų kainoraštis |
| `apie.html` | Informacija apie kirpyklą |
| `galerija.html` | Šešių nuotraukų galerija |
| `anketa.html` | Registracijos forma |
| `css/style.css` | Bendri stiliai ir prisitaikančio dizaino taisyklės |
| `images/` | Vietiniai paveikslėliai ir svetainės piktogramos |

Svetainę galima paleisti naršyklėje atidarius `index.html`. Diegti papildomų paketų nereikia. Trims galerijos nuotraukoms, įkeliamoms iš „Unsplash“, reikalingas internetas.

## Kas jau buvo ir kas pakeista

Prieš patobulinimą CSS faile jau buvo `@media` taisyklės ties 1400, 1024, 768 ir 480 px ribomis. Taip pat jau buvo numatytas dviejų turinio stulpelių sujungimas į vieną, vertikalus meniu telefone, platesni formos mygtukai ir mažesnis logotipas. Šie sprendimai palikti.

Šiame patobulinime patikrinta, kad visi puslapiai turi `viewport`, sustiprinta apsauga nuo turinio išsiplėtimo, galerijos išdėstymas pakeistas iš „Flexbox“ į „Grid“, lentelei sukurtas atskiras slinkimo blokas, padidinti valdikliai ir pridėtas matomas klaviatūros fokusas.

Toliau pateikiamos svarbiausios pakeistų taisyklių ištraukos. Neparodytos deklaracijos liko faile.

## 1. Mobiliojo ekrano nustatymas

Visų keturių puslapių `<head>` dalyje yra:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

`width=device-width` nurodo naudoti įrenginio ekrano plotį CSS pikseliais, o `initial-scale=1.0` nustato pradinį mastelį. Be šios žymos mobilioji naršyklė gali atvaizduoti puslapį tarsi platesniame ekrane ir sumažinti visą vaizdą. Dabar visuose keturiuose puslapiuose pločio sąlygos taikomos nuosekliai.

## 2. Turinio stulpelių susitraukimas

**Prieš:** `.sidebar` ir `.content-area` turėjo `flex: 1` bei `flex: 3`, tačiau neturėjo šių deklaracijų.

**Po:** abiem klasėms pridėta:

```css
min-width: 0;
overflow-wrap: anywhere;
```

„Flexbox“ elementų numatytasis minimalus plotis gali neleisti jiems susitraukti iki reikiamo dydžio. `min-width: 0` leidžia stulpeliams siaurėti, o `overflow-wrap: anywhere` prireikus perkelia ilgą vientisą tekstą, pavyzdžiui, adresą, į kitą eilutę.

Papildomai antraštėje pakeista:

```css
.header-text {
    min-width: 0;
    text-align: left;
}

.header-logo {
    flex-shrink: 0;
    /* Kitos logotipo savybės išliko. */
}
```

Teksto blokas gali susitraukti, o logotipas nesusispaudžia dėl vietos trūkumo.

## 3. Meniu prisitaikymas

**Prieš:** `flex-wrap: wrap` meniu buvo nustatytas tik `@media (max-width: 768px)` viduje. Nuorodos pagal nutylėjimą buvo eilutiniai elementai.

**Po:** persikėlimas į kitą eilutę leidžiamas ir bendroje taisyklėje, o nuorodos tampa blokiniais elementais:

```css
.nav-menu {
    /* Kitos meniu savybės išliko. */
    display: flex;
    flex-wrap: wrap;
}

.nav-menu li a {
    display: block;
    min-height: 44px;
    /* Kitos nuorodų savybės išliko. */
}
```

Jei nuorodos netelpa vienoje eilutėje, jos gali persikelti ir platesniame ekrane. `display: block` leidžia nuorodai užimti aiškų stačiakampį plotą, o bent 44 px aukštis palengvina paspaudimą pirštu.

## 4. Galerija: „Flexbox“ pakeistas į „Grid“

**Prieš:**

```css
.gallery-grid {
    display: flex;
    flex-wrap: wrap;
    gap: 15px;
    margin-top: 20px;
}

.gallery-item {
    flex: 1 1 calc(33.333% - 15px);
    /* Kitos kortelių savybės. */
}
```

Kortelių plotis buvo apskaičiuojamas naudojant procentus ir `calc()`. Mažesniuose ekranuose keitėsi `.gallery-item` savybė `flex`.

**Po:**

```css
.gallery-grid {
    display: grid;
    grid-template-columns: repeat(3, minmax(0, 1fr));
    gap: 15px;
    margin-top: 20px;
}

.gallery-item {
    min-width: 0;
    /* Kitos kortelių savybės išliko. */
}

@media screen and (max-width: 1024px) {
    .gallery-grid {
        grid-template-columns: repeat(2, minmax(0, 1fr));
    }
}

@media screen and (max-width: 480px) {
    .gallery-grid {
        grid-template-columns: minmax(0, 1fr);
    }
}
```

`repeat(3, ...)` sukuria tris vienodo pločio stulpelius. `1fr` reiškia vieną likusios vietos dalį, o `minmax(0, 1fr)` leidžia stulpeliui susitraukti neleidžiant jo turiniui nustatyti per didelio minimalaus pločio. Tarpus atskirai apskaičiuoja `gap`.

Galerijos stulpelių skaičių dabar tiesiogiai nustato jos konteineris: plačiame ekrane yra 3, iki 1024 px – 2, iki 480 px – 1 stulpelis. „Grid“ yra standartinė CSS galimybė, todėl bibliotekos nereikia.

## 5. Atskiras kainoraščio slinkimo blokas

**Prieš:** lentelė buvo tiesiogiai `<main>` viduje:

```html
<table class="data-table">
    <!-- Kainoraščio turinys -->
</table>
```

Iki 480 px horizontalaus slinkimo taisyklė buvo taikoma visam pagrindiniam turiniui:

```css
@media screen and (max-width: 480px) {
    .content-area {
        overflow-x: auto;
    }
}
```

**Po:** `index.html` lentelė apgaubta atskiru elementu:

```html
<div class="table-scroll" role="region"
     aria-label="Paslaugų kainoraštis, slinkite horizontaliai"
     tabindex="0">
    <table class="data-table">
        <!-- Kainoraščio turinys -->
    </table>
</div>
```

```css
.table-scroll {
    max-width: 100%;
    overflow-x: auto;
    margin-top: 20px;
}

.data-table {
    width: 100%;
    min-width: 560px;
    border-collapse: collapse;
    background-color: #242424;
}
```

Ankstesnė `.content-area` slinkimo taisyklė pašalinta. `overflow-x: auto` prireikus leidžia slinkti tik lentelės blokui, o `min-width: 560px` saugo keturių stulpelių lentelę nuo pernelyg didelio suspaudimo. `margin-top` perkeltas nuo lentelės į jos konteinerį.

`tabindex="0"` leidžia bloką pasiekti klavišu `Tab`, o `role="region"` ir `aria-label` suteikia jam pavadinimą pagalbinėms technologijoms.

## 6. Formos laukai ir mygtukai

**Prieš:** tekstiniai, el. pašto, telefono, datos, skaičiaus laukai ir `select` turėjo `width: 100%`, bet neturėjo aiškaus minimalaus aukščio ir šrifto dydžio.

**Po:** jų bendrai taisyklei pridėta:

```css
min-width: 0;
min-height: 44px;
font-size: 1rem;
```

`min-width: 0` leidžia laukams prisitaikyti prie siauro konteinerio. `min-height: 44px` padidina paspaudimo plotą, o `font-size: 1rem` nustato šrifto dydį pagal šakninio elemento šriftą; įprastai tai yra 16 px.

Abiem mygtukams (`.btn-submit` ir `.btn-reset`) taip pat pridėtas `min-height: 44px`. Anksčiau buvusi taisyklė, pagal kurią iki 480 px mygtukai užima visą plotį, išliko. Šie pakeitimai nekeičia formos siuntimo būdo: ji ir toliau naudoja `mailto:`.

## 7. Mažesni tarpai telefone ir matomas fokusas

Iki 480 px abiejų turinio blokų vidinės paraštės sumažintos iki 16 px:

```css
@media screen and (max-width: 480px) {
    .sidebar, .content-area {
        padding: 16px;
    }
}
```

Anksčiau šoniniame bloke buvo 20 px, o pagrindiniame – 25 px. Mažesnės paraštės palieka daugiau vietos turiniui siaurame ekrane.

Taip pat pridėta nauja fokuso taisyklė:

```css
.table-scroll:focus-visible,
a:focus-visible,
button:focus-visible,
input:focus-visible,
select:focus-visible {
    outline: 2px solid #c5a059;
    outline-offset: 3px;
}
```

Ji padeda matyti, kuris elementas pasirinktas naršant klaviatūra. `outline` nupiešia kontūrą nekeisdamas elementų išdėstymo, o `outline-offset` atitraukia jį nuo elemento krašto.

## Galutinis išdėstymas pagal plotį

| Ekrano plotis CSS pikseliais | Pagrindinis turinys | Galerija | Kiti pokyčiai |
| --- | --- | --- | --- |
| Iki 480 px imtinai | 1 stulpelis | 1 stulpelis | Vertikalus meniu, logotipas virš teksto, viso pločio formos mygtukai, 16 px vidinės paraštės |
| Daugiau nei 480 iki 768 px imtinai | 1 stulpelis | 2 stulpeliai | Meniu prireikus persikelia į kelias eilutes |
| Daugiau nei 768 iki 1024 px imtinai | 2 stulpeliai | 2 stulpeliai | Mažesni tarpai tarp turinio blokų |
| Daugiau nei 1024, mažiau nei 1400 px | 2 stulpeliai | 3 stulpeliai | Turinio konteinerio maksimalus plotis – 1100 px |
| Nuo 1400 px | 2 stulpeliai | 3 stulpeliai | Turinio konteinerio maksimalus plotis – 1350 px, didesnis bendras šriftas ir nuotraukų aukštis |

`@media` sąlygos tikrina naršyklės peržiūros srities plotį. Vienu metu gali galioti kelios sąlygos: pavyzdžiui, ties 375 px galioja taisyklės iki 1024, 768 ir 480 px. Kai sutampa selektorių specifiškumas ir deklaracijų svarba, vėliau faile parašyta deklaracija nugali ankstesnę.

## Patikrinimas

Po pakeitimų visi keturi puslapiai automatiškai patikrinti „Microsoft Edge“ naršyklėje šiais pločiais: **320, 375, 480, 768, 769, 1024, 1440 ir 1920 px**, naudojant 900 px aukščio langą.

Atliktos 32 puslapių ir pločių kombinacijų patikros. Tikrinta, ar:

- visas puslapis neturi horizontalaus perpildymo;
- pagrindinio turinio kryptis atitinka vieno arba dviejų stulpelių išdėstymą;
- galerijoje yra numatytas stulpelių skaičius;
- meniu nuorodos, mygtukai, tekstiniai laukai ir `select` yra bent 44 px aukščio.

Šios patikros praėjo. Ties 375 px atskirai patikrinta lentelė: jos matomas blokas buvo 321 px pločio, o slenkamas turinys – 560 px pločio. Tai patvirtina, kad slinkimas vyksta lentelės bloke.

Patikros metu išorinės „Unsplash“ nuotraukos buvo blokuojamos, todėl jų įkėlimas nevertintas. Tikrinimas atliktas kompiuterio naršyklėje keičiant lango plotį; fiziniuose telefonuose ir kitose naršyklėse atskirai netikrinta. Tikrinimo priemonė į svetainės failus neįtraukta ir jos veikimui nereikalinga.

Norint pakartoti patikrą rankiniu būdu, reikia atidaryti naršyklės kūrėjo įrankius (`F12`), įjungti įrenginių vaizdavimo režimą ir visuose keturiuose puslapiuose keisti plotį. Papildomai verta išbandyti meniu, lentelės slinkimą ir judėjimą klavišu `Tab`.
