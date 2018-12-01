# Data

Wanneer de buurvrouw de taart brengt, dan wordt deze alleen vervoerd. Het krijgt pas waarde als de taart wordt opgegeten. Informatiesystemen en de mensen die deze gebruiken interpreteren deze. Ze eten als ware de data. Als de gegevens zijn opgeslagen of verstuurd dat spreken we nog van data. Data is de kleinste eenheid binnen integratie. Het is een feit, zoals bijvoorbeeld de naam van een medewerker, het nummer van een order.
Data verzameling

Een verzameling data kan enerzijds duiden op gegevens die bij elkaar horen. Bijvoorbeeld al gegevens van order. Het kan ook verzameling van alle gegevens, bijvoorbeeld de orderdata van de laatste jaren. 	

### Data bestanden

Wanneer een dataverzameling wordt opgeslagen (meestal in tekstbestand) dan betreft het een data bestand. Een data bestand heeft een fysieke plaats.

### Data berichten	

Een data bericht is een data verzameling dat onderweg is. Je kan het beste vergelijken met een pakket dat onderweg is. Een data berichten is meestal onderweg in een network. Het heeft een inhoud dat vaak als data bestand kan opgeslagen en vaak een verpakking/envelope met daarin meta-gegevens, zoals een timestamp of een afzender. Binnen protocollen als HTTP of JMS zijn de berichtheaders.

### Data formaten

Wanneer je de feiten van een data verzameling volgens een vaste structuur opslaat dan spreken we van een data formaat. Voorbeeld zijn CSV, XML en JSON. In basis zijn data formaten tekst. Vervolgens worden deze geordende volgens een aantal regels:

Omdat tekstbestanden niet technologie afhankelijk zijn, zie je dat deze veel gebruikt worden voor het uitwisselen van gegevens. De data formaten standaardiseren die wijze waarop de data wordt gestructureerd, zodat deze makkelijk verwerkt kunnen worden. Het zijn als ware de containers die van schip, naar de haven en vervolgens op een trein worden geplaatst.
 
De meest bekende data formaten binnen integratie zijn CSV, XML en JSON

**CSV**
Door een teken gescheiden gegevens:
ordernummer,  klant, adres
12345, Jan Jansen, stationstraat 11
CSV is een los formaat in een simpel tabel structuur. Het voordeel van CSV is dat je met name waardes weergeeft, waardoor je veel data op een klein stuk kwijt kan. Het formaat is helaas niet erg strikt in hoe data gescheiden wordt, hoe regels erin staan, lastig leesbaar door mensen en beperkt voor complexere structuren.
 
**XML**

XML is een gestructureerde tekst format, waarbij je ingewikkelde structuren kan weergeven die zowel door mensen als machines gelezen kunnen worden. Als een tekst bestand aan de regels van XML voldoen dan is de XML well-formed. De belangrijkste regels zijn dat een XML één root element heeft en elk element een begin en eind tag heeft:
<root>
     <element attribuut=”waardeX”>waardeY</element>
</root>
De waardes staan tussen de elementen (of attributen). In eerste instantie lijkt XML veel op HTML, gezien de ook van tags gebruik maakt:
<html>
          <b>tekst</b>
           <br>
<html>
Bij html zijn de tags al voor gedefinieerd om te worden geïnterpreteerd door een browser. De tag <b> betekent bijvoorbeeld dat de tekst er tussen vetgedrukt dient te worden. De tag <br> betekent een enter. Toch is een html document niet perse een well-formed XML, omdat bijvoorbeeld de <br> helemaal niet afgesloten hoeft te worden. Er ooit het plan geweest om HTML wel aan de regels van XML te laten doen (XHTML), maar dat heeft zich niet door gezet in de markt. 
Één van de kenmerken van XML, is dat het eXtensible is. Je kan dus zelf bepalen hoe je tags definieerd. Stel ik wil een taart XML maken, dan is volgende prima:
<taartjes>
     <taart>appeltaart</taart>
     <jarige>Albert</jarige>
</taartjes>
Er zijn veel technieken gemaakt die XML kunnen verwerken. Bijvoorbeeld kan je een schema opstellen, wat voor jouw systeem een geldig XML is. In dit zogenoemde XSD (XML Schema Definition) bepaal je de voorwaarden voor de tags. Als je vervolgens een bestelling voor het bakken van een taart krijgt, kan je controleren of dit in het afgesproken formaat is.
<taartjes>
     <taart>appeltaart</taart>
     <jarige>Albert</jarige>
       <aantal>2</aantal>
</taartjes>
Als de tag aantal niet in het schema staat dan wordt de bestelling afgekeurd.

**JSON**

Net als XML is JSON een data formaat voor gestructureerde data die door mensen en systemen kan worden geschreven en gelezen. Gezien Javascript de belangrijkste taal is voor websites en minder uitgebreid dan XML zie je dat laatste jaren JSON een enorme populariteit heeft gewonnen. Veelal zie je het als data formaat tussen backend (op de server) en front end (in de browser) van een webapplicatie. Tegenwoordig zie je dit ook meer verschijnen als formaat voor uitwisseling tussen systemen. 



