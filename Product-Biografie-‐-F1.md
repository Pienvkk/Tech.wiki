# **Project Tech - F1 Quiz Battle**  

### **Teamleden:**  
- **Reuben auf dem Brinke**  
- **Jaydey Faasen**  
- **Berend Janssen**  
- **Pien van Kalkeren**  


### **Klas:**  
Tech 1  


## **De Opdracht**  

In een team van vier maak je een **matching website** waar bezoekers een account kunnen aanmaken en content kunnen **selecteren, filteren en sorteren** om tot een match te komen.  


### **Teamverantwoordelijkheden:**  
- Elk teamlid is verantwoordelijk voor een component op de website.  
- Gezamenlijk zorgen we voor een goed functionerend en gebruiksvriendelijk eindproduct.  
- Samenwerken en afstemmen is belangrijk om alle code & componenten op elkaar aan te laten sluiten.  


### Doel: 

Het doel is een **intuitieve en efficiënte webapplicatie** te ontwikkelen, waarbij gebruikers eenvoudig de juiste match kunnen vinden op basis van de beschikbare filter- en sorteeropties.  

<br>

## Fase 1: Orienteren

### Gebruikersbelangen:
* Gebruikers moeten content kunnen selecteren / filteren / sorteren
* Gebruikers moeten aan elkaar gekoppeld kunnen worden
* Gebruikers moeten content te zien krijgen op basis van hun voorkeuren

### Technische eisen:
* Frontend: HTML, CSS, JavaScript
* Backend: API (MongoDB database), NodeJS, Express, EJS

<br>

## Fase 2: Conceptualiseren
### Brainstorm verschillende concepten / ontwerpen voor onze matching website:
* Matching website sport-evenementen
* Matching website voetbal-wedstrijden
* Matching website touristen 
* Matching website locatie vissen
* Matching website vakantiebestemmingen
* Matching website concerten
* Matching website eten
* Matching website random feitjes (op basis van account?)
* Matching website Formule 1 quiz vs vrienden
* Matching website fitness (workouts/vooruitgang?)
* Matching website live sport updates
* Matching website Pokemon persoonlijkheid test
**Wij hebben gestemd op onze favorieten en zijn uitgekomen op de Matching website voor Formule 1 fans**

<br>

### Wat is de doelgroep?
16-45 jaar, aangezien deze groep doorgaans actief is op sociale media en geïnteresseerd is in digitale platforms.

<br>

### Intresse(s):
Formule 1
Motorsport
Coureurs
Racing teams
Circuits
Race-statistieken

<br>

### Interacties:
* Registratie/Account aanmaken: Gebruikers moeten een profiel aanmaken waarin ze hun voorkeuren kunnen aangeven (favoriete coureurs, teams, races).
* Koppelen van voorkeuren: Gebruikers kunnen voorkeuren instellen, zoals favoriete coureurs, teams, of specifieke circuits, en de website matcht ze met andere gebruikers die vergelijkbare voorkeuren hebben.
* Coureur Vergelijken: Gebruikers kunnen coureurs vergelijken op basis van prestaties in verschillende seizoenen, statistieken, en winratio’s.
* Berichten en Discussies: Gebruikers kunnen berichten sturen of discussiëren met anderen over bepaalde races of coureurs. 
* Leaderboard: Er kan een leaderboard zijn waar gebruikers kunnen zien hoe goed hun voorspellingen of match-making keuzes zijn in vergelijking met anderen.

<br>

### Hoe is de look en feel?
De look en feel van de website moet snel, energiek, en professioneel aanvoelen, passend bij de dynamiek van Formule 1.

<br>

### Design: 
Strakke, moderne lay-out met veel visuele elementen zoals beelden van coureurs, auto’s, en racecircuits. Kleurenschema: Gebruik van een dynamisch kleurenpalet, geïnspireerd door F1 (bijv. zwart, wit, rood, en metallic tinten).

<br>

### Ons gekozen concept:
De website stelt gebruikers in staat om Formule 1-coureurs met elkaar te vergelijken, hun voorkeuren aan te geven, en ze te matchen met andere fans die vergelijkbare interesses delen. Gebruikers kunnen bijvoorbeeld een specifieke coureur selecteren en zien wie hun favoriete coureur is, maar ook andere fans vinden die dezelfde coureur als favoriet hebben. Bovendien kunnen ze hun meningen delen en discussiepunten op basis van prestaties, historische gegevens en voorspellingen van toekomstige races.

<br>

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

<br>

### Gebruikersonderzoek

_**Interview 1 - Jip 19 jaar oud - De Casual Fan**_

