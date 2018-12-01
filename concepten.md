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
API Gateway
API Management


