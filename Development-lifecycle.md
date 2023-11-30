Welcome to the look-and-feel-corporate-identity wiki!

# analyseren
Ik heb de instructies gelezen en de leertaak geforkt. Ik had bij de vorige sprint review feedback gekregen en ben dus weer verder gegaan met dezelfde userstory.

 > maak de uitleningen en verlengen pagina binnen een familie overzichtpagina.

Hierbij is het ook de bedoeling dat ik de huisstijl van de living styleguide van OBA hier in mee neem. Ook hebben we het in deze sprint gehad over custom properties, hier wil ook proberen meer op te letten tijdens het coderen.

# ontwerpen

Voor het ontwerp heb ik mijn ontwerp van de vorige sprint erbij gepakt en hier een header aan toegevoegd. De layout van de OBA website van de vorige sprint was namelijk een beetje chaotisch. Ook wilde ik naast de dark-mode, een extra contrast-mode. Zo kan ik de nieuwe huisstijl van OBA toch aanhouden, zonder dat dit ten koste gaat van de toegankelijkheid. Hieronder een idee van hoe de website er dit keer uit zou moeten zien.

<img width="500" alt="image" src="https://github.com/wingsvn/look-and-feel-corporate-identity/assets/144009709/c532942a-e6c1-4fb0-a979-f7936a9ee4e8">

<img width="500" alt="image" src="https://github.com/wingsvn/look-and-feel-corporate-identity/assets/144009709/12da702b-c1bf-4281-9492-04a23bf3bfef">

<img width="500" alt="image" src="https://github.com/wingsvn/look-and-feel-corporate-identity/assets/144009709/ab234599-28e6-466f-922c-018f5ab26e35">


# bouwen

Ik ben helemaal van scratch begonnen met bouwen. Mijn code is opgedeeld in een header, nav en main. 
Ik heb een header gemaakt en in de header heb ik een zoekbar toegevoegd. Na het maken van de header ben ik begonnen met het bouwen van een navigatiebar. Deze bestond in principe al vanuit het template van Amber (2e jaarsstudent). Maar ik wilde toch nog een poging doen om deze zelf te bouwen. Het lukte mij alleen niet om er een functie op te zetten waarbij de navigatiebar ook dicht te klappen is. Dus dat had ik even gelaten voor wat het is. Ik ben toen verder gaan werken aan de main content, de uitleningen. Hier heb ik hetzelfde concept gebruikt als bij de vorige sprint, maar opnieuw gecodeerd. Wel heb ik wat veranderd qua kleur en contrast. Mijn verlengen button heb ik veranderd van rood naar wit, omdat dit te alarmerend over kwam. Ook heb ik de tekst van zwart veranderd naar grijs, omdat dit in vormgeving te hard was volgens de opdrachtgever. Verder heb ik ook knoppen toegevoegd bij de producten, door buttons in dezelfde div te zetten als de artikelen. Helaas lukte mij het nog niet om deze ook werkend te krijgen. Daarna heb ik op een aantal buttons de disabled-functie toegevoegd. Zodat alleen boeken korter dan een inlevertijd van 5 dagen verlengd kunnen worden. 

``` CSS
.item button:disabled {
    color: #D8D9D9;
    cursor: not-allowed;
    pointer-events: none;
}
```

Met @media heb ik de zoekbalk verkort, zodat deze op mobiel ook past. Door er op te hoveren wordt de zoekbalk weer verlengd.


```CSS
@media screen and (max-width: 40rem) {
    .search-bar input {
        width: 0rem;
    }

.search-bar:hover input {
        width: 6rem;
    }

```


Door de aanpassing van de kleuren, is de pagina minder toegankelijk geworden. Om dit op te lossen heb ik contrast modus toegevoegd
voor een hoger contrast. Deze moet dan net zo gaan werken als de darkmode. Omdat ik hiervoor Javascript nodig heb, werkt deze modus nog niet.


# integreren
Mijn code is up-to-date en staat live op mijn Github pagina.

# testen
Ik test mijn website doorgaans tijdens het bouwen van de website. 

## toegankelijkheidstest

### Lighthouse test
Ik heb mijn website ook getest op toegankelijkheid m.b.v. de Lighthouse test. Hieruit kwam de testscore: 95. Dit komt door onvoldoende contrast tussen de elementen.


<img width="1000" alt="image" src="https://github.com/wingsvn/look-and-feel-corporate-identity/assets/144009709/d5d8cb90-8945-4eea-af94-95a47d460d10">

### keyboard test
Vervolgens ben ik gaan tabben door mijn website. De browser gaat door alle url's en buttons heen op de juiste volgorde. Er komt een focus ring om deze elementen. Alleen bij de "verlengen" buttons is deze moeilijker te zien vanwege de kleur-contrast.

### screenreader
Ook hier volgt de browser mijn website volgens DOM order en krijgen alle interactieve elementen een focus ring. Deze zijn ook duidelijker dan die bij de keyboard test.


## sprint review met opdrachtgever

Ik heb met de opdrachtgever van OBA, Mark Vos, en andere studenten een sprint review gedaan in OBA Oosterdok. Hier heb ik mijn website gepresenteerd. Ik heb erbij verteld met welke userstory ik bezig ben geweest deze sprint en welke aanpassingen ik heb gedaan met de feedback uit de vorige sprint. Hier op heb ik vervolgens weer nieuwe feedback gekregen. Daarnaast heb ik ook de feedback van Mark op andere studenten die eventueel ook voor mij van toepassing zou kunnen zijn meegenomen.

* OBA hanteert geen regels op wanneer je kan verlengen, de button-disabled is hiervoor dus niet nodig.
* button disabled zou eventueel gebruikt kunnen worden op niet-te-verlengen boeken, omdat ze bijv. al door iemand anders gereserveerd zijn.
* Wat komt er te staan als je te laat bent met inleveren? Welke informatie komt er dan te staan?
* misschien nog een search-bar/zoekfunctie op de uitleningen pagina zelf?


Algemene feedback
* helemaal geen rode interactieve elementen gebruiken, vanwege de alarmerende kleur.
* zoekfuncties horizontaal boven aan de pagina 


De feedback neem ik mee naar de volgende sprint door er issues van aan te maken.

<img width="800" alt="image" src="https://github.com/wingsvn/look-and-feel-corporate-identity/assets/144009709/b954b90b-c2af-4f02-b690-a4a52368b79b">
