# Web-perusteet

## Julkaistu verkkosivu

https://ai8817.github.io/webperusteet/

## Tehtävä: HTML-elementin osien kuvaus

### Esimerkkikoodi

```html
<h1 id="heading1">This <strong>is</strong> header 1</h1>
```

### Koodin rakenne

1. `<h1>` aloittaa otsikkoelementin.
2. `id="heading1"` määrittää otsikon yksilöllisen tunnisteen.
3. `This` on tavallista tekstisisältöä.
4. `<strong>` aloittaa tekstin korostamisen.
5. `is` on korostettava sana.
6. `</strong>` päättää korostuksen.
7. `header 1` on otsikon loppuosa.
8. `</h1>` sulkee otsikkoelementin.

HTML-koodi luo ensimmäisen tason otsikon. Otsikolla on yksilöllinen `heading1`-tunniste, ja sana `is` on korostettu `<strong>`-elementillä.

## HTML – Muistiinpanot

### 1. Mikä on HTML?

HTML (HyperText Markup Language) on merkintäkieli, jolla määritellään verkkosivujen rakenne ja sisältö.

HTML:llä voidaan luoda esimerkiksi:

- Otsikoita
- Kappaleita
- Linkkejä
- Kuvia
- Listoja

### 2. HTML-elementit

HTML koostuu elementeistä, jotka määrittelevät sivun sisältöä.

Elementti sisältää yleensä kolme osaa:

- **Aloitustagi:** `<p>`
- **Sisältö:** `Hello world!`
- **Lopetustagi:** `</p>`

Esimerkki:

```html
<p>Hello world!</p>
```

### 3. Sisäkkäiset elementit

HTML-elementtejä voidaan sijoittaa toisten elementtien sisälle. Tätä kutsutaan sisäkkäisyydeksi (Nesting).

Esimerkki:

```html
<p>This is <strong>important</strong> text.</p>
```

Elementit täytyy sulkea oikeassa järjestyksessä. Viimeisenä avattu elementti suljetaan ensimmäisenä.

### 4. Attribuutit

Attribuutit antavat HTML-elementeille lisätietoja. Ne kirjoitetaan aloitustagin sisälle.

Esimerkki:

```html
<p id="example" class="text">Hello world!</p>
```

- `id` antaa elementille yksilöllisen tunnisteen.
- `class` määrittää elementin luokan.
- Attribuutin arvo kirjoitetaan yleensä lainausmerkkien sisään.

### 5. Tyhjät elementit

Kaikki HTML-elementit eivät tarvitse lopetustagia tai sisältöä. Näitä kutsutaan tyhjiksi elementeiksi (Void elements).

Esimerkkejä:

```html
<br />
<img src="image.jpg" alt="Example image" />
```

- `<br>` lisää rivinvaihdon.
- `<img>` lisää kuvan sivulle.

### 6. HTML-dokumentin rakenne

HTML-dokumentin perusrakenne näyttää tältä:

```html
<!DOCTYPE html>
<html lang="fi">
  <head>
    <meta charset="UTF-8" />
    <title>Oma verkkosivu</title>
  </head>
  <body>
    <h1>Hei maailma!</h1>
    <p>Tämä on verkkosivuni.</p>
  </body>
</html>
```

- `<!DOCTYPE html>` määrittää dokumentin HTML5-dokumentiksi.
- `<html>` on dokumentin juurielementti.
- `<head>` sisältää sivun metatiedot.
- `<title>` määrittää selaimen välilehden otsikon.
- `<body>` sisältää verkkosivulla näkyvän sisällön.

### 7. Muut tärkeät asiat

- **Sisennykset:** Helpottavat koodin lukemista ja rakennetta.
- **Erikoismerkit:** Esimerkiksi `<` kirjoitetaan `&lt;` ja `>` kirjoitetaan `&gt;`.
- **Kommentit:** Kirjoitetaan muodossa `<!-- kommentti -->`. Ne eivät näy verkkosivulla.
- **Kirjainkoko:** HTML-tagit eivät ole kirjainkoon suhteen merkitseviä. Pienet kirjaimet ovat suositeltu käytäntö.

### 8. Yhteenveto

HTML määrittelee verkkosivun rakenteen. Sen tärkeimmät perusasiat ovat elementit, tagit, attribuutit ja sisäkkäisyys.

HTML:n oikea rakenne ja elementtien sulkeminen ovat tärkeitä, jotta verkkosivu toimii oikein ja koodi pysyy helposti luettavana.

### Lähteet