Er zijn nog enkele alternatieven data formaten:

**YAML**
Is een data formaat die probeert om de benodigde syntax te minimaliseren. Het wordt veel gebruikt voor de configuratie van systemen en minder in data integratie.

**Protocol Buffers**
https://developers.google.com/protocol-buffers/docs/overview
**AXON**
https://intellimath.bitbucket.io/axon/
**MARK**
MARK is een nieuw data formaat die probeert de voordelen van verschillende oudere formaten, zoals JSON, XML en YAML met elkaar te verenigen. https://github.com/henry-luo/mark


RPC

Remote procedure calls zorgen dat systemen een externe (remote) functie laten uitvoeren. Doordat systemen elkaar processen uitvoeren, is er sprake van integratie tussen meerdere systemen. Dit is eigenlijk traditionele manier om systemen met elkaar te integreren, maar in moderne tijd is hier ook gebruik gemaakt van XML of JSON om programmeertaal onafhankelijk instructie te kunnen sturen. Een RPC call wordt geïnitieerd door een client die een functie op een remote server aanroept en uitvoert. Hierbij kan er ook parameters en data worden meegestuurd. In tegenstelling van het uitvoeren van functie’s binnen één systeem, kent RPC een sterkere afhankelijkheid van het network. Zo kan een functie daardoor niet uitgevoerd worden. Apache AVRO

             
# Middleware

Middleware is software die tussen andere software staat. Binnen applicatie integratie zijn het de componenten die de berichtenverkeer regelen tussen verschillende applicatie zonder de applicaties elkaar kennen. Het is mogelijk om één middleware component als centraal component tussen alle applicaties te plaatsen. Het is ook mogelijk om meerdere kleinere middleware componenten die decentraal data uitwisselen.
 
Most middleware support a mode of quality of service. Which means how much checks are done to guarantee message delivery. Most mode are:

	Exactly once
	At least once
	Best Effort

De meest gangbare type middleware zijn de MOM (Message Orientated Middleware) die data berichten gebruiken voor uitwisseling en verwerking van gegevens. De meeste brokers, gateway, api’s en service busses zijn message orientated.

### Fire/Forget 

Een middleware component kan op verschillende manier aangeroepen. De eenvoudigste is Fire and Forget. Dit betekent dat de producer van de data het databericht verstuurt, maar verder niets mee doet. Je ziet dit vooral met event-driven systemen. Er is bijvoorbeeld een wijziging aangebracht in een systeem. Een nieuwe taart bijvoorbeeld. Het systeem geeft dit door aan middleware component, maar er wordt verder niets mee gedaan. Wellicht dat de data bij verschillende andere systemen terecht komt, misschien gebeurt er niets mee. Het kan nog wel zijn dat er bevestiging van middleware komt dat deze het bericht ontvangen heeft, maar er komt geen inhoudelijk antwoord.

### Request/Reply

Bij Request/Reply wordt er altijd een antwoord verwacht. Bij het vorige antwoord kan er een officieel bevestiging dat het bericht door de ontvanger is verwerkt. Het kan ook zijn dat de producer van het bericht maar een zeer beperkte aantal gegevens heeft. In dit geval doet hij een verzoek en de response ontvangt deze meer gegevens  terug. 

### Synchroon vs Assycnhroon

Er zijn twee manier waarop berichten worden afgehandeld bij request/reply. Bij synchroon wordt gewacht op het antwoord. Je ziet dit vooral bij webapplicatie. Iemand drukt op een website op de knop betalen, het bericht gaat naar de backend en als de betaling voldoen is gaat er bericht terug. De gebruiker heeft de taart betaald. Bij asynchroon wordt er niet gewacht op de response. Stel je wilt weten waar de taart het goedkoopste is, je doet een verzoek bij drie verschillende externe partijen. Wellicht krijg je geen antwoord of snel genoeg antwoord van de eerste, maar wel van de tweede en derde. In dit geval kan je die al tonen op de website.

 
# Gateway

Message gateway
Een gateway is een component die een doorgeefluik tussen twee applicaties. Het knoopt verschillen transport protocollen aan elkaar en zorgt voor uitwisselen van berichten. Vergelijk met een overslagplaats in de haven. 

File gateway
In de simpelste vorm is dit een adapter tussen twee componenten:

 
Een adapter zal meestal actief een bericht ophalen of brengen. Het wacht tot een bepaalde gebeurtenis en neemt aansluitend actie. Sommige adaptoren worden specifiek geschreven als brug tussen twee componenten. Andere zijn veelzijdig een kunnen allerlei transport protocollen aan. Voorbeeld hiervan zijn SFTP, HTTP, JDBC.