**1.⁠ ⁠Wat spreekt je het meeste aan in een Formule 1-community?**
De gezelligheid en de vibe van andere fans. Het is leuk om met mensen te praten over de laatste race of geruchten.

**2.⁠ ⁠Wat zijn voor jou de belangrijkste functies van een Formule 1-website?**
Nieuws, race-informatie en af en toe wat leuke achtergrondverhalen over de coureurs.

**3.⁠ ⁠Hoe zou je de ideale manier beschrijven om met andere Formule 1-fans te communiceren?**
Gewoon lekker via social media, reacties op posts of via een simpele chat. Het moet makkelijk zijn!

**4.⁠ ⁠Welke specifieke voorkeuren zou je willen instellen in je profiel?**
Misschien gewoon mijn favoriete team en coureur, en de races die ik niet wil missen.

**5.⁠ ⁠Wat vind jij het leukst aan Formule 1?**
Ik volg vooral voor de spanning van de races en de rivaliteit tussen de coureurs.

**6.⁠ ⁠Hoe zie je de interactie met andere gebruikers?**
Meestal gewoon leuke gesprekken, soms wat felle discussies, maar alles is altijd goed bedoeld.

**7.⁠ ⁠Hoe aantrekkelijk zou je het vinden om een Formule 1-quiz te spelen tegen andere fans?**
Zeker leuk! Vooral als het lekker kort en makkelijk is.

**8.⁠ ⁠Zou je het leuk vinden om jouw quiz-resultaten te vergelijken met anderen op een leaderboard?**
Ja, dat zou ik wel tof vinden. Even kijken hoe ik het heb gedaan ten opzichte van andere fans.

<br>

_**Interview 2 - Frank, 60 jaar oud - De Stat nerd**_

**1.⁠ ⁠Wat spreekt je het meeste aan in een Formule 1-community?**
Het feit dat er zo veel technische mensen bijeenkomen over een onderwerp. Er valt veel van elkaar te leren en iedereen is op zoek naar nieuwe kennis.

**2.⁠ ⁠Wat zijn voor jou de belangrijkste functies van een Formule 1-website?**
Statistieken & analyses

**3.⁠ ⁠Hoe zou je de ideale manier beschrijven om met andere Formule 1-fans te communiceren?**
Misschien iets als forum posts of gewoon persoonlijke berichten?

**4.⁠ ⁠Welke specifieke voorkeuren zou je willen instellen in je profiel?**
Waar ik interesse in heb. Van welke teams of coureurs ik graag updates zou willen ontvangen.

**5.⁠ ⁠Wat vind jij het leukst aan Formule 1?**
Dat er zo veel geniale mensen bijeenkomen om met huidige technologie een zo snel mogelijke machine op het circuit te zetten. En natuurlijk dat twintig van de beste coureurs in de wereld deze machines zo snel mogelijk over dat circuit proberen te bewegen.

**6.⁠ ⁠Hoe zie je de interactie met andere gebruikers?**
Die kunnen wel interessant zijn. Ik zie het als mogelijkheden om nieuwe kennis op te doen of om mijn kennis te delen met anderen.

**7.⁠ ⁠Hoe aantrekkelijk zou je het vinden om een Formule 1-quiz te spelen tegen andere fans?**
Dat kan wel leuk zijn. Ik zou niet snel proberen zo veel mogelijk punten op te bouwen om bijvoorbeeld prijzen te winnen. Maar zo nu en dan, om voor de lol even mijn kennis te testen, zou ik zeker een F1 quizje doen. Vooral als die een beetje gepersonaliseerd is.

**8.⁠ ⁠Zou je het leuk vinden om jouw quiz-resultaten te vergelijken met anderen op een leaderboard?**
Daar heb ik persoonlijk niet zo veel interesse in.

<br>

### Persona
**Persona (f1 community)**

<img src="https://github.com/user-attachments/assets/934c1328-e11b-4d16-85ab-db8d6ac1026b" width="500">

<br>

## Schermontwerpen

