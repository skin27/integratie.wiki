Niet alleen Safwan vindt de taarten van Anneke erg lekker. Ook buurman Frans en de oude meneer Roos lusten ze graag. "Hier zit business in", denkt Anneke. Ze trekt de stoute schoenen aan en begint een eigen banketbakkerij: The Bakery Group. 

Uiteraard is er nog van alles nodig. Aanmelden bij de kamer van koophandel. Een pand met werkruimte, spatels en pannen, ingrediënten enzovoorts. Anneke komt er als snel achter dat dit andere koek is. Er moet een assortiment vast worden gesteld. Er moeten grotere hoeveelheden op tijd klaar zijn. De hulp die ze heeft ingehuurd moet worden instrueert. 

Ze besluit om eens planmatig te werk te gaan en een aantal processen op te stellen om de vaste kwaliteit voor haar bestaande fans te kunnen bieden. Ook wil ze nieuwe klanten trekken. Kortom het inrichten van de banketbakkerij en het vaststellen van de processen. Langzaamaan ontstaat er een succesvolle bakkerij met een professionele werkwijze.  

Grote data integratie projecten hebben dezelfde voorwaarden om succesvol te zijn. Hiervoor zijn requirements, faseringen, processen en architectuur van belang. Je kunt namelijk integratie software kopen, maar dit garandeert nog niet dat het voldoet aan de eisen en wensen van de klant. Als deze zaken niet op orde zijn, eerder het tegenovergestelde...

# Requirements

Onder requirements verstaan we het in kaart brengen van de eisen en wensen van de klant. Bij integratie onderscheidt men meestal tussen de implementatie van integratie software en data interfaces gebouwd bovenop deze software. Belangrijk is de verwachtingen van de klant helder krijgen. Handig is het om met checklist te werken. Hierdoor wordt niet alleen niets vergeten, maar geeft het ook inzicht in de complexiteit.

## Voorbeeld Checklist implementatie

_Huidige situatie:_

* Welke informatiestromen zijn er nu tussen de verschillende systemen (diagram?)
  * Is er een diagram van de infrastructuur en netwerk?
  * Welke aanbevelingen zijn er met betrekking tot het netwerk / infrastructuur?
  * Welke informatiestromen zijn gewenst (bijvoorbeeld masterdata / studenten registratie)?
  * Is er documentatie beschikbaar?
  * Welke software wordt er nu gebruikt.
* Architectuur richtlijnen
  * Stijl (EAI/SOA/Microservices)
  * Push/pull
  * Batch/Scheduled of Event-Driven/Real-time
  * Synchrone of asynchrone communicatie
  * Standaard van gebruikte protocollen 
  * Standaard voor gebruikte data formaat
  * Canoniek datamodel
* Bedrijfsprocessen
  * Welke processen zijn er?
  * Hoe zijn / kunnen deze worden geautomatiseerd?
  * Welke inzichten zijn gewenst met betrekking tot tracking / tracing?
* Integratie omgeving
  * Koppelingen
  * Analyse van het aantal / complexiteit
  * Type transformaties
  * Technische implementatie en verbeteringen (eventueel introductie van een Canonical formaat)
  * Toekomstige koppelingen
* Technische Kennis
  * Welke kennis is aanwezig?
  * Welke kennis is gewenst?
  * Hoe ziet de invulling van begeleiding er uit
  * Voorstel voor kennis verbetering

_Nieuwe situatie:_

* Wat is je rol/verantwoordelijkheid van het systeem (wat versta je onder integratie)?
  * Hoe moet deze data worden beveiligd of worden geautoriseerd?
  * Hoe wordt er met beveiliging omgegaan?
  * Welke security mogelijkheden biedt het systeem?
  * Hoe gevoelig is het systeem?
  * Hoe kan worden omgegaan met autorisaties en wijzigingen hierop?
  * Kan er een vorm van single-sign on worden gebruikt?