File Management
In simpele situaties, lage berichten volumes of veel invloed op technologie kan een adapter voldoende zijn. Zodra het aantal adaptoren en berichtvolumes toenemen, komt de behoefte aan centraal management en monitoring. In dit geval zijn er adapter frameworks of  MFT (Managed File Transfers). Zij bieden drie functionaliteiten:

-	Veelheid aan protocollen en formaten
-	Centrale configuratie & configuratie
-	Monitoring
Voorbeelden van zulke frameworks zijn 
GoAnywhere MFT 
Adaptris Interlok
GlobalScapeEFT
MoveIT
Axway
Seeburger
Centric LISA (Cloud)

Bij kleine bedrijven is deze oplossing voldoende, bij grote bedrijven is dit één van de componenten in combinatie met andere.
B2B Netwerk
Een netwerk waar een file en/of API gateway wordt aangeboden tussen organisaties. Meestal worden daarbij standaarden als HL7, EDIFact, GS1 gebruikt. 
 
	
 
# Broker

Een broker is een middleware component waarop producer berichten kunnen plaatsen en consumers berichten kunnen ontvangen. Een gateway is alleen een doorgeefluik tussen twee componenten. De management geeft wel aan hoeveel en naar wie iets gaat, maar niet wat en hoe. Hiervoor kan er een broker tussen worden geplaatst die een brug vormt tussen A en B. Het is een belangrijk component die applicaties van elkaar ontkoppelt. Je zou het kunnen vergelijken met een distributiecentrum.
De broker laag regelt zowel een generiek endpoint, een generiek protocol en vaak ook caching en buffering van messages. In basis zijn er twee soorten endpoints

	**Queues** – Wachtrijen van berichten
        **Topics **– Endpoint waarop berichten kunnen geplaatst, waar iedereen die geabonneerd is op dit endpoint een kopie van het bericht krijgt.

Het is sterk afhankelijk van de technische implementatie van deze concepten. Voorbeeld zijn

### JMS Broker

Een JMS broker is implementatie van de JMS (Java Message Service) API. Deze library heeft ondersteuning voor zowel queues als topics. Omdat er veel integratie platformen in Java zijn gemaakt, zie je JMS Brokers veel terug. Het is een krachtige library, maar wel sterk gebonden aan Java en de implementatie van de broker. Zo heb je altijd een client library nodig om met een JMS broker te koppelen. Dit hoeft niet perse in Java te zijn, maar die zijn schaars.
Voorbeeld: ActiveMQ, Artemis, RocketMQ, SonicMQ

### MSMQ
MSMQ is implementatie van message queueing door Microsoft. Het is niet een full-blown broker, maar gebruikt queues (tijdelijke locatie voor opslag van berichten). Het wordt vooral gebruikt binnen Windows, Bizztalk en .net applicaties.
Voorbeeld: Bizztalk

### AMQP Broker
In tegenstelling tot JMS en MSMQ is AMQP geen implementatie, maar een protocol. Het geeft de data formaten aan waaraan een broker of applicatie moet voldoen die dit protocol implementeert. Er zijn daarom ook implementaties en clients in allerlei programmeertalen. AMQP  is over het algemeen wat uitgebreider in de mogelijkheden van queues en topics. 
Voorbeeld: RabbitMQ

### MQTT Broker

MQTT is een lichtgewicht broker die van topics uitgaat. Het is ontworpen om zo min mogelijk bandbreedte te gebruiken, waardoor deze broker veelal in gebruik is in IOT. Bijvoorbeeld het verzamelen van data van sensoren.
Voorbeeld: Eclipse Mosquitto (ook AcitveMQ en RabbitMQ hebben ondersteuning voor MQTT)

### Distributed broker

Distribueerde brokers zijn ontworpen dat data in topics wordt verspreid over nodes, waardoor deze brokers erg schaalbaar zijn en veel data kunnen verwerken
Voorbeeld: Apache Kafka (LinkedIn) en Apache Pulsar (Yahoo)

# Business integratie

## ESB

Enterprise Service Bus is een wat verwarrende term. Het heeft niets met bussen te maken en ook niets met USB (Universal Serial Bus). USB zet ons in ieder geval op juiste spoor. Onder een bus wordt over het algemeen data uitwisseling tussen hardware componenten verstaan. Bij een service bus gaat het om uitwisseling van data tussen software componenten (de services). Het idee is dat de bus een aantal standaard componenten binnen een bedrijf (enterprise) biedt, die vanuit verschillende andere software componenten kan worden aangeroepen. 
Er kunnen ook meerdere service achter elkaar aangeroepen worden. Afhankelijk van de implementatie/software fabrikant, spreekt met over processen, routes of flows. Het aantal type services en combinatie van services zijn beschreven in het boek Enterprise Integration Patterns van Gregor Hohpe and Bobby Woolf. Het boek bevat 65 patronen, zoals filter, verrijken van data 
https://github.com/vaquarkhan/vaquarkhan/blob/master/integration%20design%20pattern/Addison%20Wesley%20-%20Enterprise%20Integration%20Patterns%20-%20Designing%2C%20Building%20And%20Deploying%20Messaging%20Solutions%20-%20With%20Notes.pdf
Een voorbeeld is dat het ERP systeem een bericht met artikelgegevens. Dit bericht wordt verrijkt met gegevens uit het marketingsysteem. Bijvoorbeeld dat de taart een heerlijk ambachtelijk gebakken is. Vervolgens worden alle artikelen van het type “taart” naar de taartenwebshop gezet. Gezien de webshop een Engels systeem is, worden de naam in het Engels vertaald, bijvoorbeeld artikelnummer wordt articlenumber en artikelomschrijving wordt ArticleNumber.

