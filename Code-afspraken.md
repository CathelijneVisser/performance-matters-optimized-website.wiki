## Afbeeldingen 
* Afbeeldingen hebben een alt text
* Afbeeldingen hebben een WebP als optie met een fallback naar jpg of jpeg
* Afbeeldingen hebben een width en height
* Afbeeldingen hebben lazy loading

_Voorbeeld:_
``` html
<picture>
    <source srcset="assets/img/voorbeeld.webp" type="image/webp">
    <img src="assets/img/voorbeeld.png" alt="Alternatieve tekst" width="80px" height="40px">
</picture>
```

## Kleuren

## Css opbouw
* De opbouw in het document is als volgt:
    1. Fonts inladen
    2. De :root met variabelen
    3. `*`
    4. De 'basics' met styling op html elementen
    5. Evt de lay-out voor `grid`
    6. De volgorde waarin onderdelen in de html code staan aanhouden
    7. De keyframes voor animaties
* Boven elk 'groot' onderdeel staat een comment met een rij van sterretjes hierboven en -onder
* Boven elk 'klein' onderdeel staan een comment
* Variabelen worden in het Engels geschreven met kebab-case

_Voorbeeld:_
``` css
/***********************************************************************************************************************/
/* Book */
/***********************************************************************************************************************/

.book {
    padding: 2rem;
    overflow-y: scroll;
}

h1 {
    font-size: 2rem;
}

/* Form */

fieldset {
    border: none;
    padding: 0;
    margin: 1.5rem 0 0 0;
    display: flex;
    flex-direction: column;
}

legend {
    padding: 0;
    font-size: 1.3rem;
    font-weight: 600;
}

label {
    margin-top: 0;
    margin-bottom: 0.3rem;
}

/* Input types */

select {
    width: 22rem;
    border: var(--border-form);
    border-radius: var(--border-radius-form);
    cursor: pointer;
}

input[type=date], [type=time] {
    width: 8rem;
    border: var(--border-form);
    border-radius: var(--border-radius-form);
    cursor: pointer;
}

input[type=text], [type=email] {
    padding-left: 0.5rem;
    border: var(--border-form);
    border-radius: var(--border-radius-form);
    max-width: 22rem;
    cursor: text;
}

/* Invalid */

input.invalid, select.invalid {
    border: solid 2px red;
    background-color: rgba(255, 0, 0, 0.2);
}

/* Submit */

.submit-button {
    position: relative;
    margin-top: 1rem;
    height: calc(4rem - 1.2rem);
    width: 22rem;
    z-index: 1;
}
```

## JS client opbouw 
* De code is opgebouwd per ...
* In comments staat geschreven waarvoor bepaalde code is per ...
* Er staat boven code waar het stuk code voor is
* Variabelen worden in het Engels geschreven en met lowerCamelCase

## EJS opbouw

## Node opbouw
* Er staat boven code waar het stuk code voor is
* De structuur van de code is als volgt: 
    1. alle dingen die we nodig hebben aanroepen/instaleren 
    2. routes instellen 
    3. port regelen 
    4. hulpmiddelen routes
* De routes staan bij elkaar en op volgorde van de pagina's en er staat boven in comments naar welke pagina en welke methode
* Het poortnummer heeft er een link bij naar de localhost
* Variabelen worden in het Engels geschreven en met lowerCamelCase

_Voorbeeld:_
``` js
//book - get

server.get("/book", (request, response) => {
  let urlSmartzones = `${process.env.API_URL}/smartzones`
  fetchJson(urlSmartzones).then((smartzones) => {
    let id = request.query.id
    let url = `${process.env.API_URL}/reservations?id=${id}`
    let time = request.query.time
    fetchJson(url).then((reservations) => {
      let data = {smartzones: smartzones, reservations: reservations}
      response.render("book", {smartzones: data.smartzones.smartzones, selectedSmartzoneId: id, time: time})
    })
  })
})
```

## Taal in code
* We gebruiken overal Engels

## Comments