* Is het wenselijk een BI / Datawarehouse systeem te hebben, hoe moet dit worden ontsloten
* Wat zijn de aantal berichten nu en toekomst
* Welke hardware/Cloud?
* Wat zijn de specificaties van het systeem?
   * Hardware
   * Software
   * OTAP
   * Availability
* Performance eisen (real time/near real time)
   * Exception handling / logging
   * Monitoring / beheer
   * Testing
   * Continuous Delivery (Release/Deployment)

* Wat is de gewenste situatie/roadmap voor de implementatie?
* Wat is het verwacht eindproduct vanuit de business/klant?
 

## Checklist data interface

Bij integratie is alleen van belang met het volgende rekening te houden:

* Data of databerichten centraal staan en niet applicaties.
* Er minstens 2 partijen betrokken zijn.

Om een data interface goed te implementeren is vaak handig een checklist te gebruik voor de versturende (producer) en ontvangende (consumer) van de data

_Producer_

* Zijn er één of meerdere systemen die bron van data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de bron (naam, email, telefoonnummer)?
* Waar komt de data vandaan?
   * Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)?
   * Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?

_Consumer_

* Zijn er één of meerdere systemen die doel van data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de doel (naam, email, telefoonnummer)?
* Waar komt de data vandaan/gaat het naartoe?
   * Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)
   * Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?

# Design

Op basis van de requirement vanuit de checklist kan er een ontwerp van de data interface gemaakt worden. Een goed design volgt een aantal vaste elementen, zodat het ontwerp tegelijkertijd de documentatie vormt. In basis staat hier een bericht centraal.

1. Bericht: Functionele beschrijving van het bericht
2. Producer: Beschrijving van de producers en protocollen die zij gebruiken. Connectiviteit van één of meerdere bronapplicatie.
3. Proces: De processtappen voor de verwerking van het bericht. Daarnaast ook wel software modules/containers/groepen de verwerking doorvoeren.
4. Consumer: Beschrijving van de doelapplicaties (consumers) en de protocollen die ze gebruiken.

Sommige gebruik tekst of een spreadsheet, andere gebruiken diagrammen voor het ontwerp.

# Fases

Een integratie omgeving opbouwen gaat grofweg in drie fases. Daarin worden telkens dezelfde stappen doorlopen.

## Implementatiefase

De implementatiefase kenmerkt zich door introductie, vervanging of vernieuwing van het integratieplatform. Integratieplatformen ondersteunen meestal meerdere architectuurstijlen. De eerste stap is vaak te bepalen welke architectuurstijl je kiest. Vaak zie je later dat er meerdere door elkaar lopen, maar dat zou zeker niet het uitgangspunt moeten te zijn. Uiteraard is dit een requirement die aanbod komt bij de aanschaf bij het integratieplatform.

De tweede stap is inrichting van het platform. Bij cloud (iPaas) is deze stap al gedaan, maar bij on premisse zal het systeem geïnstalleerd en geconfigureerd moeten worden. In deze stap ben je nog niet met de daadwerkelijke integratie bezig, maar met de fundamenten om data interfaces te draaien. Je kan het vergelijken met een metrotunnel. Eerst moet de tunnel er zelf komen. De tunnel moet geboord worden en de wanden moeten gestut worden. 

In de volgende fase ga je de daadwerkelijke rails leggen waar de metro over gaat rijden. In deze fase gaat het om de data die je over het platform laten lopen. Als je de data berichten heb vastgesteld die bij de implementatie van belang zijn, ga je ontwerp per data bericht maken. Elk data bericht is een aparte metrolijn. Elk station zou je als een aparte stap kunnen beschouwen die kunnen technische stap of een functionele stap zijn. Als alle stappen en wat in de stappen gebeurd compleet zijn dan is het ontwerp van de data interface af.

Het hangt er een beetje van de werkwijze af, maar je kan het ontwerp van alle data interfaces van te voren vastleggen. Meestal wordt tegenwoordig een meer agile benadering gekozen, waarbij eerst een eenvoudig interface wordt opgezet, het ontwerp wordt aangepast en er steeds weer een schakel aan toe wordt gevoegd. 

