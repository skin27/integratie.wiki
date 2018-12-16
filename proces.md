Niet alleen Safwan vindt de taarten van Anneke erg lekker. Ook buurman Frans en de oude meneer Roos lusten ze graag. Hier zit een business in vindt Anneke. Ze trekt de stoute schoenen en begint een bakkerij. Uiteraard is er van alles nodig: een pand met werkruimte, spatels en pannen, ingrediënten enzovoorts. 

Maar Anneke komt er als snel achter dat dit andere koek is. Er moet een assortiment vast worden gesteld. Er moeten grotere hoeveelheden op tijd klaar zijn. De hulp die ze heeft ingehuurd moeten worden instrueert. Ze besluit om eens planmatig te werk te gaan en een aantal processen op te stellen om vaste kwaliteit voor haar bestaande fans en nieuwe klanten te halen. Zo ontstaat er een succesvolle bakkerij met een professionele werkwijze.

De processen voor data integratie hebben dezelfde functie. Je kunt een middleware software kopen, maar dit garandeert nog niet dat het werkt. De processen die hier bij betrokken zijn gangbare processen in IT, zoals:

* Incident proces
* Problem proces
* Change proces
* Release proces
* Continuous Improvement proces
* Application lifecycle management proces

Bij integratie is alleen van belang met het volgende rekening te houden:

* Data of databerichten centraal staan en niet applicaties.
* Er minstens 2 partijen betrokken zijn.

# Fases

Het integratie kent proces kent grofweg drie fases, maar daarin telkens dezelfde stappen die doorlopen worden.

## Implementatiefase

De implementatiefase kenmerkt zich door introductie, vervanging of vernieuwing van het integratieplatform. Integratieplatformen ondersteunen meestal meerdere architectuurstijlen. De eerste stap is vaak te bepalen welke architectuurstijl je kiest. Vaak zie je later dat er meerdere door elkaar lopen, maar dat zou zeker niet het uitgangspunt moeten te zijn. Uiteraard is dit een requirement die aanbod komt bij de aanschaf bij het integratieplatform.

De tweede stap is inrichting van het platform. Bij cloud (iPaas) is deze stap al gedaan, maar bij on premisse zal het systeem geïnstalleerd en geconfigureerd moeten worden. In deze stap ben je nog niet met de daadwerkelijke integratie bezig, maar met de fundamenten om data interfaces te draaien. Je kan het vergelijken met een metrotunnel. Eerst moet de tunnel er zelf komen. De tunnel moet geboord worden en de wanden moeten gestut worden. 

In de volgende fase ga je de daadwerkelijke rails leggen waar de metro over gaat rijden. In deze fase gaat het om de data die je over het platform laten lopen. Als je de data berichten heb vastgesteld die bij de implementatie van belang zijn, ga je ontwerp per data bericht maken. Elk data bericht is een aparte metrolijn. Elk station zou je als een aparte stap kunnen beschouwen die kunnen technische stap of een functionele stap zijn. Als alle stappen en wat in de stappen gebeurd compleet zijn dan is het ontwerp van de data interface af.

Het hangt er een beetje van de werkwijze af, maar je alle data interfaces van te voren ontwerpen. Meestal wordt tegenwoordig een meer agile benadering gekozen, waarbij eerst een eenvoudig interface wordt opgezet, het ontwerp wordt aangepast en er dan weer een schakel aan toegevoegd. 

Je komt nu in de bouwfase. Hoe te bouwen is sterk afhankelijk van het integratieplatform. Het ene platform levert sleur-en-pleur grafische tools, andere gaan van programmeren uit. Zodra gebouwd is zal in de testfase eerst gekeken worden of berichten van A naar B komen. Dit noemen we unit of technische testen. Vervolgens zal end-to-end ketentesten gedaan worden, waarbij gekeken wordt of de data gebruikt kan worden als informatie door de business. In sommige gevallen is er nog acceptatiefase door de eindgebruikers. De laatste fase is die van in productiename. Alle stappen van de OTAP-straat zijn doorlopen.

## Uitbreidingsfase

In de uitbreidingsfase wordt op de bestaande platform verder gebouwd. Een extra aftakking naar een andere wijk en nieuw metrostation enzovoorts. Zolang het applicatielandschap evalueert, evalueert het integratie platform mee. Dit kunnen nieuwe applicatie of data berichten zijn. Bij elke uitbreiding zullen dezelfde stappen worden doorlopen. Dus ook bij een aanpassing aan een bestaande interface wordt er ontworpen, gebouwd, getest, geaccepteerd en in productie genomen.

## Uitfaseringsfase

De laatste fase is als het integratieplatform niet meer gebruikt wordt. Het kan zijn dat er nieuwe integratiecomponenten worden ingezet, een nieuwe architectuurstijl of een ander platform. Vaak zie dat er per databericht over wordt geschakeld.

# Checklist voor aanvraag van een data interface

## Producer

* Zijn er één of meerdere systemen die bron van data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de bron (naam, email, telefoonnr)?
* Waar komt de data vandaan?
** Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)
** Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?

## Consumer

* Zijn er één of meerdere systemen die doelvan data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de deol (naam, email, telefoonnr)?
* Waar komt de data vandaan?
** Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)
** Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?

[next](https://github.com/skin27/integratie/wiki/ontwikkelingen)