De volgende componenten zijn component die ook bedrijfsbreed worden ingezet en daardoor veel gecombineerd worden met data integratie als onderdeel van de business integratie.

### BRE

Business Rules Engine voeren op geautomatiseerde regels uit. Omdat BRE systemen vaak onafhankelijk werken van applicaties en bedrijfsbreed worden ingezet, is hier veel data verkeer voor nodig. 

### BPM

Business Process Management systemen zijn applicaties die workflows meestal op basis van BPMN notatie uitvoeren. Een workflow is een serie van stappen om bepaalde werkproces vast te leggen en te automatiseren. Vaak bestaat deels uit handmatig en deels geautomatiseerde stappen. Omdat er veel data wordt ingevoerd en verrijkt zijn er veel data handeling voor nodig of is het gekoppeld aan data systemen, zoals brokers, gateways of een ESB.

### ETL (Extract, Transform and Load) is een process data voorbereid om als data te worden opgeslagen en geanalyseerd. Meestal is dit het geval voor Data Ware House, waarbij data uit verschillende bronnen wordt verzameld en hier één coherent geheel wordt gemaakt in de database.


Webservices

# API

Vrijwel alle grote internetondernemingen, zoals Facebook, Google en Twitter stellen hun functionaliteit beschikbaar via een API (Application Programming Interface). Voor de DetailResult account van Facebook kan je bijvoorbeeld alle Facebook berichten van vandaag via de beschikbare API ophalen. Die data zou je vervolgens weer kunnen opslaan in het data warehouse of kunnen gebruiken in een maatwerk applicatie met een overzicht van klachten. Kortom de data van deze websites is toegankelijk en kan in een andere applicatie een heel andere invulling krijgen.
Je ziet dat API’s buiten internetondernemingen steeds meer ingeburgerd raakt. Ook DetailResult krijgt steeds meer te maken met mobiele en webapplicaties die een API hebben of er juist gebruik van zouden willen maken. Voorbeelden zijn de applicatie voor AGF-schermen in de winkels en de app voor de boodschappenlijst. Interfacing hoeft dan niet meer via een middleware platform als Sonic te verlopen.
Om API’s structureel en bedrijfsbreed in te zetten is er API management nodig. Dit kan handmatig met enkele tools of met behulp van een gespecialiseerd platform. In dit document staat centraal waar moet je op letten als we het binnen DetailResult gaan inzetten? Allereerst gaan we in op de vraag wat een API en API management is.



 
Wat is een API?

Een API (Application Programming Interface) is een
“set of clearly defined methods of communication between various software components. A good API makes it easier to develop a computer program all the building blocks, which are then put together by the programmer”. (Wikipedia)
Het gebruik van API’s is gegroeid vanuit het modulair opzetten van software. Neem bijvoorbeeld een programmeur die een script schrijft om zijn werk te automatiseren. De acties in het script worden eenvoudigweg onder elkaar uitgevoerd. Om sommige acties op meerdere plekken uit te voeren, maakt de programmeur een generieke functie. Al snel blijkt dat deze functie ook in andere scripts gebruikt kan worden. De generieke functies verzamelt hij ten slotte in een library die vanuit allerlei scripts aangeroepen kan worden. In basis is een API ook een library die van verschillende plekken aangeroepen kan worden. 
Een API gaat echter nog een stap verder dan een library. Ten eerste maakt een API een duidelijk verschil tussen functies die publiek toegankelijk zijn en interne functies. Ten tweede abstraheert een API van de implementatie van deze functies door een interface laag er bovenop te leggen. Deze is gericht op de clients die deze functies aanroepen. 
Al in de jaren 70 werden zo API’s in de programmeertaal C gemaakt. In Java is zelfs het maken van een API onderdeel van de taal zelf. Er kleeft echter een sterk nadeel aan API’s van deze programmeertalen. De programma’s die de API’s aanroepen, moeten of in dezelfde taal zijn geschreven of er moet een brug tussen beide programmeertalen worden gemaakt. Zo maakt Sonic gebruik van de Java API JMS (Denk aan queues en topics). De programma’s die deze API aanroept moeten dan of in Java zijn geschreven of gebruiken maken van een bridge (een adapter of een library). 
Een uitweg hieruit is de publieke functies beschikbaar te stellen via het internet. Dit staat meestal bekend als webservices, waarbij het transport via HTTP verloopt. In eerste instantie is gebruik gemaakt van XML om (SOAP) webservices te definiëren, tegenwoordig zijn REST webservices de standaard. In een REST webservice wordt een request (aanroep van de functie) gemaakt op een URI (meestal een HTTP URL). Het response bericht bevat de data als tekst. Een verzameling van REST webservices wordt een REST API genoemd. 
Bij Java is REST Webservices ondersteuning zelfs het belangrijkste punt op de roadmap voor de Java Enterprise Edition . Een update van de JMS API heeft veel minder prioriteit dan de REST API, zodat er  een duidelijke verschuiving plaats vindt van interfacing via JMS middleware naar interfacing via REST. 

 
Waarom API Management?