[Figma link naar al ons werk](https://www.figma.com/design/Bu1jMKT8zMgfg5HB3hnv4W/Tech?node-id=0-1&t=qcWLpRgwiNeM3449-1)

### Schetsen:

<img src="https://github.com/user-attachments/assets/fb453e92-993d-4242-b02b-3f71b1115752" width="200" />
<img src="https://github.com/user-attachments/assets/f0709f20-a79d-40ad-8c78-084fe4185988" width="200" />
<img src="https://github.com/user-attachments/assets/95046e95-1cdb-4a8a-b200-315058c1b2a6" width="200" />
<img src="https://github.com/user-attachments/assets/c17a3ffa-c279-41f9-8169-effd99746912" width="200" />

**lo-fi schermen**

<img src="https://github.com/user-attachments/assets/f268ab07-b449-4497-8c5f-b742d027a97d" width="200" />
<img src="https://github.com/user-attachments/assets/3bc7322b-5ca1-4ca2-b812-82507f07d604" width="200" />
<img src="https://github.com/user-attachments/assets/c2915138-1e8e-45e4-8d32-b3428484252d" width="200" />
<img src="https://github.com/user-attachments/assets/b3864ea0-aed4-4124-8448-52053c187e32" width="200" />
<img src="https://github.com/user-attachments/assets/952952bc-f186-4d93-9c8d-2dc1528eacca" width="200" />
<img src="https://github.com/user-attachments/assets/bb118b30-87e3-46c3-b978-6c388d7dba30" width="200" />

**Visie bord**

<img src="https://github.com/user-attachments/assets/2f684d50-b778-4e4d-9c8f-f43346652777" width="400">

**high-fi versie homepage**

<img src="https://github.com/user-attachments/assets/7788d77a-c142-4715-9736-007c85aa2b27" width="200">

<br>

### Requirements list (a.d.h.v. Job stories):

**Must Have**

* Statistieken en informatie over coureurs & teams
* Raceresultaten & samenvattingen
* Overzichtelijke vergelijkingen

**Should Have**

* Live race-weekend features
* Polls en stemmogelijkheden

**Could Have**

* Analyse van races of hoogtepunten

<br>

### Componenten matching website:
* Account aanmaken -> voorkeuren instellen
* Inloggen
* Vrienden toevoegen
* Data archief 
* Quiz (op basis van voorkeuren / level ?)
* Community posts maken

<br>

### Verdeling componenten per teamlid:
Jaydey & Pien doen vooral frontend en Reuben & Berend doen vooral backend. 

* Jaydey: Vormgeving alles, filteren & sorteren, 1e versie quiz
* Pien: Vormgeving alles, filteren & sorteren, 1e versie quiz

* Reuben: Inloggen, voorkeuren instellen, community posts
* Berend: Inloggen, account aanmaken, data archief

<br>

# fase 3: Prototypen
## Prototype deel 1:
Tijdens dit deel lag de focus op het koppelen van de database en het uitbreiden van de basisfunctionaliteiten.  

### **Interviews & Dataverzameling**  
- Gebruikersinterviews afgenomen om inzicht te krijgen in wensen en behoeften.  
- Feedback verwerkt in het ontwerp.  

### **Database Koppelen & Data Aanvullen**  
- De eerste koppeling met de database gemaakt om data op te halen en op te slaan.  
- Gegevens gecontroleerd en aangevuld voor volledigheid.  

### **Inlogfunctie Implementeren**  
- Gebruikers kunnen zich registreren en inloggen.  
- Authenticatie getest en beveiliging geoptimaliseerd.  

<br>

## Prototype deel 2:
Dit deel stond in het teken van het uitbreiden van de functionaliteiten en het verbeteren van de gebruikerservaring.  

### **Eerste versie Quiz & Website Opmaak**  
- Een database opgezet voor quizvragen en gebruikersscores.  
- De eerste opzet van de quizpagina ontworpen en gestyled.  

### **Archiefpagina Data Ophalen**  
- Data uit de database ophalen en correct weergeven op de archiefpagina.  
- Sorterings- en filtermogelijkheden toegevoegd.  

### **Communitypagina Opzetten**  
- Gebruikers kunnen met elkaar communiceren via een communitysectie.  
- Eerste testversie online gezet en feedback verzameld.

<br>

## Prototype deel 3:
In dit deel zijn profiel gerelateerde functies ontwikkeld en de zoek- en vriendensystemen geïmplementeerd.  

### **Profielfunctie Toevoegen**  
- Gebruikers kunnen hun profiel aanpassen en gegevens opslaan.  
- Profielpagina’s dynamisch gemaakt op basis van database-informatie.  

### **Website Opmaak Verbeteren**  
- Consistente styling toegepast over alle pagina's.  

### **Vriendenpagina Aanmaken**  
- Gebruikers kunnen andere gebruikers toevoegen als vriend.  
- Vriendenlijst en interacties toegevoegd.  

### **Zoekfunctie Implementeren**  
- Zoekbalk toegevoegd om gebruikers en content makkelijker te vinden.  
- Zoekresultaten geoptimaliseerd voor snelheid en nauwkeurigheid.  

<br>

## Prototype deel 4:
Deze fase richtte zich op optimalisaties voor zowel de gebruikerservaring als de duurzaamheid van de website + het maken van de definitieve quiz-functie.  

### **Deifnitieve gepersonaliseerde quiz**
- Vragen en antwoorden met placeholders in de database.
- Deze tonen op webpagina en placeholders vervangen op basis van informatie uit user preferences.
- Vijf vragen in totaal, iedere vraag gebruikt unieke code en logica om realistische mogelijke antwoorden als opties te geven naast de correcte antwoorden.
- Correcte antwoorden worden in een array opgeslagen zodat de user's antwoorden hiermee vergeleken kunnen worden bij het submitten van de quiz.
- Iedere user die de quiz doet krijg het aantal punten toegevoegd aan het bijbehorende account en wordt automatisch toegevoegd aan de leaderboard op de homepagina.

### **Opmaak Website Verbeteren**  
- De visuele stijl verder verfijnd voor een consistente en professionele uitstraling.  
- Kleuren, lettertypen en lay-out aangepast op basis van feedback van eerdere tests.  

### **Archiefpagina Filteren en Sorteren (List.js)** 
- Opnieuw coderen van archiefpagina voor nettere code waar makkelijker mee te werken is. 
- Het toevoegen van **List.js** om items op de archiefpagina beter te filteren en sorteren.  
- Toegevoegde filteropties voor alfabetische volgorde en sortering op andere parameters.  
- Gebruikers kunnen eenvoudiger zoeken en navigeren binnen de archiefpagina.  

### **Lazy Loading voor Duurzaamheid en Betere Gebruikerservaring**  
- **Lazy loading** geïmplementeerd om de prestaties van de website te verbeteren.  
- Pagina’s laden nu sneller, omdat alleen zichtbare content direct wordt geladen.  
- Dit vermindert serverbelasting en verbetert de algemene snelheid van de website.  

### **Afbeeldingen Verkleinen voor Duurzaamheid**  
- Afbeeldingsbestanden geoptimaliseerd zonder verlies van kwaliteit.  
- Gebruik van **webp-formaat** en gecomprimeerde afbeeldingen om de laadtijd te verkorten.  
- Positieve impact op duurzaamheid door minder dataverbruik en energieverbruik.  

<br>

# Fase 4: Evalueren
## Afronding & User Test

### User Test: Website Functionaliteit & Ervaring

**Doel:**  
Testen of de filter- en zoekfunctionaliteit goed werkt en of de opmaak van de website duidelijk is.  

**Deelnemers:**  
2 gebruikers die f1 fan zijn.  

#### Testscenario’s & Vragen  

#### **Filterfunctionaliteit**  
- Kun je een lijst filteren op alfabetische volgorde?  
- Zou je het fijn vinden om meerdere filters tegelijk te gebruiken? (Bijv. filteren op winst én punten)  
- Wat zou je verbeteren aan de filteropties?  

#### **Zoekfunctie**  
- Type de naam van een item in de zoekbalk. Vond je snel wat je zocht?  
- Verwachtte je dat de lijst direct zou filteren terwijl je typt?  
- Zou je een knop "reset filters" handig vinden?  

#### **Opmaak & Gebruiksvriendelijkheid**  
- Hoe duidelijk vind je de opmaak van de website op een schaal van 1-10?  
- Zijn de titels (H1, H2) goed te onderscheiden van de gewone tekst?  
- Wat zou je verbeteren aan de visuele presentatie van de site?  

#### **Navigatie & Snelheid**  
- Was het duidelijk hoe je van pagina naar pagina kon navigeren?  
- Hoe vond je de laadsnelheid van de pagina’s?  
- Waar liep je eventueel tegenaan tijdens het gebruik?  

<br>

### Gebruikerstest 1: Edwin (50 jaar, _Casual F1 Fan_)  

#### **Filterfunctionaliteit**  
- *"Ja, filteren op alfabet werkt."*  
- *"Ja, filters op winst en punten zouden echt een verbetering zijn."*  
- *"Misschien een schuifbalk of checkboxes voor meerdere filters?"*  

#### **Zoekfunctie**  
- *"Zoekfunctie werkt prima, maar had iets sneller kunnen reageren."*  
- *"Ik had verwacht dat de lijst live zou filteren."*  
- *"Een reset-knop zou handig zijn, vooral bij veel filters."*  

#### **Opmaak & Gebruiksvriendelijkheid**  
- *"Ik geef een 8. Alles is vrij strak, maar kan visueel wat spannender."*   
- *"Misschien kleuren of iconen toevoegen bij belangrijke secties?"*  

#### **Navigatie & Snelheid**  
- *"Navigeren is intuïtief, ik kon alles redelijk snel vinden."*  
- *"Snelheid is prima."*  
- *"Misschien breadcrumbs of een vaste navigatiebalk?"*  

<br>

### Gebruikerstest 2: Christiaan (22 jaar, _Advanced F1 fan_)  
#### **Filterfunctionaliteit**
- "Ja, filteren op alfabetische volgorde is handig, maar ik zou ook graag filteren op team of motorleverancier kunnen doen."
- "Ja, meerdere filters tegelijk gebruiken is een must voor mij, vooral filteren op snelheid en positie in het klassement."
- "Een dropdown-menu met meer geavanceerde filters, zoals seizoensgebonden statistieken, zou top zijn."

#### **Zoekfunctie**
- "De zoekfunctie werkt prima, maar ik had liever een soort suggestie- of autocompletefunctie gehad voor snel zoeken."

#### **Opmaak & Gebruiksvriendelijkheid**
- "Ik geef een 9. De site ziet er goed uit, maar ik zou wat meer kleurcontrast willen, vooral voor de statistieken."
- "Het zou fijn zijn om meer iconen of grafieken te zien bij de data, zoals een snelheidsgrafiek of een winst-verlies ratio."

#### **Navigatie & Snelheid**
- "Navigatie is redelijk duidelijk, maar ik zou graag snel naar specifieke seizoenen of coureurs kunnen springen via een snelkoppeling."
- "Misschien is het handig om een overzicht van alle filters bovenaan de pagina te tonen, zodat je snel kunt zien wat je hebt ingesteld."

<br>

### Samenvatting User Tests – F1 Quiz Website
#### 1. Filterfunctionaliteit kan krachtiger en flexibeler

Gebruikers zijn tevreden dat er op alfabet gefilterd kan worden, maar ervaren dit als een basisoptie. Er is duidelijke behoefte aan uitgebreidere - filtering:
- Meerdere filters tegelijk (bijv. winst én punten) worden als essentieel gezien.
- Suggesties zijn o.a. het gebruik van checkboxes, sliders of dropdowns voor combinatiefilters.
- Er is vraag naar filters op extra categorieën, zoals team, motorleverancier of seizoensstatistieken.

#### 2. Zoekfunctie voldoet, maar mist realtime interactie

De zoekfunctie wordt als functioneel beschouwd, maar gebruikers verwachtten een dynamischer gedrag:
- Live filtering tijdens het typen wordt als vanzelfsprekend ervaren door jongere gebruikers.
- Suggestie: voeg autocomplete of slimme suggesties toe om sneller resultaten te tonen.
- Een "Reset filters"-knop wordt als zeer wenselijk genoemd, vooral bij complexe filterinstellingen.

#### 3. Opmaak is duidelijk, maar visueel nog te verbeteren

De algemene indruk van de website is positief qua structuur, maar er zijn visuele verbeterpunten:
- De opmaak scoort gemiddeld een 8-9, maar mist soms visuele hiërarchie.
- Gebruikers stellen meer kleurcontrast, iconen of grafische weergaven (zoals statistiek-grafieken) voor om data aantrekkelijker te presenteren.

#### 4. Navigatie is intuïtief, snelheid is goed

De basisnavigatie van de site wordt als logisch ervaren:
- Navigeren tussen pagina’s gaat soepel; gebruikers vinden snel wat ze zoeken.
- Laadtijden zijn prima, al treedt bij veel filtergebruik soms lichte vertraging op.

#### Extra wensen zijn onder andere:
- Breadcrumbs of een vaste navigatiebalk
- Snelle toegang tot specifieke coureurs of seizoenen
- Overzicht van actieve filters bovenaan de pagina voor duidelijkheid

<br>

### Feedback van klasgenoten 

* Origineel concept en idee van de matching website 
* Goed dat er veel verschillende functies uitgewerkt

<br>

### Toekomstige uitbreiding (bij meer tijd)

1. Met zelf toegevoegde data extra profiel, archief, & community pagina filters en functies toevoegen 
2. Hoe wij het maken van de gepersonaliseerde vragen nu aangepakt hebben is goed voor het kleine aantal vragen dat we hebben. Als we de quiz verder uit hadden willen breiden met veel meer diversiteit in de vragen, hadden we dit zeer waarschijnlijk op een andere manier moeten doen. Hoe we het nu gedaan hebben, met unieke logica en code voor iedere vraag en de bijbehorende antwoorden, is niet echt realistisch op een grotere schaal.

