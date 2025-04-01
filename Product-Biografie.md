# Project Tech - F1 Quiz Battle
Teamleden: Reuben Reuben auf dem Brinke, Jaydey Faasen, Berend Jansen, Pien van kalkeren klas: Tech 1

## De opdracht:
Je ontwerpt en ontwikkelt in een team van 4 een matching website waar bezoekers een account kunnen aanmaken en content kunnen selecteren / filteren / sorteren om tot een match te komen.
Ieder teamlid is verantwoordelijk voor een component van de website.
Samen ben je verantwoordelijk voor het geheel.

## Fase 1: Orienteren
### Gebruikersbelangen:
* Gebruikers moeten content kunnen selecteren / filteren / sorteren
* Gebruikers moeten aan elkaar gekoppeld kunnen worden
* Gebruikers moeten content te zien krijgen op basis van hun voorkeuren

### Fase 1: Gebruikersonderzoek

_**Interview 1 - Jip 19 jaar oud - De Casual Fan**_

**1.⁠ ⁠Wat spreekt je het meeste aan in een Formule 1-community?**
De gezelligheid en de vibe van andere fans. Het is leuk om met mensen te praten over de laatste race of geruchten.

**2.⁠ ⁠Wat zijn voor jou de belangrijkste functies van een Formule 1-website?**
Nieuws, race-informatie en af en toe wat leuke achtergrondverhalen over de coureurs.

**3.⁠ ⁠Hoe zou je de ideale manier beschrijven om met andere Formule 1-fans te communiceren?**
Gewoon lekker via social media, reacties op posts of via een simpele chat. Het moet makkelijk zijn!

**4.⁠ ⁠Welke specifieke voorkeuren zou je willen instellen in je profiel?**
Misschien gewoon mijn favoriete team en coureur, en de races die ik niet wil missen.

**5.⁠ ⁠Wat is voor jou de belangrijkste reden om een Formule 1-fan te volgen?**
Ik volg vooral voor de spanning van de races en de rivaliteit tussen de coureurs.

**6.⁠ ⁠Hoe zie je de interactie met andere gebruikers?**
Meestal gewoon leuke gesprekken, soms wat felle discussies, maar alles is altijd goed bedoeld.

**7.⁠ ⁠Hoe aantrekkelijk zou je het vinden om een Formule 1-quiz te spelen tegen andere fans?**
Zeker leuk! Vooral als het lekker kort en makkelijk is.

**8.⁠ ⁠Zou je het leuk vinden om jouw quiz-resultaten te vergelijken met anderen op een leaderboard?**
Ja, dat zou ik wel tof vinden. Even kijken hoe ik het heb gedaan ten opzichte van andere fans.

**Persona (f1 community)**

<img src="https://github.com/user-attachments/assets/934c1328-e11b-4d16-85ab-db8d6ac1026b" width="500">


### Technische eisen:
* Frontend: HTML, CSS, JavaScript
* Backend: API (MongoDB database), NodeJS, Express, EJS

## Fase 2: Conceptualiseren
### Brainstorm verschillende concepten / ondewerpen voor onze matching website:
* Matching website sport-evenementen
* Matching website voetbal-wedstrijden
* Matching website touristen (samen reizen?)
* Matching website locatie vissen
* Matching website vakantiebestemmingen
* Matching website concerten
* Matching website eten
* Matching website random feitjes (op basis van account?)
* Matching website Formule 1 quiz vs vrienden
* Matching website fitness (workouts/vooruitgang?)
* Matching website live sport updates
* Matching website Pokemon persoonlijkheids test
Wij hebben gestemd op onze favorieten en zijn uitgekomen op de Matching website voor Formule 1 fans

### Wat is de doelgroep?
16-45 jaar, aangezien deze groep doorgaans actief is op sociale media en geïnteresseerd is in digitale platforms.

### Intresse(s):
Formule 1
Motorsport
Coureurs
Racing teams
Circuits
Race-statistieken