Er zijn meerdere manieren om een API op te bouwen. Hetzij in de applicatie zelf, of met behulp van een externe tool of een combinatie van beide. Snakeware maakt bijvoorbeeld gebruik van eerste methode om met behulp van het .Net framework webservices aan te bieden (SOAP/REST). Ook Mendix (SOAP werd vanaf het begin ondersteund en REST is native sinds versie 6) en APEX bieden mogelijkheden om API’s op te bouwen. 
Tegenwoordig hebben de meeste programmeertalen niet alleen ondersteuning voor het aanmaken van een webservice API, maar zelfs mogelijkheden voor het beheer ervan. Het beheer, het API Management, regelt alle zaken rondom de API. Denk hierbij aan publicatie en beheer: 
“API management is the process of creating and publishing API’s, enforcing their usage policies, controlling access, nurturing the subscriber community, and collecting and analyzing usage statistics.” (Wikipedia)
Sonic biedt bijvoorbeeld wel native ondersteuning voor SOAP en REST (via Apache CFX), maar van management is niet echt sprake. Hiervoor bieden ze een aparte API management tool (Intermediary) aan. Deze is bijvoorbeeld bij Lufthansa en British Airways in gebruik. Andere aanbieders van API management platforms zijn IBM en Tibco. Bekende open source spelers op dit gebied zijn Mule, WS02, TYK en Kong. 
API Management zorgt ervoor dat je de regie in het beheer op je interfacing behoudt. Vanuit technisch en beheer oogpunt is het duidelijk waarom je API Management nodig hebt. Je moet immers je omgeving kunnen schalen, maar ook inzichtelijk houden als er iets mis gaat. Er zijn ook nog andere redenen voor API management die in het volgende hoofdstuk aan bod komen. 
 
Wie doet het API management?

Als je met API’s gaat werken zijn er twee belangrijke vragen: Hoe zijn de API’s opgezet en hoe worden de API’s beheerd? In het begin liggen deze twee zaken heel dicht bij elkaar. Met name bij maatwerkapplicaties, omdat daar makkelijker afspraken over de inrichting kunnen worden gemaakt. Zodra er meerdere API’s ontstaan en er meerdere applicaties op worden aangesloten, wordt het management ervan steeds belangrijker.
Een API bestaat uit een verzameling van functies. Er zullen afspraken gemaakt moeten worden welke functies er worden aangeboden inclusief naamconventies en formaten. Allereerst zal er een besluit moeten worden genomen of de voorkeur ligt de API via SOAP webservices of REST webservices te ontsluiten. Tegenwoordig wordt algemeen geadviseerd om REST te gebruiken, omdat deze een hoop complexiteit vermijd. Een aantal andere best practices zijn:
1)	Ontkoppelen van client en server, zodat functionaliteit onafhankelijk ontwikkeld kunnen worden. Dit staat bekend als het HATEOAS principe (https://en.wikipedia.org/wiki/HATEOAS). Het ontkoppelen kan ook via een API gateway (zie bijlage).
2)	De API moet opgesteld worden op wat voor de ontvangers makkelijk is. Er zit geen ESB laag tussen, dus het moet makkelijk zijn voor de client die de aanroep doet. Dit in tegenstelling tot een API maken op basis van het datamodel van de database.
3)	Duidelijke naamconventies: API moet altijd op dezelfde manier zijn opgebouwd (dus niet addArticle en InsertArticle). Als dit inconsistent is dat leidt dit tot verwarring en zal je dit steeds weer moeten aanpassen.
4)	Duidelijke foutmeldingen, zodat ontwikkelaars en beheerders van de client applicatie niet de hele tijd moeten navragen
5)	Biedt je XML of JSON? Meestal werken mobiele en webapplicaties met JSON.
6)	Gebruik een security API (meestal oAuth) vanaf het begin.
7)	Welke acties van REST ga je gebruiken? In hoeverre blijft het read-only (GET)? Een API heeft bij REST een GET. Om de data te inserten zal er ook POST/PUT/DELETE (en wellicht Patch/Head) ontwikkelt moeten worden. Houden we eraan vast dat er voor één type data, maar één bron is die insert/update gebruikt. Zal het niet snel een uitwisseling worden van applicaties die zowel GET als POST  gebruiken?
8)	Documentatie van de API. Hoe kunnen Client ontwikkelaars de API onderzoeken.

 
Vaak bevatten API Management tools ook een API Gateway. Een gateway is een laag bovenop de API’s die voor generieke ontsluiting van de data zorgt. Dit zorgt ervoor dat een organisatie zelf de regie kan houden, ook al zijn er meerdere API’s van externe leveranciers of standaard applicaties waar geen invloed op is. Naast een gateway gaat het API management over alle zaken rondom de API. Wie krijgt toegang tot de applicatie, wat gebeurt er als er iets mis gaat? Hoe regel je load balancing? De logging, rollback, gebruiksstatistieken etc? Kan de applicatie dit zelf of gebruik je hier een extern tool voor? 
Momenteel vindt de overgrote meerderheid van interfacing plaats via Sonic als middleware. In enkele gevallen wordt er gebruik gemaakt van directe interfaces (db links, scripts). API’s zouden een derde manier van interfacen bieden. Dit heeft voordelen met name bij de ontwikkeling van mobiele en webapplicaties. De eerste vraag die beantwoord moet worden is, gaan we deze manier van interfaces gebruiken? Het is dan niet meer vanzelfsprekend dat de interfacing via Sonic verloopt.
De andere vraag is wie het API Management uitvoert. Gaan we dit intern of extern doen? Bij laatstgenoemde zal je heldere en strikte afspraken moeten hebben over het ontwikkelen en beheren van API’s. Eerst zal dan gecontroleerd en getest moeten worden of de middelen hiervoor toereikend zijn. Als je de regie te allen tijde wilt behouden in het kader van snelheid van beheer, business continuity en flexibiliteit bij het werken met meerdere API’s, dan is het belangrijk de kennis en kunde binnen de organisatie te beleggen en een API Management tool aan te schaffen.  
Conclusie

