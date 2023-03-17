# Analyseren
**08-03-2023:**

Ik kon helaas niet aanwezig zijn bij de briefing. Ik heb aan een studiegenoot die bij dezelfde opdrachtgever zit gevraagd wat de opdracht is. Vervolgens heb ik alle bijbehorende documenten bekeken zoals de backlog en het [miro bord](https://miro.com/app/board/uXjVPhWkx-E=/). Ik heb vragen gesteld over wat ik nog niet begreep.

Hier het miro bord:

<img src="https://user-images.githubusercontent.com/112859814/225869318-e5c0fc32-2652-40cc-b2bf-530563d9daf8.jpg" alt="">

**16-03-2023:**

De opdrachtgever is langsgekomen omdat er toch nog een aantal onduidelijkheden waren. Van tevoren heb ik vragen bedacht en opgeschreven. 

* Waar verwijzen de andere opties in de navigatie heen?
* Waar verwijzen de 'book now' en 'book later' knoppen heen?
* Waar vind je meer informatie over een smartzone?
* Hoe worden de favorieten weergeven?

Dit heb ik uitgewerkt in een [document](https://icthva.sharepoint.com/:w:/r/sites/FDMCI_EDU_CMD_FDND_2223/Gedeelde%20documenten/Opdrachtgever%20Coding%20the%20Curbs/Vragen%20CTC.docx?d=wcf00cd32fee246879bb672962798b2be&csf=1&web=1&e=hqEGVu).

Tijdens het overleg heb ik alle vragen kunnen stellen en de antwoorden opgeschreven in een documentje. Verder heeft de opdrachtgever ook nog wat uitgelegd over hoe hij de kaart voor zich ziet en hoe de zoekfunctie zou moeten werken. Het is nu duidelijk voor mij wat er moet gebeuren.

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

Vandaag heb ik me bezig gehouden met de styling buttons. Om onderscheid te maken tussen de knoppen, heb ik gebruik gemaakt van `button`, `button:first-of-type` en `button:last-of-type`. Ik heb de gradient kleur toegevoegd aan de variabelen. Verder heb ik het logo beter gepositioneerd.

We hebben de iconen die gebruikt worden in het design gekregen. Het zijn svg's. Ik heb de iconen die ik nodig had opgezocht en bij de navigatie toegevoegd. Ik heb ze in de `<a>` gezet, zodat ook het icoon klikbaar is.

**15-03-2023:**

Vandaag heb ik de laatste aanpassingen aan mijn pagina gedaan. Als eerst heb ik de navigatie items gestyled. Nu staan het icoon en de tekst netjes onder elkaar. Ook staan de items netjes verspreid over de balk.

Daarnaast heb ik de header met het logo en de navigatie vastgezet. Zo zijn deze altijd zichtbaar en te bereiken.

# Integreren
**10-03-2023:**

Ik heb mijn repository gelinkt op cyclic. Nu heeft de pagina een live link. Deze staat ook in de 'about' en de 'Readme'.

# Testen
**08-03-2023:**

Tijdens het aanpassen van mijn server.js document, wilde ik testen of de data correct werd opgehaald. Dit deed ik door `console.log()` te gebruiken. Hierbij kreeg ik een foutmelding. Eerst heb ik zelf gekeken of ik het probleem kon vinden en vervolgens heb ik 2 medestudenten gevraagd of zij het wisten. Uiteindelijk ben ik naar Koop gegaan en die heeft mij geholpen en ook uitgelegd wat de fout was.

**16-03-2023:**

Aangezien we volgende sprint verder gaan met dit project, heb ik mij niet heel erg gefocust op het testen. Wel heb ik nog even een lighthousetest gedaan voor de toegankelijkheid. Hier de resultaten:

<img src="https://user-images.githubusercontent.com/112859814/225645315-dc715836-b001-47e3-9406-458e636e11d3.jpg" alt="" height=400px>

De melding komt door de kleur van de tekst 'smartzones'. Deze voldoet niet aan de regels van het kleurcontrast. Ik had al zo'n voorgevoel. Aan de andere kant, zou een screenreader dit voorlezen aangezien het een `<h1>` is. Misschien ga ik de kleur toch nog iets donkerder maken volgende sprint.

