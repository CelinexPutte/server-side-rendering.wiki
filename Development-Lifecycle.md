# Analyseren
**08-03-2023:**

Ik kon helaas niet aanwezig zijn bij de briefing. Ik heb aan een studiegenoot die bij dezelfde opdrachtgever zit gevraagd wat de opdracht is. Vervolgens heb ik alle bijbehorende documenten bekeken en vragen gesteld over wat ik nog niet begreep.

**16-03-2023:**

De opdrachtgever is langsgekomen omdat er toch nog een aantal onduidelijkheden waren. Van tevoren heb ik vragen bedacht en opgeschreven.

(vervolg)


# Ontwerpen
**10-03-2023:**

We hadden al een ontwerp gekregen van de opdrachtgever. Het doel was dus om deze na te maken. Hierdoor heb ik niet veel gedaan in de ontwerpfase. Wel heb ik een breakdownschets gemaakt:

<img src="https://user-images.githubusercontent.com/112859814/225001747-26798697-ac8b-41da-a2f3-dcd8ca982fab.jpg" alt="" height=400px>


# Bouwen
**08-03-2023:**

Ik heb de eerste opzet gemaakt. Ik heb node geïnstalleerd voor dit project. Vervolgens heb ik het mapje 'views' aangemaakt met daarin head.ejs, nav.ejs, foot.ejs en index.ejs. Daarna heb ik het mapje 'public' gemaakt met daarin een map voor afbeeldingen en fonts (ik wist dat ik die nodig had van vorige opdrachten). In de map 'public' heb ik ook een css en js document aangemaakt.

Vervolgens heb ik naar het voorbeeld van Justus gekeken hoe ik mijn server.js document moest indelen. Eigenlijk heb ik dit document van mijn vorige project gekopieerd en een beetje aangepast vanwege de link naar de api.

**10-03-2023:**

Vandaag ben ik begonnen met de structuur van mijn pagina. Ik heb gebruik gemaakt van een `forEach` element om een 'kaartje' voor elke smartzone te maken.

```
<% smartzones.forEach(smartzone => { %>
            ...
        <% }) %>
```

In dit element heb ik de volgende elementen gebruikt:
* `<img>` met de afbeelding
* `<h2>` met de naam van de smartzone
* `<p>` met het adres
* `<p>` met de prijs
* `<button>` 2x om te boeken

In plaats van de kaart heb ik voor nu een `<img>` als placeholder gebruikt.

Vervolgens ben ik begonnen met de opmaak in css. Als eerste heb ik de fonts in de assets gezet. Deze had ik nog van de vorige opdrachten. Daarna heb ik de kleuren in de `:root` gedefinieerd met variabelen. Verder heb ik de volgende aanpassingen voor de hele pagina gedaan:

```
* {
    margin: 0;
    box-sizing: border-box;
    font-family: Rajhandi, sans-serif;
    font-size: 1em;
    line-height: 1.4;
    scroll-behavior: smooth;
    color: var(--black-color);
}
```

Aangezien de basis van het ontwerp komt van de pagina van Milan en Thomas, heb ik de basis structuur van hun code gebruikt met betrekking tot de opmaak. Denk hierbij aan de padding, border-radius en de positie van het middenvlak. 

Ik ben begonnen met alvast een paar onderdelen goed te positioneren. Hiervoor heb ik ook een paar elementen in een `<div>` gezet en class names gebruikt.

**13-03-2023:**


# Integreren
**10-03-2023:**

Ik heb mijn repository gelinkt op cyclic. Nu heeft de pagina een live link. Deze staat ook in de 'about' en de 'Readme'.


# Testen
**08-03-2023:**

Tijdens het aanpassen van mijn server.js document, wilde ik testen of de data correct werd opgehaald. Dit deed ik door `console.log()` te gebruiken. Hierbij kreeg ik een foutmelding. Eerst heb ik zelf gekeken of ik het probleem kon vinden en vervolgens heb ik 2 medestudenten gevraagd of zij het wisten. Uiteindelijk ben ik naar Koop gegaan en die heeft mij geholpen en ook uitgelegd wat de fout was.