Er zijn twee vragen die centraal staan. Gaan we API’s gebruiken als vorm van interfacing en zo ja hoe gaan we dit inregelen? Op basis van de huidige markt ontwikkelingen en moderne applicaties lijkt het logisch om API’s te gaan toepassen. Als de inzet van API’s succesvol is dan zal het management hierop cruciaal worden. Het is ook raadzaam om van tevoren te bepalen hoe we dit gaan inregelen. Welke data zal een applicatie via een API ontsluiten? Wordt dit management door DetailResult intern gedaan of juist niet? Gaan we een API Management tool aanschaffen of gebruiken we andere middelen? 
 
Bijlagen
API van SnakewareCMS

SnakewareCMS heeft een goede relatie met DetailResult en staat bekend als een betrouwbare en flexibele partij. Zij bieden, zoals gebruikelijk bij webapplicaties, een publieke API aan. Momenteel is Sonic de enige die gebruikt maakt van deze API. Het idee is deze publieke API uit te breiden en ook rechtstreeks te laten aanroepen door andere applicaties. 
De vraag is, laten we alleen een API bij de webshop ontwikkelen of breiden we deze ook uit voor andere data en hoe richten we API management in?
Door het rechtstreeks aanroepen van de API, zonder aparte API management laag, kan er sneller ontwikkelt worden en zijn er mindere componenten ertussen nodig. De vraag is in hoeverre je bij het opstellen en beheren van een API afhankelijk wilt zijn van een derde partij. De data is immers veel breder dan de website en de applicatie is niet meer op zich zelf staand, maar heeft interactie met andere applicaties. 
Ook is de vraag in hoeverre de continuïteit gewaarborgd blijft. Hoeveel medewerkers kunnen aanpassingen doorvoeren? Zijn deze resources altijd beschikbaar? Wat gebeurt er als de API niet meer beschikbaar is? Hoe kan DetailResult de regie behouden en het beheer uitvoeren? Denk hierbij ook aan de recente incidenten, zoals tussen AFAS en iWelcome, waarbij PRINS bijna een dag niet beschikbaar was en de trage performance van de  Snakeware database. DetailResult kon vanuit beheer weinig betekenen en de communicatie verliep stroef. 
Als twee externe partijen rechtstreeks met elkaar moeten schakelen, is er een afhankelijkheid waarop beheer lastig is uit te voeren. Toch kan het gebruik van API bij Snakeware ook de snelheid verhogen en het aantal technische componenten verminderen. Hieronder staan een aantal van voor- en nadelen opgesomd bij het volledig uitbesteden van alle API taken:
Voordeel	Nadeel
Één platform van data, verzekert consistente gebruikerservaring. Stamdata, orderdata en klantdata bij elkaar.	Afhankelijkheid van één partij. Partijen moet direct met elkaar schakelen. Dit betekent dat ze voldoende resources en technische know-how moet hebben en er een goede relaties moet zijn met deze partij.
Transport via internet: een technologieonafhankelijke manier van interfacen die aansluit bij moderne web applicaties	Architectuur, API Management laag, API laag en Applicatie zijn niet gescheiden. Minder flexibel bij overstappen. Partijen moeten gekoppeld worden
Geen middleware (adapter, vertaling, routering) nodig, geen derde integratiepartij.	Extra onderhoud: Queueing, load balancing, security, throttling (latency) moet in API laag worden toegevoegd. Beheer en integratie hebben hier minder zicht op. Een API heeft meestal meer calls dan vanaf de GUI gegenereerd worden!
 