Je komt nu in de bouwfase. Hoe te bouwen is sterk afhankelijk van het integratieplatform. Het ene platform levert grafische tools, andere gaan van programmeren uit. Zodra het platform opgebouwd is zal in de testfase eerst gekeken worden of berichten van A naar B komen. Dit noemen we unit of technische testen. Vervolgens zal end-to-end ketentesten gedaan worden, waarbij gekeken wordt of de data gebruikt kan worden als informatie door de business. In sommige gevallen is er nog acceptatiefase door de eindgebruikers. De laatste fase is die van in productiename. Alle stappen van de OTAP-straat zijn doorlopen.

## Uitbreidingsfase

De uitbreidingsfase bouwt de interfaces op het platform verder uit. Net als een extra aftakking naar een andere wijk of een nieuw metrostation, komt er een aftakking naar een nieuw aangeschaft systeem. Zolang het applicatielandschap evalueert, evalueert het integratie platform mee. Dit kunnen nieuwe applicaties of data berichten zijn. 

Bij elke uitbreiding zullen dezelfde stappen worden doorlopen. Dus ook bij een aanpassing aan een bestaande interface wordt er ontworpen, gebouwd, getest, geaccepteerd en in productie genomen. En net als in metrosysteem, vormen aanpassingen in een productieomgeving meer voorzichtigheid. Vaak ligt een metrosysteem in de nacht nog stil, maar integratiesysteem verwerken doorgaans 24/7 data.

## Uitfaseringsfase

De laatste fase is als het integratieplatform niet meer gebruikt wordt. Het kan zijn dat er nieuwe integratiecomponenten worden ingezet, een nieuwe architectuurstijl of een ander platform. Vaak zie dat er per databericht over wordt geschakeld.

# Processen

De belangrijkste processen van integratie::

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


# Architectuur

"The world is (more and more) connected." is een uitdrukking die tegenwoordig vaak voorbij komt. De vraag "hoe deze wereld verbonden is", is een architectuur vraag. Ook de vraag "hoe met steeds meer verbindingen om te gaan", is een vraag van architectuur.

