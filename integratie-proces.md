Het is maart. Een vaag zonnetje schijnt en de wind waait nog guur op het verder verlaten industrieterrein. Maar het is zover. Robèrt van Beckhoven, Neerlands meesterbakker neemt de schaar en knipt het lint door. De fabriek is geopend. Ja, nog niet alle productielijnen zijn af, maar zullen de eerste mensen Annekes appeltaart eten. Robert roemt de kwaliteit van de recepten en hoopt dat heel holland niet bakt, maar kennis gaat maken met de taarten van Anneke.

# De productielijn

Een bakkerij kent verassend weinig mensen in de productielijn. Grote balen met ingredienten als meel gaan in in grote order waarna een lange oven de broden of taarten bakt. Deze worden automatisch verpakt. Hoe meer variatie en maatwerk, hoe meer mensen er bij komen te kijken. Bij de productielijn van data integraties is er vaak veel maatwerk, waardoor er weer verrassend veel mensen aan werken. Toch met goede standaarden en richtlijnen, kan er aardig gericht worden om een productielijnen waar bij nieuwe en gewijzigde integraties mogelijk zijn.

Traditioneel staan er een aantal rollen aan de productielijn van een integratie. De meest bekende zijn:

* Analist
* Ontwikkelaar
* Tester
* Beheerder

## Analist

De analist vormt de brugfunctie tussen de business en technologie. Het spreekt vaak eerst over functionaliteit, business processen en de betrokken applicaties. De volgende stap is het proces op te delen in één of meerdere integraties. Per integratie is er een ontwerp, maar daarin meestal de applicaties en integratie service onderverdeeld in een diagram met swimlanes. Soms wordt er officiële notatie voor gebruikt, zoals BPMN, maar dit is niet striks noodzakelijk. Een integratie heeft een bron van de data en een destination. Daartussen zitten de verschillende verwerkingsstappen.

Vaak moeten de verschillende stappen op detailniveau worden uitgewerkt. Dit komt, omdat zaken op functioneel vaak beschreven in de vorm van "wat". Een high-level resultaat. Om het te bouwen moet het precies. Functioneel wil ik een taart met appels, maar om het recept (het ontwerp) daadwerkelijk moet ik precies weten welke appels en hoeveel gram nodig is en in hoe grote stukken ze gesneden worden. Bij software luistert het eigenlijk nog nauwer.

Stel de analist geeft aan orders van het type 6 moet gerouteerd worden naar applicatie B. Wat is dan precies het veld waarop gerouteerd worden? Misschien zijn er meerdere kandidaten. Naast routering en filterts, staat in het design met name veel over de connecties en de mapping van de formaten. Bij mapping gaat het dat veld X bij het ontvanged systeem veld Y heet. Goede voorbeelden zijn ook belangrijk om te beginnen

Vaak wordt het ontwerp nog doorgenomen met architecten en developers. Is dit werkelijk wat we willen? Is het technisch uitvoerbaar? Bij sommige organisatie wordt een "Definition of Ready" gebruikt, waarbij het ontwerp compleet geacht wordt om te bouwen.


## Ontwikkelaars

Integratie ontwikkelaars zijn meestal geen diehard programmeurs, maar eerder duizendpoten. Zij moeten de principes van het ontwerp begrijpen en zich aanpassen aan de standaarden van de organisatie en technologiën van de applicaties. Een programmeur bevindt zich vaak in één domein, bijvoorbeeld .Net of Java. Bij integratie verschillen de technologiëen, zoals databases, API's en talen. Zo kan een .Net webservice heel anders zijn opgebouwd als één in Java. Met behulp van integratie frameworks, tools en code wordt een integratie gebouwd. Soms kan dit binnen één integratiefunctie, bijvoorbeeld een API Management. Vaak zijn er meerdere tools tegelijk nodig.

Het ontwikkelproces loopt meestal lokaal, waarbij de ontwikkelaar stap voor stap de integratie bouwt (programmeren of configuren) en test. Uiteindelijk als de stappen samen een service vormen wordt vaak nog unit test gebouwd. Dit proces met behulp van version control als SVN of GIT verschilt niet heel van applicatieontwikkeling, maar de integratie ontwikkelaar zal vaker op tooling op iets hoger niveau terug grijpen.


## Tester

Een tester kijkt niet slechts of er volgens ontwerp is gebouwd, maar kijkt vooral ook naar de verschillende wegen die data kan doorlopen. Is het bericht wel of niet door de filter gegaan. Er zijn vaak veel scenario's mogelijk. Leidend is of de data output overeenkomt met de verwacht output. Daarbij kan gekeken worden naar specifieke integratie services, maar over het algemeen kijken de testers naar het businessprocess. Dus de analist gaat van het business process naar de technische integratie, de ontwikkelaar bouwt deze, terwijl de tester weer terug keert naar het business process.

## Beheerder

Het domein van de beheerder is de productieomgeving. De rol van integratiebeheerder ligt dicht bij die van applicatiebeheerder. Draait het integratieplatform goed en de integraties er boven op. Als eerste is de beheerder de gatekeeper. Is de integratie correct gebouwd, getest en gedocumenteerd. Vervolgens is de beheerder verantwoordelijk voor de deployments van integraties. Correcties bij incidenten, inclusief foutafhandeling. Alles om de continuïteit te bewaken

Op beheervlak is de afgelopen jaren zeer veel gebeurd. Belangrijkste ontwikkeling:

* CI/CD: Geautomatiseerd, continu en voorspelbaar in productnemen van programmatuur.
* Log management: Automatisch inlezen van logs in een search engine (Elastic, Solr, Splunk etc)
* Monitoring: monitoren van servers, tools en integraties