- [MDN – HTML](https://developer.mozilla.org/en-US/docs/Glossary/HTML)
- [MDN – Basic HTML syntax](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Structuring_content/Basic_HTML_syntax)

## MHOO 1. Selaimet

Verkkoselaimia ovat esimerkiksi Google Chrome, Safari, Mozilla Firefox, Microsoft Edge ja Opera. Selainmoottori on selaimen osa, joka käsittelee HTML-, CSS- ja JavaScript-koodia ja muuttaa sen näkyväksi verkkosivuksi.

Yleisimpiä selainmoottoreita ovat Blink, WebKit ja Gecko. Chrome, Edge ja Opera käyttävät Blink-moottoria, Safari käyttää WebKit-moottoria ja Firefox käyttää Gecko-moottoria. Eri laitteilla ja käyttöjärjestelmillä moottorit voivat vaihdella. Esimerkiksi iPhonen selaimet käyttävät yleensä WebKit-moottoria, kun taas Androidilla käytetään useita eri moottoreita.

Selainmoottori voi vaikuttaa verkkosivun ulkoasuun ja toimintaan. Sama sivu voi näyttää hieman erilaiselta eri selaimissa, koska moottorit voivat käsitellä esimerkiksi fontteja, värejä, asetteluja ja animaatioita eri tavoin. Tämän vuoksi verkkosivut kannattaa testata useilla selaimilla ja eri laitteilla.

## CSS

### Mikä on CSS?

CSS (Cascading Style Sheets) on tyylikieli, jolla määritellään verkkosivujen ulkoasu.

- HTML määrittää verkkosivun rakenteen ja sisällön.
- CSS määrittää verkkosivun ulkoasun ja tyylit.
- CSS ei ole ohjelmointikieli, vaan tyylikieli.

Esimerkkejä CSS:n käyttötarkoituksista:

- Tekstin värit ja koot
- Taustavärit
- Fontit
- Kuvien koot ja sijoittelu
- Elementtien väliset etäisyydet
- Reunaviivat

### CSS:n lisääminen HTML-sivulle

CSS voidaan lisätä HTML-sivulle kolmella tavalla:

1. Ulkoinen CSS-tiedosto (suositeltavin).
2. HTML-tiedoston sisäinen `<style>`-elementti.
3. HTML-elementin sisäinen `style`-attribuutti (inline CSS).

#### Ulkoinen CSS-tiedosto

Luo projektiin esimerkiksi `styles`-kansio ja sen sisälle `style.css`-tiedosto.

Kansiorakenne:

```text
Basic Web Page/
├── index.html
├── styles/
│   └── style.css
└── img/
    └── banner.png
```

Yhdistä CSS-tiedosto HTML:n `<head>`-osiossa:

```html
<link href="styles/style.css" rel="stylesheet" />
```

Esimerkki CSS-tiedostosta:

```css
p {
  color: red;
}
```

Tämä muuttaa kaikkien kappaleiden tekstin punaiseksi.

### CSS:n perusrakenne ja syntaksi

CSS-sääntö koostuu valitsimesta ja määrittelyistä.

```css
p {
  color: red;
  font-size: 20px;
}
```

CSS:n tärkeimmät osat:

- **Selector (valitsin):** Määrittää, mitä HTML-elementtiä tyylitellään.
- **Property (ominaisuus):** Määrittää, mitä muutetaan.
- **Value (arvo):** Määrittää ominaisuuden arvon.
- **Declaration (määrittely):** Ominaisuuden ja arvon yhdistelmä.
- **Ruleset (sääntö):** Kokonainen CSS-sääntö.

Tärkeät merkit:

- `{ }` = CSS-säännön sisältö.
- `:` = erottaa ominaisuuden ja arvon.
- `;` = päättää määrittelyn.
- `,` = erottaa useita valitsimia.

Samaa sääntöä voidaan käyttää usealle elementille:

```css
h1,
h2,
p {
  color: blue;
}
```

### Tärkeimmät CSS-ominaisuudet

| CSS-ominaisuus     | Tarkoitus              |
| ------------------ | ---------------------- |
| `color`            | Tekstin väri           |
| `background-color` | Taustaväri             |
| `font-family`      | Fontin tyyppi          |
| `font-size`        | Fontin koko            |
| `font-weight`      | Tekstin paksuus        |
| `text-align`       | Tekstin tasaus         |
| `text-shadow`      | Tekstin varjo          |
| `line-height`      | Riviväli               |
| `letter-spacing`   | Kirjainten välistys    |
| `width`            | Leveys                 |
| `max-width`        | Suurin sallittu leveys |
| `height`           | Korkeus                |
| `margin`           | Ulkoinen tila          |
| `padding`          | Sisäinen tila          |
| `border`           | Reunaviiva             |
| `display`          | Elementin näyttötapa   |

#### Esimerkki tekstin tyylittelystä

```css
h1 {
  font-size: 40px;
  color: blue;
  text-align: center;
}

p {
  font-size: 16px;
  line-height: 1.6;
  letter-spacing: 1px;
}
```

### CSS Box Model eli laatikkomalli

CSS käsittelee HTML-elementtejä laatikoina.

Jokaisessa laatikossa on neljä keskeistä osaa:

1. **Content:** Varsinainen sisältö, esimerkiksi teksti tai kuva.
2. **Padding:** Sisäinen tila sisällön ja reunaviivan välissä.
3. **Border:** Reunaviiva elementin ympärillä.
4. **Margin:** Ulkoinen tila elementin ympärillä.

Esimerkki:

```css
p {
  padding: 20px;
  border: 2px solid black;
  margin: 15px;
}
```

Muistisääntö:

- Padding = sisäpuolen tyhjä tila.
- Border = reunaviiva.
- Margin = ulkopuolen tyhjä tila.

### Taustavärit ja väriarvot

Taustaväri asetetaan `background-color`-ominaisuudella.

```css
html {
  background-color: #00539f;
}
```

Värit voidaan määritellä esimerkiksi kolmella tavalla:

```css
color: red;
color: #ff0000;
color: rgb(255, 0, 0);
```

Kaikki kolme tarkoittavat punaista väriä.

### Elementtien keskittäminen

Elementti voidaan keskittää vaakasuunnassa seuraavasti:

```css
body {
  width: 600px;
  margin: 0 auto;
}
```

- `margin: 0` poistaa ylä- ja alamarginaalin.
- `auto` jakaa vapaan tilan tasaisesti vasemmalle ja oikealle.
- Elementti keskitetään vaakasuunnassa.

### Paddingin lyhennetty kirjoitustapa

Paddingille voidaan antaa neljä arvoa:

```css
padding: 0 20px 20px 20px;
```

Arvojen järjestys on:

1. Yläreuna (top)
2. Oikea reuna (right)
3. Alareuna (bottom)
4. Vasen reuna (left)

Jokainen arvo voidaan määrittää myös erikseen:

```css
padding-top: 0;
padding-right: 20px;
padding-bottom: 20px;
padding-left: 20px;
```

### Otsikon tyylittely ja tekstivarjo

```css
h1 {
  margin: 0;
  padding: 20px 0;
  color: #00539f;
  text-shadow: 3px 3px 1px black;
}
```

`text-shadow` lisää tekstille varjon.

Arvojen järjestys:

1. Vaakasuuntainen siirtymä.
2. Pystysuuntainen siirtymä.
3. Varjon sumennus.
4. Varjon väri.

### Kuvan keskittäminen ja skaalaaminen

Kuvan keskittämiseen voidaan käyttää seuraavaa CSS-koodia:

```css
img {
  display: block;
  margin: 0 auto;
  max-width: 100%;
}
```

- `display: block` muuttaa kuvan lohkotason elementiksi.
- `margin: 0 auto` keskittää kuvan.
- `max-width: 100%` estää kuvaa ylittämästä ympäröivän elementin leveyttä.

### Google Fonts

Google Fontsista voi hakea verkkosivulle erilaisia fontteja.

Sivusto: https://fonts.google.com/

Fontti voidaan liittää HTML-tiedostoon esimerkiksi näin:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Roboto&display=swap"
  rel="stylesheet"
/>
```

Tämän jälkeen fontti otetaan käyttöön CSS:ssä:

```css
html {
  font-family: 'Roboto', sans-serif;
}
```

### Tärkeimmät asiat

- HTML rakentaa verkkosivun rakenteen, CSS määrittää ulkoasun.
- Ulkoinen CSS-tiedosto on yleensä paras tapa lisätä tyylejä.
- CSS-sääntö koostuu valitsimesta ja määrittelyistä.
- `color` muuttaa tekstin väriä.
- `background-color` muuttaa taustaväriä.
- `font-size` muuttaa tekstin kokoa.
- `margin` määrittää ulkoisen tilan.
- `padding` määrittää sisäisen tilan.
- `border` määrittää reunaviivan.
- `display: block` muuttaa elementin lohkotason elementiksi.
- `margin: 0 auto` keskittää elementin vaakasuunnassa.
- `max-width: 100%` auttaa pitämään kuvan sen ympäröivän elementin sisällä.

### Lähteet

- [MDN – Styling the content](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Styling_the_content)
- [Google Fonts](https://fonts.google.com/)