Voordat we overgaan op de verschillende architectuuroplossingen gaan we eerst terug in de tijd. Gegevensoverdracht heeft al vroeg in de ontwikkeling van computers plaatsgevonden. Al in het begin van de jaren 60 onderzochten wetenschappers manier om computers met elkaar te laten communiceren. Het meest in het oogspringende project was [ARPANET](https://en.wikipedia.org/wiki/ARPANET), waar het internet met email (1971) en FTP (1973) uit zijn voortgekomen. De ontwikkelingen richtten zich echter nog erg op netwerken. Andere ontwikkelingen waren opkomst besturingssystemen (Unix, DoS, OS400), databases (Oracle) en programmeertalen.


## Monolithisch

De technologieën die in de jaren 60/70 ontwikkelt werden, vormden de basis voor het bouwen van mainframe applicaties. Veelal worden hier een monolithische architectuur gebruikt. Dat wil zeggen dat alle functionaliteit in één geheel wordt geïmplementeerd. Dit kon ook vaak niet anders. Er waren nog geen standaardapplicaties beschikbaar, dus bedrijven bouwden alles in een grote mainframeapplicatie. Data werd vaak via een command line user interface dan wel via data import/export voor zien. 

In de jaren negentig begonnen op bepaalde gebieden standaardapplicaties te ontstaan. Zo kochten bedrijven steeds meer externe applicaties. Niet alleen meer applicaties, maar ook meerdere protocollen en programmeertalen doken op. Met behulp van database links, scripting en adapters werden de meeste applicaties rechtstreeks aan elkaar gekoppeld. Deze vormden een brug tussen de applicaties.

Monolithische architectuur wil zoveel dat zoveel mogelijk componenten bij elkaar worden geplaatst. Zolang er één code base is dit een uniforme wijze om je functionaliteit te bundelen. Zoals in het voorbeeld zie je dat het als snel meerdere monolithische applicaties zijn die data via direct koppelingen met elkaar uitwisselen.


## EAI

Met steeds meer applicaties ontstaat er een applicatielandschap. Voor organisaties is het van belang dat de verschillende applicaties in het landschap als één geheel werken. Hierin zie je een belangrijke stap naar data integratie. Data die niet door rechtstreekse bruggen, maar door transport en infrastructurele componenten met elkaar wordt verbonden. Zoals er veel verkeersmiddelen (boot, vliegtuig, auto, vrachtwagen) en infrastructuur (wegen, spoorlijnen, vliegvelden) zo ontstonden er ook voor data integratie concepten en oplossingen.

EAI (Enterprise application integration) is een concept waarbij point-to-point koppelingen vervangen worden door middleware. Allereerst beperk je daarmee het aantal mogelijke koppelingen:

> If integration is applied without following a structured EAI approach, point-to-point connections grow across an organization. Dependencies are added on an impromptu basis, resulting in a complex structure that is difficult to maintain. This is commonly referred to as spaghetti, an allusion to the programming equivalent of spaghetti code. For example:

> The number of connections needed to have fully meshed point-to-point connections, with n points, is given by ( n 2 ) = n ( n − 1 ) 2 {\displaystyle {\tbinom {n}{2}}={\tfrac {n(n-1)}{2}}} {\displaystyle {\tbinom {n}{2}}={\tfrac {n(n-1)}{2}}} (see binomial coefficient). Thus, for ten applications to be fully integrated point-to-point, 10 × 9 2 = 45 {\displaystyle {\tfrac {10\times 9}{2}}=45} {\displaystyle {\tfrac {10\times 9}{2}}=45} point-to-point connections are needed.

EAI zorgt dat iedere applicatie van de juiste data wordt voorzien. De data is zo consistent en er hoeft niet telkens een aparte interface wordt opgesteld. Door middleware is het duidelijk hoe de data loopt. Toch is implementatie lastig omdat je centrale project management en coördinatie van alle data integratie moet doen. Ook leidt deze stijl tot het rondsturen van veel kopieën van je data.

## SOA

Na het jaar 2000 zie je een nog steeds vergaande opsplitsing van applicaties in services (webservices/microservices), tot zelfs modules die slechts één functionaliteit of business rule uitvoeren. De reden hierachter is simpel, de mainframe en later grote standaard ERP applicaties zijn lastig te onderhouden en te wijzigingen. Door kleinere modules kunnen IT en de organisatie makkelijker evalueren. Daarbij moet specifieke functionaliteit kunnen wijzigen. De interfaces dienen overzichtelijk, herbruikbaar en schaalbaar zijn.

In de architectuurstijl SOA, service-orientated architecture, draait zoals de naam als zegt alles om services. Services, zijn software modules, die zoveel mogelijk onafhankelijk en los staan andere software. Omdat ze meestal beschikbaar zijn via netwerken, zoals internet, spreekt men meestal over web services. Elke web service heeft een definitie van de data interface hoe deze moet worden aangeroepen. In tegenstelling tot EAI gaat het niet om het synchroniseren van data, maar meer om het opvragen en verwerken van data.

Vaak zijn de uitleggen over SOA nogal technisch. Laten we van ons analogie met de banketbakkerij uitgaan:

Anneke heeft verschillende banketbakkers in dienst. In SOA, ga je er van dat die bakkers niet collegiaal zijn. Anneke laat ze daarom alleen het hoog nodige communiceren en geeft elke banketbakkerij een eigen rol. Eén bakker maakt het deeg, één bakker maakt het beslag, één bakker maakt taarten en de laatste maakt de versiering. Anneke geeft tegen de deegmaker aan dat hij deeg moet maken en ergens neer zetten, de beslag maker doet dit ook. De taartmaker neemt dit als input voor de taart en zet deze ergens neer. De laatste bakker krijgt de hele taart en versiert deze alvorens deze in de vitrine te leggen.

In het voorbeeld zie je dat de elke banketbakker zijn eigen taak heeft met een duidelijke procedure waar het de input vandaan haalt en de output moet neerzetten. Een service in SOA is ook een op zich zelf staande module. Voordeel van het concept is dat je service kan herbruiken. Je kan het deeg ook herbruiken voor gebak of brood bijvoorbeeld. Je moet alleen weten waar de deeg staat (ofwel de interface definitie, de bewerking in de service is zelf een black-box) en niet strikt met elkaar verbonden zijn (de koks weten niet wat de andere doen). Amazon AWS (Amazon Web Services) zijn een bekende implementatie van dit principe. Toch zijn er ook veel implementaties mislukt, omdat niet het hele applicatielandschap hier op aan sloot en het beheren van veel services snel complex werden. 

Om de service te implementeren en te managen wordt vaak een ESB laag gemaakt waar de services kunnen communiceren en op elkaar afgestemd worden.
 
## Microservices

Microservices borduurt voort op de SOA architectuurstijl. Het maakt daarbij expliciet niet gebruik van een ESB laag, maar gaat uit van standaard netwerkprotocollen (HTTP) die door middel van (REST) API met elkaar communiceren. De onderliggende technologie (programmeertaal/database) is gericht op de functie van de applicatie, technologietrends en kennis en wensen van het implementatieteam. Om de API's te beheren wordt vaak van een gateway of management tooling gebruik gemaakt.

Elke microservice heeft 1 of enkele business functies. Doel is net als bij SOA dat deze module onderhoudbaar en testbaar is. Elke module kan (meestal in een container) zelfstandig deployed worden. Veelal is de nieuwe microservice daarna via een service registry beschikbaar voor gebruik. 

Doordat elke microservices beperkte business functionaliteit bevat, zijn er al snel veel microservices nodig. De deployment, versiebeheer en registratie van nieuwe en gewijzigde services alsmede afhankelijkheden tussen services kan hierom zeer complex worden.

## Andere architectuurstijlen

* Remote calls
     Server-clients waarbij applicaties elkaar veelal zonder middleware elkaars functies, procedures of objecten aanroepen.
 * RPC (Remote Procedure Calls). Aanroep van procedures.
 * CORBA (Common Object Request Broker Architecture). Een standaard voor data integratie tussen gedistribueerde systemen. De client roept hier objecten aan bij een remote server (in plaats van procedures). De CORBA standaard is gedefinieerd door OMG.
* MFT (Managed File Transfer): Managed File Transfer: Het overzetten (transfer) en synchroniseren van databestanden. Richt zich met name op veiligheid en betrouwbaar, als grote volumes. Vaak zijn applicaties zelf voor import/export.
* [SCS](http://scs-architecture.org/index.html
) (Self Contained Systems): Een architectstijl met de nadruk op Seperate-of-Concerns. Hierbij zijn alle systemen in het landschap op zich staande webapplicaties die logica, data en UI bevatten, maar niet delen met andere webapplicaties. De datauitwisseling gebeurd zoveel mogelijk asynchroon.
* EDA (Event Driven Architecture)
   Architectuur stijl die uitgaat van events (gebeurtenissen). An event-driven system gaat uit van event emitters (ook wel agents), event consumers (ook wel sinks) en event channels. Emitters/Agents detecteren een gebeurtenis (een toestand veranderd) en verzamelen de juiste data. De event consumer krijgt het resultaat en moet eventueel een reactie op de input geven. De event channels zorgen voor de interface tussen emitter en consumer.
 * Reactive: Event-Driven Stijl die van responsieve applicaties uit gaat. Als er een wijzing in een applicatie is dan start er een dataflow. Deze dataflow kan weer een andere starten. Alle dataflows (ook wel event streams) verwerken data asynchroon. [Reactive manifest](https://www.reactivemanifesto.org/)

## De praktijk

Zelden wordt een applicatielandschap opgebouwd vanuit een leeg blad. Veelal is het ongeveer zo gegaan: In de jaren 70 en 80 werden eerst de administratieve en primaire processen geautomatiseerd. Er was nog geen standaard software voorhanden, dus werden er op mainframes grote monolithen ontwikkelt. In de jaren negentig kwamen er standaardapplicaties op de markt. Applicaties werden een commodity. Het werd dus goedkoper om deze applicaties aan te schaffen als aanvulling op het centrale maatwerk systeem. Tussen de systemen werden rechtstreekse koppelingen gemaakt, vervolgens werd er steeds meer gespecialiseerde middleware producten aangeschaft.  Met behulp van de middleware werden de databases van de applicaties gesyncrhoniseerd (EAI). 

Rond 2005 begonnen bedrijven met het loskoppelen van applicaties met behulp van ESB in een SOA stijl. Door snellere veranderingen in de markt en het centraal stellen van het internet zijn er ten slotte API’s op microservices ingezet. Het totale applicatielandschap bevat ten slotte verschillende architectuurstijlen met verschillende type applicaties in het landschap.

Hoe het applicatie landschap er precies uit ziet, is grofweg afhankelijk van:

1. Het aantal jaren dat een bedrijf ontstaat
2. De grote van het bedrijf
3. De complexiteit van de processen
4. De snelheid van de veranderingen in de markt
5. De architectuurfunctie

Het kan goed zijn dat een startup die net is ontstaan alleen gebruik maakt van Microservices zonder enige vorm van middleware. Het bedrijf is te klein en de processen te eenvoudig. Vaak speelt architectuur hier nog geen grote rol. Zodra het bedrijf groeit zullen er meer applicaties bij komen. De huidige applicaties worden verbouwd en aangevuld met standaardapplicaties en nieuwe technieken. Net als het bedrijf, gaat ook IT mee in nieuwe trends in hypes. Soms omdat het nieuwe beter is, soms omdat het oude niet meer te onderhouden is (technical debt). Zie bijvoorbeeld het [volgende verhaal vanuit 15 jaar ervaring met software](https://tonsky.me/blog/disenchantment/). 

Dat is de praktijk: een mix tussen verschillende architectuurstijlen. De oorzaak is dat steeds een andere stijl geïmplementeerd is, verschillende technologieën en use cases. De praktijk is dan een combinatie tussen architectuurstijlen, on premisse/cloud, push/pull, synchroon/asynchoon enzovoorts.

Veelal zie je dat bepaalde architectuurstijlen worden geassocieerd met bepaalde data formaten, technologieën en protocollen. In onderstaande overzicht zie je de architectuurstijlen waarmee ze geassocieerd worden:

|                       |    Monolithic        |    EAI           |    SOA           |    Microservices    |
|-----------------------|----------------------|------------------|------------------|---------------------|
|    Time period        |    Until mid 90’s    |    Until 2005    |    Until 2015    |    Until now        |
|    Data formaat       |    ASCII/CSV         |    CSV/XML       |    XML           |    JSON             |
|    Middleware         |    Adapter           |    Broker        |    ESB           |    API gateway      |
|    Protocol           |    FTP               |    JMS           |    SOAP          |    REST             |
|    Version control    |    None              |    CVS           |    SVN           |    GIT              |
|    Runtime            |    Mainframe         |    Server        |    VM            |    Docker           |

Het is echter goed om de techniek van de architectuurstijl te scheiden. Ook op een mainframe kunnen microservices draaien en een monolith kan gemaakt worden met REST API’s draaiend in een Docker container. In de praktijk zie je dat deze associaties verwarrend werken met name om dat er in de organisatie verschillende stijlen en technieken door elkaar heen worden gebruikt. Soms is dit alleen bekend bij architecten, maar zijn veel andere in de organisatie hier onbewust van.

Belangrijkste is de architectuurstijlen en technieken optimaal in te zetten voor de organisatiedoeleinden. Doordat deze steeds sneller wisselen, is er een tendens naar architectuurstijlen die expliciet rekening houden met meeevalueren van het applicatielandschap met de business. Welke stijl er ook wordt gekozen, het is altijd een uitdaging om complexiteit te implementeren in het geheel en het overzicht te bewaren. 

[next](https://github.com/skin27/integratie/wiki/ontwikkelingen)