REST API: Voor- en nadelen
Voordelen
Één van de belangrijkste voordelen van REST is dat het gebruik maakt van internetstandaarden. Hiermee is het technologie onafhankelijk. Dit maakt het niet alleen onafhankelijk van infrastructuur, maar ook van programmeertalen. Een aanroep kan vanuit een .Net applicatie gedaan worden op een REST API met daarachter een Java applicatie. Omdat de URI via het internet gebruikt kan de hardware resources overal worden geplaatst en opgeschaald. 
Zo zie je dat voor user interfaces een website/webapp de belangrijkste standaard is en voor data interfaces is dit REST. Mendix, dat op de achtergrond simpelweg Java is, heeft bijvoorbeeld bewust gekozen om JMS niet te ondersteunen, maar alleen SOAP en REST (REST is native sinds Mendix 6). Ook bijvoorbeeld Sonic en APEX hebben ondersteuning voor REST. 
REST is ook populair, omdat het in basis een aantal acties bevat, namelijk GET, POST, PUT en DELETE die snel in te bouwen zijn en goed aansluiten bij de database laag. Er kunnen ook meerdere applicaties op dezelfde API aangesloten worden. Meerdere applicaties kunnen bijvoorbeeld een artikel op vragen. Een aanroep is bijvoorbeeld http://detailresult.nl/api/artikel?type=basis. Deze geeft de basis informatie terug. Een andere applicatie kan een uitgebreider verzoek doen. 
Doordat REST één van de belangrijkste manieren van interfacen is geworden, is een andere voordeel betere tooling en samenwerking tussen tools (hoewel sommige zaken nog in de kinderschoenen staan). Deze tools werken meestal ook via het internet, zodat derde partijen hier makkelijk bij kunnen en, via links, zelf ontdekken hoe dit in elkaar steekt.
 
Nadelen
Net als bij het maken van een database of programma vereist het opzetten van een API veel werk en tuning. Net als bij eerder genoemde technieken, is het verkeerd opzetten later een probleem als zaken niet modulair en consistent zijn. Het nadeel is zelfs nog groter, omdat er meerdere applicaties mee verbonden zijn. Het is geen één op één koppeling, maar de koppeling tussen applicatie en API is wel sterker dan bij bijvoorbeeld interfacing via Sonic.
 “REST does not help you organize things. It forces you to use API supported by server-side library you are using. You can organize your application the same way (or better) when you are using non-REST approach. It all depends on how well you organize and document your application. REST will not magically make your application better.”
REST staat er ook om bekend dat het geen duidelijke definities biedt voor acties en foutcodes. Bijvoorbeeld wanneer je POST en PUT moet gebruiken. Buiten GET, POST, PUT en DELETE zijn er ook andere acties, zoals PATCH en TRACE, maar die zijn vaak niet geïmplementeerd en kan je dus ook niet zomaar gebruiken. Ditzelfde geldt deels ook voor de HTPP code:
“Consider, for example, when we might use the 200 OK response code. Should we use it to indicate the successful update of a record, or should we use 201 Created? It seems we really should use a code like 250 Updated but that code doesn’t exist. And can anyone out there explained to me what 417 Expectation failed really means?” 
Doordat er niet een heel strikte standaard is, levert het opstellen en debuggen meer tijd op. Een ander nadeel is dat een API als webservice weinig meer biedt dan het uitwisselen van data. Voor het loggen, bewerken, caching, bufferen enzovoorts is additionele tooling nodig in de vorm van een API Management platform.

 
Interfacing: ESB vs API

De voordelen en nadelen van een API zijn in grote mate gelijk aan die van middleware (MQ/ESB). Toch zijn ze conceptueel verschillend. Middleware richt zich op een éénduidige manier van het uitwisselen van berichten. Deze worden in de ESB aangepast aan de ontvanger. Dit gebeurt zowel op inhoudelijk (bericht formaat) als op technisch niveau (protocol, eventueel via adaptoren).
Middleware (ESB) voorbeeld
 


Bij een API is het internet het technische transport. Bij een update zal de aanbieder van de API (webserivce) de afhandeling verzorgen en bij het opvragen zal de ontvanger dit doen. 
API Management (Gateway) voorbeeld

 