### Interacties:
* Registratie/Account aanmaken: Gebruikers moeten een profiel aanmaken waarin ze hun voorkeuren kunnen aangeven (favoriete coureurs, teams, races).
* Koppelen van voorkeuren: Gebruikers kunnen voorkeuren instellen, zoals favoriete coureurs, teams, of specifieke circuits, en de website matcht ze met andere gebruikers die vergelijkbare voorkeuren hebben.
* Coureur Vergelijken: Gebruikers kunnen coureurs vergelijken op basis van prestaties in verschillende seizoenen, statistieken, en winratio’s.
* Berichten en Discussies: Gebruikers kunnen berichten sturen of discussiëren met anderen over bepaalde races of coureurs. 
* Leaderboard: Er kan een leaderboard zijn waar gebruikers kunnen zien hoe goed hun voorspellingen of match-making keuzes zijn in vergelijking met anderen.

### Hoe is de look en feel?
De look en feel van de website moet snel, energiek, en professioneel aanvoelen, passend bij de dynamiek van Formule 1.

### Design: 
Strakke, moderne lay-out met veel visuele elementen zoals beelden van coureurs, auto’s, en racecircuits. Kleurenschema: Gebruik van een dynamisch kleurenpalet, geïnspireerd door F1 (bijv. zwart, wit, rood, en metallic tinten).

### Ons gekozen concept:
De website stelt gebruikers in staat om Formule 1-coureurs met elkaar te vergelijken, hun voorkeuren aan te geven, en ze te matchen met andere fans die vergelijkbare interesses delen. Gebruikers kunnen bijvoorbeeld een specifieke coureur selecteren en zien wie hun favoriete coureur is, maar ook andere fans vinden die dezelfde coureur als favoriet hebben. Bovendien kunnen ze hun meningen delen en discussiepunten op basis van prestaties, historische gegevens en voorspellingen van toekomstige races.

### Job Stories:
vb wanneer (situatie) ik wil (motivatie) zodat ik kan (verwachte uitkomst)

* Wanneer ik Formule 1-fan ben, wil ik mijn favoriete coureur vergelijken met anderen, zodat ik kan zien hoe goed mijn keuze is in vergelijking met andere fans.

* Wanneer ik een specifieke coureur leuk vind, wil ik gebruikers vinden die ook fan zijn van dezelfde coureur, zodat ik met hen kan discussiëren over zijn prestaties en racen in verschillende seizoenen.

* Wanneer ik meer wil weten over een specifieke coureur, wil ik toegang krijgen tot gedetailleerde statistieken en historische gegevens, zodat ik mijn kennis kan verdiepen en mijn keuze voor een favoriete coureur kan onderbouwen.

* Wanneer ik door de lijst van favoriete coureurs van andere gebruikers kijk, wil ik zien welke gebruikers vergelijkbare voorkeuren hebben, zodat ik nieuwe vrienden kan maken die dezelfde passie voor Formule 1 delen.

* Wanneer ik op de website zit, wil ik snel door coureurs en hun prestaties kunnen navigeren, zodat ik eenvoudig vergelijkingen kan maken en zie wie de beste is op verschillende circuits.

* Wanneer ik mijn favoriete team of coureur heb ingesteld, wil ik dat de website me automatisch voorstellen doet voor andere fans met vergelijkbare voorkeuren, zodat ik mijn netwerk van Formule 1-vrienden kan uitbreiden.

* Wanneer ik een specifieke race heb gemist, wil ik de resultaten en prestaties van coureurs in die race kunnen bekijken, zodat ik geen belangrijke informatie mis.

* Wanneer ik met andere fans wil praten, wil ik direct berichten kunnen sturen en discussiëren, zodat ik mijn mening kan delen over races, strategieën of toekomstige voorspellingen.

* Wanneer ik nieuw ben in de Formule 1-wereld, wil ik aanbevelingen krijgen over coureurs en teams, zodat ik een beter begrip krijg van wie ik misschien wil volgen.