De kern van een moderne beheerder is data-driven te werk te gaan, zodat altijd duidelijk is wat er aan de hand is en de data kan worden gebruikt als stuurinformatie voor verbeteringen.


# Processen

De belangrijkste processen van integratie:

* Incident proces
* Problem proces
* Change proces
* Release proces
* Continuous Improvement proces
* Application lifecycle management proces

Incident/Problem/Change proces zijn niet anders voor integratie als voor andere software. Incident herstelt verstoringen, problem lost structurele fouten/verstoringen op en change begeleid wijzigingen. Het releaseproces beschrijven we wat uitgebreider.

## Releaseproces

In het begin was het nog makkelijk. Anneke bakte gewoon de taart en gaf die aan een gelukkig persoon. Piece of cake. Bij grote aantallen dien je leveranciers, medewerkers en klanten op elkaar af te stemmen. Ze moeten goed inzicht hebben in welke fase wat gebeurd. Zomaar aan de slag te gaan is een recept voor mislukking. 

Bedrijven hebben vaak een groot applicatielandschap, waar overal in projecten en scrums gewerkt wordt. De interfaces (bijvoorbeeld API's) worden voortdurend aangepast. Een goed versiebeheer en releaseproces is daarom van cruciaal belang om niet alles in de soep te laten lopen.

Het releaseproces zorgt er voor dat de code door alle verschillende fases gaat, dat in elke fase precies weet wie welke code heeft gemaakt en uitgerold.

### OTAP

Rechtstreeks in productie interfaces aanpassen is iets wat in elk bedrijf gebeurd. Hoe groter en complexer de omgeving, hoe meer de behoefte is gefaseerd en stapsgewijs te werk te gaan. Meestal wordt er gestart met een aparte ontwikkelomgeving. Zodra er ketentesten plaatsen vinden dan wordt er vaak een aparte testomgeving en voor gebruikerstesten een acceptatieomgeving. Laatste is meestal gelijk aan productie.

De gangbare acroniem is hier OTAP straat (Ontwikkel, Test, Acceptatie, Productie) of in het Engels [DTAP](https://en.wikipedia.org/wiki/Development,_testing,_acceptance_and_production)(Development, Test, Acceptance, Production). Hoeveel omgevingen je nodig is vaak afhankelijk van bedrijfsgrootte. Een klein bedrijf heeft wellicht voldoen aan een OP of een OTP straat. Grotere bedrijven voegen soms nog een preproductie, een uitwijk of een opleidingsomgeving toe. 

Een goed ingerichte OTAP-straat is het halve werk. Het voorkomt issues in productie, daar waar klanten, medewerkers of beheer direct last van hebben. Het voorkomt daar veel ergernissen en kosten. Toch is een goed ingerichte OTAP-straat vanuit integratie-perspectief lastig. Vaak zie je dat er bij aangesloten applicaties verschillen bestaan. Zo heeft de ene applicatie wel een acceptatieomgeving en de andere niet. Of is de rol verschillend. In dit geval zijn ketentesten lastig op te zetten.

### Versiebeheer

Versiebeheer of versioning houdt alle wijzigingen van alle code (tekstbestanden) bij. Er zijn hier twee smaken te vinden, namelijk centraal of decentraal. Bij centraal wordt de code centraal opgeslagen code wordt geupload/gedownload van een naar de server. Bekendste voorbeeld is [Subversion](https://subversion.apache.org/) (SVN). Bij decentrale versiebeheer heeft ieder een volledige kopie van de code en is er dus geen centrale server nodig. Bekendste voorbeeld is [GIT](https://git-scm.com/).

Over het algemeen verschilt het versiebeheer bij integratie niet zozeer van gewone applicatieontwikkeling. Wel zie je dat applicatieontwikkeling vaak een applicatie in één project is ondergebracht, terwijl bij interfaces vaak meerdere projecten (tientallen) worden gebruikt.

### Releases

De code moet uiteindelijk samengesteld worden, zodat ze kunnen worden uitgerold op een OTAP omgeving. Bij applicatieontwikkeling wordt dan broncode omgezet naar binaire code. Vaak is dit voor integratie tools of platforms niet nodig, omdat ze al op een hoger niveau opereren. Een samenstelling van de tekstbestanden is dan vaak genoeg.

### Tailoring

Een issue dat met name voor de connectiviteit speelt is dat sommige parameters verschillen per omgeving. Op test zullen de berichten bijvoorbeeld naar een andere URL worden gestuurd dan op productie. Uiteraard mag dit niet omgedraaid worden. Om voor de juiste omgeving de juiste parameters te kiezen wordt gebruik gemaakt van tailoring. De broncode wordt tailor-made gemaakt voor een specifieke omgeving in de OTAP-straat. 

### Deployment

Dit bevat de daadwerkelijk installatie van de release op een specifieke omgeving in de OTAP-straat. De bouw van het installatie bestand en de uitrol is meestal op basis van een (build)script.

### Build programming languages

De taken in releaseproces zoals versiebeheer, releases, tailoren en deployen horen bij elkaar. Tegenwoordig zijn er meerdere Domain-Specifieke programmeertalen ([DSL](https://en.wikipedia.org/wiki/Domain-specific_language)) die zich op deze taken richten. Meest gangbare zijn [Ant](https://ant.apache.org/), [Maven](https://maven.apache.org/) en [Gradle](https://gradle.org/).

### Communicatie

Een onderdeel van het releaseproces is het aankondigen, toetsen en publiceren van releases. Het aankondigen geeft aan dat wanneer de release plaats vind en welke systemen er worden geraakt. Het toetsen gebeurt meestal door specialisten in bijvoorbeeld een Change Management/Advisory Board om de impact te bepalen en de afstemming met andere wijzigingen. Het publiceren geeft meestal aan dat de wijziging actief is en link naar de documentatie.


# Nieuwe productielijnen