Dit verschuift ook de manier van interfacen:
“Over the last ten to fifteen years, most of the problems we were trying to solve involved connecting system A to system B. This is integration. The problems most companies are trying to solve today involve time to market for new ideas, and reaching and connecting new devices, new partners, and new market segments.
We need more agility to react to fast-changing conditions. We need visibility.  These aren't integration problems. But, because we have been solving integration problems for years, it is almost muscle memory to try and view today's exposure and consumption problems as yesterday's integration problems.
If you focus on integration, you will sacrifice agility and consumability.”
De verwarring met ESB komt vaak ook omdat er voor API management tools/gateways nodig zijn die ook als een stukje middleware fungeren:
“The reason you're getting the concepts jumbled up is that the vendors are selling them in a package. But they are definitely separate concepts.
An API Gateway provides a central access point for managing, monitoring, and securing access to your publicly exposed web services. It would also allow you to consolidate services across disparate endpoints as if they were all coming from a single host. For example let's say you had ten different service endpoints that were all part of a single "suite" of services. Rather than informing consumers of your service to use service1.yourcompany.com for one service and service2.yourcompany.com for another and so forth, you can instead have them all point to api.yourcompany.com/service1 or api.yourcompany.com/service2 and the gateway would be responsible for redirecting the requests to the appropriate endpoints.
An ESB is an internal "Bus" that allows applications and services to communicate with each other in an uncoupled fashion. All applications can hook into the bus and they can receive any message that interests them when published by another application. They can also publish their own messages that another application may listen for and respond to. The applications are not responsible for connecting with each other directly, they publish their messages to the bus and all interested parties listen and react.
Logically the API Gateway is not a replacement for an ESB but rather an enhancement for a service oriented architecture.” (http://softwareengineering.stackexchange.com/questions/264280/differences-between-api-gateways-and-esbs)
Synchroon vs asynchroon
Het normaal patroon van berichtenuitwisseling is bij een MQ/ESB asynchroon. Dit betekent dat een bericht één richting op gaat en er niet wordt gewacht op een bericht terug van de service. Alle berichten onafhankelijk en naast elkaar worden uitgewisseld. Bij API’s zie je dat het normale patroon sprake is van synchroon uitwisselen, waarbij communicatie beide kanten op loopt. In dat geval wordt eerst gewacht op een response, voordat de volgende actie wordt uitgevoerd. Overigens kan een ESB ook synchoon verlopen en API’s assychroon. Het één zie je eenvoudigweg vaker voorkomen dan bij de ander.




 
API op CRUD applicaties

Een valkuil die je veel ziet is dat je webservice rechtstreeks afleidt vanuit de database. Databases zijn via SQL grotendeels CRUD (Create, Read, Update, Delete) gebaseerd. Dit wordt in veel gevallen rechtstreeks vertaald naar de webservice:
Falling for the trap of thing that it is about crud (database) services
CRUD services leads and promoted to the database as a service kind of thinking (e.g. ADO.NET data services) which as I explained in another post last year is a bad idea since:
1.	It circumvents the whole idea about "Services" - there's no business logic.
2.	It is exposing internal database structure or data rather than a thought-out contract.
3.	It encourages bypassing real services and going straight to their data.
4.	It creates a blob service (the data source).
5.	It encourages minuscule demi-serices (the multiple "interfaces" of said blob) that disregard few of the fallacies of distributed computing.
6.	It is just client-server in sheep's clothing. 
The main theme of this and the previous post is that if we try to drag REST to the same old, same old stuff we always did we wouldn’t really get that many benefits. In fact, the “old” ways of doing that stuff are probably more suitable for the job anyway since they have been in use for a while now. and they are “tried and tested”  (“You can’t win an argument with an idiot, he’ll just drag you down to his level and beat you with experience” …). REST is just  a different paradigm that RPC, ACID transactions and CRUD.”
Kortom een API is veel meer gericht op het makkelijk beschikbaar maken van functies voor de clients dan op het rechtstreeks afleiden van functies uit de database. Daarnaast is REST/API niet één-op-één te vertalen vanuit CRUD:
REST API vs Crud
Verb	CRUDdy Candidate	Actually
GET	SELECT (Read) 	Get a representation of a resource. While it is very similar to SELECT it also has a few features beyond an out-of-the-box SELECT e.g. by using If-Modified-Since (and similar modifiers) you might get an empty reply.
Delete	Delete	Maps well
PUT	Update 	Put looks like an update but it isn’t since: 
1. You have to provide a complete replacement for the resource (again similar to update but not quite) 
2. You can use PUT to create a resource (when the URI is set by the client) 
POST	Insert	It can be used to create a   but it should be a child/subordinate  one. Furthermore, it can be used to provide partial update to a resource (i.e. not resulting in a new URI) 
OPTIONS	?	Get the available ways to continue considering the current state or the resource
HEAD	?	Get the headers or metadata about the resource (which you would otherwise GET) 


API Management en Gateway

Hieronder een overzicht van applicaties die of een server rol aannemen met daarop een API of client die de API aanroepen. Hiertussen is een API Managment geplaatst inclusief een Gateway, zodat er sprake is van loosely-coupling en de client als ware één API aanroept:	
 











