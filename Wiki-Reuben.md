# Welkom bij Reuben's wiki verslag
## Hier zijn alle ontwikkelingen in mijn proces van project Tech te vinden.

### Week 1
Week 1 ging mij aardig soepel af, het was dan ook vooral herhaling van javascript waar ik bij inleiding Programmeren al aardig goed in was. Ook kregen we wat herhaling van hoe Github werkt en een kleine inleiding over hoe je samen kan werken op Github. Het ging niet allemaal gelijk soepel maar na een paar oefeningen kwam ik er wel.

### Week 2
In week 2 introduceerde de docenten ons aan Node.js en .ejs, dit was wel even wat anders dan simpelweg javascript herhalen. Het installeren ging niet volledig soepel maar na een beetje trial and error lukte het al wel om het te laten werken. Ik begon ook na te denken over of ik frontend of backend zou doen en de backend trok me toch al aardig wat meer. Dit is grotendeels omdat het nieuw is en ik mezelf graag wil uitdagen op technisch gebied. Het klikte niet allemaal gelijk met alle nieuwe theorie over de webserver en de backend etc maar langzamerhand begon ik wel elk onderdeel steeds beter te begrijpen.


### Week 3
Week 3 begonnen we te werken met MongoDB, ik merkte al aardig snel dat dit in de eindopdracht misschien mijn taak zou worden dus ben ik er meteen mee aan de slag gegaan. Ik heb een database opgezet en heb er gelijk geprobeerd een dataset in te zetten. Na een beetje priegelen is dat mij gelukt. De volgende stap was om de database te connecten met onze server, dit was aardig simple met de connection string die mongoDB automatisch aanmaakt. We hebben er ook voor gezorgd dat deze string uit de .env komt en niet rechtstreeks uit de server.js zodat deze niet op github komt. Na deze week is de setup helemaal compleet, nu kunnen we beginnen met het coderen van de website.


### Week 4
In week 4 ben ik aan de slag gegaan met het coderen van de login, account creation en account preferences. De login en registratie gingen aardig soepel, het lukte al snel om informatie van de login en registratie form te sturen naar de database. Ook is het gelukt om te checken of de gebruikersnaam en email al in gebruik zijn of niet. Een klein dilemma waar ik tegenaan liep was het opslaan van de data in de database, zo heb ik een Users collectie aangemaakt maar ik wist niet of ik ook de account preferences daarin wilde opslaan of het in een andere wilde opslaan. Uiteindelijk heb ik ervoor gekozen om het allemaal in de users collectie op te slaan omdat het makkelijker was dan het moeten linken van 2 collecties.

Na het zorgen dat het inloggen lukte en deze werkte zoals het hoorde ben ik aan de slag gegaan met user sessions. Zo wilde ik ervoor zorgen dat bepaalde acties niet uitgevoerd konden worden wanneer de gebruiker niet ingelogd was. Dit lukte mij ook al snel waardoor het coderen van de gebruikers accounts voor nu compleet was. 


### Week 5
In week 5 ben ik aan de slag gegaan met de 'Community' pagina. Deze pagina is de plek waar gebruikers met elkaar kunnen praten over Formule 1 en andere topics. Hierbij begon ik met het formulier aanmaken voor het aanmaken van een post. Het moeilijke gedeelte hieraan was het linken van de posts aan de gebruikers. Ik wist namelijk niet precies hoe ik de twee goed kon linken, ik dacht aan de objectID gebruiken maar bedacht me dat gebruikersnamen op deze website uniek zijn. Dit betekende dat ik gewoon de gebruikersnaam kon opslaan uit de session token en deze kon gebruiken om de Posts collectie te linken met de Users collectie. 

Na het zorgen voor dat het mogelijk was om posts aan te maken ben ik aan de slag gegaan met de community pagina in elkaar zetten. Dit was nieuw gebied voor me omdat ik nu iets uit de database moest halen ipv het up te loaden naar de database. Gelukkig had Berend al een stukje gewerkt aan de Archive pagina waardoor hij mij kon uitleggen hoe ik data kan ophalen uit de database. Dus is het uiteindelijk gelukt om een overzicht te maken van de posts op de community pagina. 
Vervolgens ben ik alvast mijn gemaakte paginas gaan vormgeven omdat ik even een pauze wilde van al het backenden.

### Week 6
In week 6 ben ik mijn gemaakte functies gaan uitbreiden en ben ik begonnen aan het maken van het vrienden/volg systeem. Ik begon de week met het coderen van het opslaan van afbeeldingen zodat deze in forum posts weergegeven konden worden. Hiervoor moest ik me even inlezen over multer, dit was een nieuwe module die we nodig hadden. Het moeilijkste hieraan was ervoor zorgen dat de afbeeldingen op de juiste manier opgeslagen werden. Omdat onze website niet op grote schaal gebruikt gaat worden kon ik de images voor nu opslaan in een uploads folder die draait op onze server ipv de database. De fotos worden nu dus uit de form gehaald en er wordt een path naar de images gezet in de database bij de post. Om deze op te halen hoef ik vervolgens alleen maar de path naar de afbeelding op te halen en deze vorm geven in het .ejs bestand. Na het coderen van de forum posts images heb ik ook profielfotos geimplementeerd.

De volgende stap voor mij was het coderen van het vriendensysteem, hier heb ik eerst aardig wat onderzoek moeten doen omdat dit toch wel een van de meer ingewikkelde functies is. Als ik een vriendensysteem wil coderen moet er namelijk een friend request systeem komen. Dit betekent dat er opgeslagen moet worden wanneer de gebruiker een request stuurt naar een andere gebruiker en dan moet er ook opgeslagen zijn of deze al geaccepteerd is of niet. Na wat overwegingen en overleg hebben we besloten dat het beter/makkelijker was om een volgsysteem te maken waar je elkaar kan volgen. Op deze manier kan ik in de Users collectie in de database gewoon opslaan welke gebruikers deze gebruiker volgt en door wordt gevolgd. Dit systeem is nog niet af maar er wordt volgende week aan doorgewerkt.

### Week 7
In week 7 heb ik het volgsysteem helemaal afgemaakt, het was uiteindelijk niet heel ingewikkeld maar ik moest gebruik maken van datasets die ik nog niet gebruikt had. Dus heb ik chatGPT om wat hulp gevraagd waarna ik begrijp hoe datasets werken. Datasets werken namelijk door in dit geval de gebruikersnaam van de 'target user' op te slaan en door te sturen naar de backend waar deze wordt gebruikt om de volgers en volgenden bij te houden.
![Screenshot 2025-04-05 at 14 51 04](https://github.com/user-attachments/assets/7406d671-6e96-4ea8-8595-66efca5265d8)
![Screenshot 2025-04-05 at 14 51 42](https://github.com/user-attachments/assets/7c7c45a1-9f88-4865-a08f-c35278a021f5)