* Wanneer ik een race wil terugkijken, wil ik hoogtepunten en analyse van de prestaties van mijn favoriete coureur kunnen vinden, zodat ik geen belangrijke momenten mis.

* Wanneer ik een discussie wil starten over een controversiële racebeslissing, wil ik een forum of commentsectie hebben, zodat ik meningen van andere fans kan verzamelen en bespreken.

* Wanneer ik een favoriet team heb, wil ik updates krijgen over hun coureurs en prestaties, zodat ik altijd op de hoogte blijf van de laatste ontwikkelingen.

* Wanneer ik wil weten welke coureur het populairst is onder fans, wil ik een ranglijst van favoriete coureurs kunnen zien, zodat ik kan vergelijken hoe mijn voorkeuren zich verhouden tot die van anderen.

* Wanneer ik snel wat leuke feitjes op wil zoeken over Formule 1, bijvoorbeeld een lijst van kampioenen per jaar, wil ik dit op verschillende manieren kunnen sorteren zodat ik makkelijk het feitje waar ik naar op zoek was kan achterhalen.

* Wanneer ik actief een raceweekend aan het volgen ben, wil ik een overzicht van de kwalificatieresultaten, strategieën en voorspellingen kunnen zien, zodat ik goed voorbereid ben op de race.

* Wanneer ik in discussie ben over een race, wil ik polls kunnen maken en stemmen op meningen van anderen, zodat ik kan zien hoe de community over een bepaalde kwestie denkt.

* Wanneer ik benieuwd ben hoe teams relatief aan elkaar presteren, wil ik duidelijke grafieken waarin de prestaties van deze teams met elkaar vergeleken worden, zodat ik niet de hele tijd tussen paginas hoef te wisselen.

* Wanneer ik wil achterhalen welke bandenstrategie het effectiefst tijdens een bepaald raceweekend, wil ik per race kunnen zien welke coureur/team welke strategie heeft toegepast en waar zij geeindigt zijn.

* Wanneer ik fans met dezelfde interesses als ik wil vinden wil ik deze kunnen filteren op basis van formule 1 interesses en toevoegen.

* Wanneer ik mijn kennis van Forumle 1 wil testen wil ik tegen andere fans kunnen strijden en concurreren in de vorm van een wedstrijd.

* Wanneer ik de statistieken van een recente Formule 1 wedstrijd wil bekijken wil ik dit overzichtelijk kunnen doen.

* Wanneer ik wil discussiëren met anderen over recente Formule 1 gebeurtenissen wil ik dit kunnen doen met mensen die op het zelfde kennis niveau zitten als ik.

## fase 3 Prototypen en uitwerken

### Schetsen:

**lo-fi schermen**

<img src="https://github.com/user-attachments/assets/f268ab07-b449-4497-8c5f-b742d027a97d" width="200" />
<img src="https://github.com/user-attachments/assets/3bc7322b-5ca1-4ca2-b812-82507f07d604" width="200" />
<img src="https://github.com/user-attachments/assets/c2915138-1e8e-45e4-8d32-b3428484252d" width="200" />
<img src="https://github.com/user-attachments/assets/b3864ea0-aed4-4124-8448-52053c187e32" width="200" />

**Visie bord**

<img src="https://github.com/user-attachments/assets/2f684d50-b778-4e4d-9c8f-f43346652777" width="400">


**high-fi versie homepage**

<img src="https://github.com/user-attachments/assets/7788d77a-c142-4715-9736-007c85aa2b27" width="200">


### Requirements list (a.d.h.v. Job stories):

### Componenten matching website:
* Account aanmaken -> voorkeuren instellen
* Inloggen
* Vrienden toevoegen
* Data archief 
* Quiz (op basis van voorkeuren / level ?)
* Community posts maken

### Verdeling componenten per teamlid:
Jaydey & Pien doen vooral frontend en Reuben & Berend doen vooral backend. 

* Jaydey: Vormgeving alles, filteren & sorteren, 1e versie quiz
* Pien: Vormgeving alles, filteren & sorteren, 1e versie quiz

* Reuben: Inloggen, voorkeuren instellen, community posts
* Berend: Inloggen, account aanmaken, data archief


## fase 4 Prototypen en uitwerken

(interviews)
* data base koppelen en data aanvullen
* Inlog functie

## fase 5 Prototypen en uitwerken

* Quiz data base maken + opmaak website 
* Archief pagina data ophalen
* Community pagina

## fase 6 Prototypen en uitwerken

* Profiel functie
* Opmaak website 
* Vrienden pagina aanmaken
* Zoek functie



## fase 7 Prototypen en uitwerken

* Opmaak website 
* Archief pagina filteren en sorteren (list.js)

## Fase 8 Afronding & User test

### User Test: Website Functionaliteit & Ervaring

Doel:

Testen of de filter- en zoekfunctionaliteit goed werkt en of de opmaak van de website duidelijk is.
Deelnemers:

5 gebruikers met verschillende ervaringsniveaus in websites gebruiken.
Testscenario’s & Vragen:

  **Filterfunctionaliteit**

       * Kun je een lijst filteren op alfabetische volgorde?

       * Zou je het fijn vinden om meerdere filters tegelijk te gebruiken? (Bijv. filteren op winst én punten)

       * Wat zou je verbeteren aan de filteropties?

 **Zoekfunctie**

       * Typ de naam van een item in de zoekbalk. Vond je snel wat je zocht?

       * Verwachtte je dat de lijst direct zou filteren terwijl je typt?

       * Zou je een knop "reset filters" handig vinden?

**Opmaak & Gebruiksvriendelijkheid**

       * Hoe duidelijk vind je de opmaak van de website op een schaal van 1-10?

       *  Zijn de titels (H1, H2) goed te onderscheiden van de gewone tekst?

       *  Wat zou je verbeteren aan de visuele presentatie van de site?

** Navigatie & Snelheid**

       * Was het duidelijk hoe je van pagina naar pagina kon navigeren?

       * Hoe vond je de laadsnelheid van de pagina’s?

       * Waar liep je eventueel tegenaan tijdens het gebruik?


### Voorbeeld gebruiker test (Edwin, 50 jaar, f1 basic fan) 

  **Filterfunctionaliteit**

        * "Ja, filteren op alfabet werkt."

        * "Ja, filters op winst en punten zouden echt een verbetering zijn."

        * "Misschien een schuifbalk of checkboxes voor meerdere filters?"

**Zoekfunctie**

        * "Zoekfunctie werkt prima, maar had iets sneller kunnen reageren."

        * "Ik had verwacht dat de lijst live zou filteren."

        * "Een reset-knop zou handig zijn, vooral bij veel filters."

**Opmaak & Gebruiksvriendelijkheid**

       *  "Ik geef een 8. Alles is vrij strak, maar kan visueel wat spannender."

       *  "Nee, de titels zijn niet altijd even duidelijk als koppen."

       *  "Misschien kleuren of iconen toevoegen bij belangrijke secties?"

**Navigatie & Snelheid**

       *  "Navigeren is intuïtief, ik kon alles redelijk snel vinden."

        * "Snelheid is prima."

        * "Misschien breadcrumbs of een vaste navigatiebalk?"



### Resultaten van de User Test

**1. Filteropties kunnen uitgebreider**

    Momenteel kan er op alfabet gefilterde worden, maar gebruikers gaven aan dat ze graag meerdere filters tegelijk willen gebruiken & willen kunnen sorteren op o.a (winst, punten, polariteit).


**2. Opmaak van de website is duidelijk, maar kan visueel aantrekkelijker**

   Enkele testers gaven aan dat bepaalde lettertypes iets consistenter in verschil mogen zijn in de opbouw. Veel lettertype van de h1 en h2               lijkt op sommige body tekst waardoor ze niet altijd begrijpen wat het belangrijkste is. 



