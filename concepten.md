Nu is het tijd voor de technische deep dive. We zoomen daarbij eerst in op de kleinste eenheid: data. Vervolgens zoomen we weer uit naar middleware. De meeste ruimte in dit deel is besteed aan een overview van allerlei type middleware componenten. Aan het einde zou je je in elke integratiediscussie kunnen mengen.


# Data

De buurvrouw bracht gisteren een lekkere taart. Het brengen op zich was natuurlijk niet het interessantste. Dat begon pas toen de taart werd aangesneden en opgegeten. Wanneer wordt het nu bij data interessant? 

Data is de kleinste eenheid binnen integratie. Het is een feit, zoals bijvoorbeeld de naam van een medewerker of een ordernummer. Data als verzameling feiten die heen en weer gaat heeft ook een beperkte waarde. Dat is nog niet interessant voor een bedrijf. De echte waarde ontstaat als informatiesystemen en mensen die data kunnen gebruiken en interpreteren. Ze eten als ware de data. 

Alle verschillende manieren om met data om te gaan dienen het doel om van data informatie te maken. Er zijn echter veel manieren om data te categoriseren en aan te duiden. 

### Data verzameling

Een verzameling data kan enerzijds duiden op gegevens die bij elkaar horen. Bijvoorbeeld alle gegevens van een specifieke order. Het kan anderzijds ook de verzameling van alle gegevens betekenen, bijvoorbeeld de orderdata van de laatste jaren. 	
### Data bestanden

Wanneer een dataverzameling wordt opgeslagen (meestal in een tekstbestand) dan betreft het een data bestand. Een data bestand heeft een fysieke plaats op een systeem.

### Data berichten	

Een data bericht is een data verzameling dat onderweg is. Je kan het het beste vergelijken met een pakket dat onderweg is. Een data bericht is meestal onderweg in een netwerk. Het heeft een inhoud dat vaak als data bestand kan worden opgeslagen en vaak headers, zoals een timestamp of een afzender. Binnen protocollen als HTTP of JMS zijn de berichtheaders gestandaardiseerd. Headers zijn als ware de sticker op het pakket of de enveloppe van een brief.

### Data interface

Een interface is het snijpunt waar twee componenten samenkomen. Bij een user interface is dat het punt waar de gebruiker de applicatie bedient. Bij een data interface is dat waar twee systemen verbonden zijn. Bij een directe koppeling zit hier geen (of wellicht één) middleware component tussen. Bij ontkoppelde systemen kan de data interface uit vele schakels bestaan. Dit wordt ook wel een data flow of data proces genoemd. Een data interface is dan het gehele pad van schakels (middleware componenten) waarover data berichten lopen.

### Data formaten

Wanneer je de feiten van een data verzameling volgens een vaste structuur opslaat dan spreken we van een data formaat. De meest bekende data formaten binnen integratie zijn CSV, XML en JSON. In basis zijn data formaten tekst. De tekst is geordend volgens een aantal vaste regels.

Omdat tekstbestanden niet technologie afhankelijk zijn, zie je dat deze veel gebruikt worden voor het uitwisselen van gegevens. De data formaten standaardiseren de wijze waarop de data wordt gestructureerd, zodat deze makkelijk verwerkt kunnen worden. Het zijn als ware de _containers_ die door schepen, treinen enzovoorts vervoert worden. De belangrijkste worden hier besproken.

### Data standaard

Data berichten waarbij de velden zijn gestandaardiseerd. Meestal is dit voor een specifiek data formaat. Bijvoorbeeld het artikelbericht in XML door de standaardisatieorganisatie GS1.

**CSV**

CSV staat voor Comma-Separated Values. Waardes zijn door een komma gescheiden, maar het kan ook door een andere teken zijn. Het zou beter "Delimeter Separated Values" kunnen heten, maar dat is niet het geval. Het is, zoals het scheidingsteken al aangeeft, een erg los formaat in een simpele tabelstructuur. Het voordeel van CSV is dat je alleen waardes weergeeft, waardoor je veel data op een klein stuk geheugen kwijt kan. Het formaat is helaas niet erg strikt en daarom soms lastig te gebruiken voor data integratie. Door welk teken worden de waardes gescheiden? Hoeveel regels staan er maximaal in een bericht? Bevat het bericht headers? Daarnaast is lastig leesbaar door mensen en beperkt voor complexere structuren.

Voorbeeld:

```csv
ordernummer,  klant, adres
12345, Dirk Hondenvriend, Stationsstraat 11
34523, Anneke de Vries, Dorpstraat 369a

```

Om CSV bestanden makkelijker te bewerken, worden deze vaak eerst omgezet in het XML formaat.

**XML**

XML is een gestructureerde tekst formaat, waarbij je ingewikkelde structuren kan weergeven die zowel door mensen als machines gelezen kunnen worden. Als een tekstbestand aan de regels van XML voldoet dan is de XML well-formed. De belangrijkste regels zijn dat een XML één root element heeft en elk element een begin en eind tag heeft:

```xml
   <root>
       <element attribuut=”waardeX”>waardeY</element>
   </root>
```

Een waarde staat in een element of attribuut. In eerste instantie lijkt XML veel op HTML, gezien deze ook van tags gebruik maakt:

```html
<html>
   <b>tekst</b>
   <br>
<html>
```

Bij HTML zijn de tags al voorgedefinieerd om te worden geïnterpreteerd door een browser. De tag ```
<b>``` betekent bijvoorbeeld dat de tekst ertussen vetgedrukt dient te worden. De tag ```<br>``` betekent een enter. Toch is een HTML document niet persé een well-formed XML document, omdat bijvoorbeeld de tag ```<br>``` helemaal niet afgesloten hoeft te worden. Er is ooit het plan geweest om HTML wel aan de regels van XML te laten doen (XHTML), maar dat heeft zich niet doorgezet in de browsermarkt. 

Één van de belangrijkste kenmerken van XML is dat het uitbreidbaar (eXtensible) is. Je kan dus zelf bepalen hoe je tags definieert. Stel ik wil een taart XML maken, dan is het prima om deze XML zelf op te stellen:

```xml
<taartjes>
     <taart>appeltaart</taart>
     <jarige>Albert</jarige>
</taartjes>
```

Er zijn veel technieken gemaakt die XML kunnen verwerken. Bijvoorbeeld kan je een schema opstellen, wat voor jouw systeem een geldig XML is. In dit zogenoemde XSD (XML Schema Definition) bepaal je zelf de voorwaarden voor de tags. Op welke plek moet de tag <jarige> voorkomen? Is dit een tekstveld? Wat is de maximale lengte? Als je vervolgens een bestelling voor het bakken van een taart krijgt, kan je controleren of dit in het afgesproken formaat is.

```xml
<taartjes>
     <taart>appeltaart</taart>
     <jarige>Albert</jarige>
     <aantal>2</aantal>
</taartjes>
```

Als de tag <aantal> niet in het schema staat dan wordt de bestelling afgekeurd. De buurvrouw vindt het een beetje veel om er twee te bakken, dat was niet de afspraak!

Er zijn nog een hoop andere technieken die met XML overweg kunnen. Een belangrijke techniek voor data integratie is [XSLT](https://www.w3.org/TR/xslt/all/) (eXtensible Stylesheet Language Transformations). XSLT bouwt een nieuw document op en gebruikte waardes en velden uit het input document. Stel de ontvanger verwacht een andere volgorde van de tags en ook dat ze in het Engels is opgesteld. XSLT transformeert deze dan naar:

```xml
<cakes>
      <number>2</number>
      <cake>Apple pie</cake>
      <name>Albert</name>
</cakes>
```

**JSON**

Net als XML is JSON (Javascript Object Notation) een data formaat voor gestructureerde data die door mensen en systemen kan worden geschreven en gelezen. Gezien Javascript de belangrijkste taal is voor websites zie je de laatste jaren dat JSON enorm aan populariteit heeft gewonnen. Veelal zie je het als data formaat tussen backend (op de server) en front end (in de browser) van een webapplicatie. Tegenwoordig zie je dit ook meer verschijnen als formaat voor uitwisseling van data tussen systemen. 

```json
{
   "number": "2",
   "cake": "app",
   "name": "Albert"
}
```


### Alternatieve data formaten

Er zijn nog enkele alternatieven data formaten:

* **[YAML](http://yaml.org/)** - Een data formaat die probeert om de benodigde syntax te minimaliseren. Het wordt veel gebruikt voor de configuratie van systemen en minder in data integratie.
* **[Protocol Buffers](https://developers.google.com/protocol-buffers/docs/overview)** - Een data formaat ontwikkelt  door Google.
* **[AXON](https://intellimath.bitbucket.io/axon/)** - AXON staat voor An eXtended Object Notation. Een data formaat voor het vastleggen en uitwisselen van objecten, documenten en data. Het poogt het beste van JSON, XML and YAML te combineren.
* **[MARK](https://github.com/henry-luo/mark)** - MARK is een nieuw data formaat die probeert de voordelen van verschillende oudere formaten, zoals JSON, XML en YAML met elkaar te verenigen. 

Hoewel de bovenstaande formaten in sommige opzichten superieur zijn ten op zichte van gangbare data formaten, ontbreekt het vaak in de ondersteuning van programmeertalen, applicatiesystemen en tools.
    
         
# Middleware

Middleware is software die tussen andere software in staat. Binnen applicatie integratie zijn het de componenten die het berichtenverkeer regelen tussen verschillende applicaties. Het is mogelijk om één middleware component als centraal component tussen alle applicaties te plaatsen. Het is ook mogelijk om meerdere kleinere middleware componenten die decentraal data uitwisselen. 

Veelal is er een combinatie van centrale en decentrale middleware componenten in gebruik. In dit geval ontstaan er schakels van middleware componenten. Dit is soms nodig omdat elke middleware component zijn eigen functie heeft. Een aantal concepten zie je terug bij meerdere type middleware componenten. De meest gangbare type middleware is MOM (Message Orientated Middleware) die data berichten gebruiken voor uitwisseling en verwerking van gegevens. De meeste brokers, gateway, API’s en ESB zijn message orientated middleware.

### Endpoint

Een endpoint is een bestemming waarop data kan worden geplaatst of opgehaald. Voorbeelden van zulke bestemmingen zijn directories, url of een queue.
 
### Quality Of Service
 
De meeste middleware ondersteunen een "quality of service" (QoS). De QoS geeft aan wat de mate van aflevergarantie is. Bekende niveaus zijn:

* Exactly once
* At least once
* Best Effort

Exactly once geeft aan dat er precies één bericht wordt afgeleverd, terwijl het bij At least once kan voorkomen dat een bericht twee keer wordt afgeleverd. Meestal is Exactly once het wenselijke niveau. Dit niveau komt echter wel met een performance trade off. Hoe hoger de QoS des te meer checks het middleware component moet doen om deze garantie te kunnen waar maken. De verwerkingssnelheid is daarom lager.

### Fire/Forget 

Een middleware component kan op verschillende manieren worden aangeroepen. De eenvoudigste is Fire and Forget. Dit betekent dat de producer van de data het databericht verstuurt, maar er verder niets mee doet. Je ziet dit vooral met event-driven systemen. Er is bijvoorbeeld een wijziging aangebracht in een systeem. Een nieuwe taart bijvoorbeeld. Het systeem geeft dit door aan een middleware component en is dan klaar. Wellicht dat de data bij verschillende andere systemen terecht komt, misschien gebeurt er niets mee, misschien gaat het ergens fout. Het versturende kan het allemaal niet schelen. Het kan nog wel zijn dat er bevestiging van middleware komt dat deze het bericht ontvangen heeft, maar er komt geen inhoudelijk antwoord.

### Request/Reply

Bij Request/Reply wordt er altijd een antwoord verwacht. De applicatie die verstuurd kan een officieel bevestiging terug krijgen dat het bericht door de ontvanger is verwerkt. Het kan ook zijn dat de producer van het bericht maar een zeer beperkte aantal gegevens heeft. In dit geval doet hij een verzoek voor meer gegevens en in de response ontvangt hij deze. 

### Synchroon vs Assycnhroon

Er zijn twee manieren waarop berichten worden afgehandeld bij request/reply. Bij synchroon wordt gewacht op het antwoord (response). Je ziet dit vooral bij webapplicaties. Iemand drukt op een website op de knop betalen, het bericht gaat naar de backend en als de betaling voldaan is gaat er een reply bericht terug. De gebruiker heeft de taart betaald.

Bij asynchroon wordt er niet gewacht op de antwoord. Stel je wilt weten waar de taart het goedkoopste is en surft naar een vergelijkingssite. Deze website doet een verzoek bij drie verschillende externe partijen. Wellicht krijg de website geen antwoord of niet snel genoeg antwoord van de eerste, maar wel van de tweede en derde. In dit geval kan hij die laatste twee al tonen op de website.

### Transacties

Een transactie geeft aan dat een bewerking in zijn geheel moet worden uitgevoerd. Stel een data bericht gaat langs meerdere middleware componenten tot dat deze bij de consumer komt. Het geheel wordt dan beschouwd als één transactie. Kenmerkend is dat als er ergens iets in het proces fout gaat, alles weer terug naar het beginpunt wordt hersteld. Net als een hoge quality-of-service kan transactionele integratie veel resources vergen.

### Producten

Er zijn honderden software framework, libraries en producten op middleware gebied. Een bekende lijst [Capterra Integration Softare](https://www.capterra.com/integration-software/). Deze lijst bevat zowel bekende product suites tot kleine tools die zijdelings met data integratie te maken heeft. Het geeft wel een goed beeld van de hoeveelheid software in de markt. In de komende hoofdstukken worden er verschillende voorbeelden geven van software projecten bij een bepaalde middleware component. Soms is lastig te bepalen omdat er soms overlap van functionaliteiten zijn. 


# Technische integratie

Technische integratie bevat middleware componenten die data transporteren zonder zich met de inhoud bezig te houden.

## RPC

Remote procedure calls zorgen dat systemen een externe (remote) functie laten uitvoeren. Doordat systemen elkaars processen uitvoeren, is er sprake van integratie tussen meerdere systemen. Dit is eigenlijk de traditionele manier om systemen met elkaar te integreren. Een RPC call wordt geïnitieerd door een client die een functie op een remote server aanroept en uitvoert. Hierbij kunnen er ook parameters en data worden meegestuurd. In moderne varianten wordt vaak gebruik gemaakt van XML of JSON. In tegenstelling van het uitvoeren van processen binnen een systeem, kan een procedure vastlopen omdat het externe systeem tijdelijk niet beschikbaar is of te langzaam is.

Voorbeelden: 

* [Apache Avro](https://avro.apache.org/)
* [CORBA](http://www.corba.org/)
* [Dubbo](http://dubbo.incubator.apache.org/en-us/)
* [Microsoft .Net Remoting](https://en.wikipedia.org/wiki/.NET_Remoting)
* [RMI](https://en.wikipedia.org/wiki/Java_remote_method_invocation)
* [TARS](https://github.com/TarsCloud/Tars)

## Gateway

Een gateway is een doorgeefluik tussen twee applicaties. Het knoopt verschillen transportprotocollen aan elkaar en zorgt voor uitwisselen van berichten. Je zou het kunnen vergelijken met de functie van een kraan op een overslagplaats in de haven. 

### File gateway

In de simpelste vorm is een file gateway een adapter tussen twee componenten. Een adapter zal meestal actief een bericht ophalen of afleveren. Het wacht tot een bepaalde gebeurtenis en neemt aansluitend actie. Sommige adaptoren worden specifiek geschreven als brug tussen twee componenten. Andere zijn veelzijdig en kunnen allerlei transport protocollen aan. Bijvoorbeeld SFTP, HTTP en JDBC.

**File Management**

In simpele situaties, lage berichten volumes of veel invloed op technologie kan een adapter afdoende zijn. Zodra het aantal adaptoren en berichtvolumes toenemen, ontstaat er de behoefte aan centraal management en monitoring. In dit geval zijn er adapter frameworks of  MFT (Managed File Transfers) nodig. Zij bieden drie functionaliteiten:

1. Ondersteuning voor meerdere protocollen en formaten
2. Centrale configuratie & management
3. Monitoring

Voorbeelden: 

* [Assimbly Gateway](https://github.com/assimbly/gateway)
* [GoAnywhere MFT](https://www.goanywhere.com/managed-file-transfer)
* [Adaptris Interlok](https://www.adaptris.com/interlok.php)
* [GlobalScapeEFT](https://www.globalscape.com/managed-file-transfer)
* [MoveIT](https://www.ipswitch.com/moveit)
* [Axway](https://www.axway.com/en/products/managed-file-transfer)
* [Seeburger](https://www.seeburger.com/nl/solutions/managed-file-transfer/)

Bij kleine bedrijven is deze oplossing voldoende, bij grote bedrijven is dit één van de componenten in combinatie met andere. 

### API Gateway

Een API Gateway ontkoppelt API's. Al het verkeer tussen de API of eenvoudigweg het aanroepen van API's gaat langs deze gateway. De API Gateway zorgt daarbij voor security, load balancing, caching en throtteling. Meer over het onderwerp API's is te vinden in het laatste hoofdstuk van dit deel. 
 	
Voorbeelden: 

* [3Scale](https://www.3scale.net/tag/api-gateway/)
* [Amazon API Gateway](https://aws.amazon.com/api-gateway/)
* [Apigee](https://apigee.com/about/cp/api-gateway)
* [Kong Gateway](https://konghq.com/solutions/gateway/)
* [Spring Cloud Gateway](https://github.com/spring-cloud/spring-cloud-gateway)
* [Tyk](https://tyk.io/)

#### B2B Netwerk. 

Een netwerk waar een file en/of API gateway wordt aangeboden tussen organisaties. Meestal worden daarbij standaarden als [HL7](http://www.hl7.org/), [Edifact](https://www.edibasics.com/edi-resources/document-standards/edifact/) en [GS1](https://www.gs1.nl/) gebruikt. 

## Broker

Een broker is een middleware component waarop producers berichten kunnen plaatsen en consumers berichten kunnen ophalen. Een gateway is alleen een doorgeefluik tussen twee componenten. In de management tools van file gateways wordt wel aangegeven hoeveel en naar wie iets gaat, maar niet hoe en wat. Hiervoor kan er een broker tussen worden geplaatst. Het is een belangrijk component die applicaties nog meer van elkaar ontkoppelt. De broker laag zorgt voor een generiek endpoint, een generiek protocol en vaak ook voor caching en buffering van berichten. Je zou het kunnen vergelijken met een distributiecentrum. 

In basis zijn er twee soorten broker endpoints:

* **Queues** – Wachtrijen van berichten
* **Topics** – Endpoint waarop berichten kunnen geplaatst, waar iedereen die geabonneerd is op dit endpoint een kopie van het bericht krijgt.

Hoe een endpoint precies werkt is sterk afhankelijk van de technische implementatie van deze concepten. Voorbeelden zijn:

### JMS Broker

Een JMS broker is een implementatie van de JMS (Java Message Service) API. Deze library heeft ondersteuning voor zowel queues als topics. Omdat er veel integratie platformen in Java zijn gemaakt, zie je JMS Brokers veel terug. Het is een krachtige library, maar wel sterk gebonden aan Java en de implementatie van de broker. Zo heb je altijd een client library nodig om met een JMS broker te koppelen. Dit hoeft niet perse in Java te zijn, maar clients in andere programmeertalen zijn schaars.

Voorbeelden: 

* [ActiveMQ](http://activemq.apache.org/)
* [Anypoint MQ](https://www.mulesoft.com/platform/anypoint-mq-message-queue)
* [Artemis](http://activemq.apache.org/artemis/)
* [FFMQ](http://timewalker74.github.io/ffmq/)
* [Joram](https://joram.ow2.io/)
* [RocketMQ](https://rocketmq.apache.org/)
* [SonicMQ](www.aurea.com)
* [Solace](https://solace.com/)
* [WebsphereMQ](https://www.ibm.com/support/knowledgecenter/en/SSFKSJ_7.5.0/com.ibm.mq.pro.doc/q001020_.htm)


### AMQP Broker

In tegenstelling tot JMS en MSMQ is AMQP geen implementatie, maar een protocol. Het geeft de data formaten aan waaraan een broker of applicatie moet voldoen die dit protocol implementeert. Er zijn daarom ook implementaties en clients in allerlei programmeertalen. AMQP  is over het algemeen wat uitgebreider in de mogelijkheden van queues en topics dan JMS. Voor alle verschillen, zie het artikel [understanding the differences between AMQP & JMS](http://www.wmrichards.com/amqp.pdf)
 
Voorbeelden: 

* [ActiveMQ](http://activemq.apache.org/)
* [QPID BrokerJ](https://qpid.apache.org/components/broker-j/index.html)
* [RabbitMQ](https://www.rabbitmq.com/)

### MSMQ

[MSMQ](https://msdn.microsoft.com/en-us/library/ms711472(v=vs.85).aspx) is een implementatie van message queueing door Microsoft. Het is niet een full-blown broker, maar gebruikt queues (tijdelijke locatie voor opslag van berichten). Het wordt vooral gebruikt binnen Windows en door Bizztalk en .Net applicaties.

Voorbeeld: [Bizztalk](https://www.microsoft.com/en-us/cloud-platform/biztalk)

### MQTT Broker

MQTT is een lichtgewicht broker die van topics uitgaat. Het is ontworpen om zo min mogelijk bandbreedte te gebruiken, waardoor deze broker veelal in gebruik is in IOT. Bijvoorbeeld het verzamelen van data van sensoren.

Voorbeelden: 

* Eclipse [Mosquitto](https://mosquitto.org/)
* [HiveMQ](https://www.hivemq.com)
* [Moquette](https://github.com/andsel/moquette)

Ook ActiveMQ en RabbitMQ hebben ondersteuning voor MQTT

### STOMP Broker

Een STOMP broker implementeert het STOMP protocol (Simple (or Streaming) Text Oriented Message Protocol). Het is vergelijkbaar protocol met HTTP. HTTP is geïmplementeerd bovenop TCP met verschillende acties als GET en POST. Het STOMP protocol is ook bovenop TCP, maar voegt een aantal acties toe die specifiek zijn voor message orientated middleware, zoals SEND en SUBCRIBE.

Voorbeelden: 

* [Stampy](http://mrstampy.github.io/Stampy/)
* [CoilMQ](https://github.com/hozn/coilmq/)
* [Gozirra](http://www.germane-software.com/software/Java/Gozirra/) 

Ook ActiveMQ en RabbitMQ hebben ondersteuning voor STOMP

### Distributed broker

Distribueerde brokers zijn ontworpen, zodat data in topics wordt verspreid over meerdere nodes. Hierdoor zijn gedistribueerde brokers erg schaalbaar en kunnen ze veel data verwerken.

Voorbeelden: 

* [Apache Kafka](https://kafka.apache.org/)
* [Apache Pulsar](https://pulsar.apache.org/)
* [Emittor](https://github.com/emitter-io/emitter)
* [Hermes](https://github.com/allegro/hermes)
* [NATS](https://nats.io/)
* [Nakadi](https://github.com/zalando/nakadi)
* [NSQ](https://nsq.io/)
* [Sandglass](https://github.com/sandglass/sandglass)


### Apache

De Apache stichting ondersteund door grote (software) onderneming levert Open source licenties, Rechtsondersteuning, Hosting enzovoorts. Vaak zijn de project geen kant-en-klare eindproducten, maar frameworks en libraries waar meerdere bedrijven aan werken. Deze software is vaak in backend van bedrijven als Facebook en Google actief. Soms worden door combinatie van meerdere Apache project aangevuld met tooling ook als Enterprise producten aangeboden (Red Hat en Cloudera volgen deze weg).

Veel van technische middleware componenten vallen onder de Apache stichting. Meeste bekende is Apache ActiveMQ (en de beoogde opvolger ActiveMQ Artemis). ActiveMQ is een zogenoemde Multi-protocol broker, zoals in ondersteuning voor eerdere genoemde protocollen al duidelijk is geworden. Apache project zijn vaak open source gedoneerd en gesponsord door grote ondernemingen. Voorbeelden zijn Kafka werd ontwikkelt door LinkedIn, Apache Pulsar door Yahoo en RocketMQ door Ali Baba.


# Functionele integratie

Functionele integratie betreft middleware componenten die data inhoudelijk overbruggen.

## DataFlow

Dataflow is een stijl van integreren gebaseerd op "flow based programming". Deze stijl is bedacht door J. Paul Morrison in de jaren 70. Het gaat uit van een componenten die databerichten verwerken en dynamisch met elkaar kunnen worden verbonden. Elke component fungeert als een blackbox met input en output. Het is daarom een generieke manier van data processing (ook wel stream processing) die voor verschillende data integratie schakels kan worden ingezet.

Zie: https://en.wikipedia.org/wiki/Flow-based_programming

Voorbeelden: 

* [Apache Nifi](https://nifi.apache.org/)
* [Node-Red ](https://nodered.org/)
* [Spring Cloud Data Flow](http://cloud.spring.io/spring-cloud-dataflow/)
* [IOFLO](https://github.com/ioflo/ioflo)
* [Flogo](https://github.com/ioflo/ioflo)

Apache Nifi en Node-Red zijn beide open source projecten. Nifi kent zijn oorsprong bij de Amerikaanse veiligheidsdienst NSA en Node-Red is vanuit IBM ontwikkelt.

## ESB

Enterprise Service Bus is een wat verwarrende term. Het heeft niets met bussen te maken die je neemt naar het station. Het heeft ook niets te maken met USB (Universal Serial Bus). USB zet ons in ieder geval op juiste spoor. Onder een bus wordt over het algemeen data uitwisseling tussen hardware componenten verstaan. Bij een service bus gaat het om uitwisseling van data tussen software componenten. Het idee is dat de bus een aantal standaard services binnen een bedrijf (enterprise) biedt, die vanuit verschillende andere software componenten kan worden aangeroepen. 

Er kunnen ook meerdere services achter elkaar aangeroepen worden. Afhankelijk van de implementatie/software fabrikant, spreekt men dan over processen, routes of flows. Het aantal type services en combinatie van services zijn beschreven in het boek [Enterprise Integration Patterns](https://github.com/vaquarkhan/vaquarkhan/blob/master/integration%20design%20pattern/Addison%20Wesley%20-%20Enterprise%20Integration%20Patterns%20-%20Designing%2C%20Building%20And%20Deploying%20Messaging%20Solutions%20-%20With%20Notes.pdf) van Gregor Hohpe and Bobby Woolf. 

Dit boek bevat 65 patronen, zoals het filteren en verrijken van data. Een voorbeeld is dat het ERP systeem een bericht met artikelgegevens produceert. Dit bericht wordt verrijkt met gegevens uit het marketingsysteem. Bijvoorbeeld dat de taart heerlijk ambachtelijk gebakken is. Vervolgens worden alle artikelen van het type “taart” naar de taartenwebshop gezet. Gezien de webshop een Engels systeem is, worden de naam in het Engels vertaald, bijvoorbeeld artikelnummer wordt articlenumber en artikelomschrijving wordt ArticleNumber.

De term ESB raakt momenteel wat in onbruik. Meestal wordt er momenteel gewoon over Service Bus gesproken of is het onderdeel van data/integratie platform (Bijvoorbeeld Mule Anypoint).

Voorbeelden: 

* [CX Messenger](https://www.aurea.com/library/cx-messenger/)
* [Mule Anypoint](https://www.mulesoft.com/platform/enterprise-integration)
* [Open ESB](http://www.open-esb.net/)
* [Red Hat Fuse](https://www.redhat.com/en/technologies/jboss-middleware/fuse)
* [ServiceMix](http://servicemix.apache.org/)
* [Shuttle ESB](https://github.com/shuttle/shuttle-esb)
* [SAP (Netweaver) PI](https://help.sap.com/doc/saphelp_nwpi71/7.1/en-US/0f/80243b4a66ae0ce10000000a11402f/content.htm?no_cache=true), [Swarm ESB](https://github.com/salboaie/SwarmESB)
* [Talend ESB](https://www.talend.com/products/application-integration/esb-open-studio/)
* [TIBCO ActiveMatrix Service Bus](https://help.sap.com/doc/saphelp_nwpi71/7.1/en-US/0f/80243b4a66ae0ce10000000a11402f/content.htm?no_cache=true)
* [WS02](https://wso2.com/integration/)
* [Websphere Service Bus](https://www.ibm.com/support/knowledgecenter/en/SS7J6S/mapfiles/product_welcome.html)

### ESB Framworks

Speciale vermelding verdienen de frameworks [Apache Camel](http://camel.apache.org/) en [Spring Integration](https://spring.io/projects/spring-integration). Dit zijn frameworks, waarmee je Enterprise Integration Patterns in Java software kan inbouwen. Het dient ook als basis voor verschillende ESB producten. Camel is bijvoorbeeld een basiscomponent voor Apache ServiceMQ, Red Hat Fuse en Talend ESB.


## Functionele integratie gerelateerde software

De volgende componenten zijn componenten die ook bedrijfsbreed worden ingezet en daardoor veel gecombineerd worden met data integratie (meestal Dataflows of ESB) als onderdeel van de functionele integratie:

### BRE

Business Rules Engine voeren geautomatiseerde bedrijfsregels uit. Omdat BRE systemen vaak onafhankelijk werken van applicaties en bedrijfsbreed worden ingezet, is hier veel data verkeer voor nodig. 

### Workflows


### BPM

Business Process Management systemen zijn applicaties die workflows meestal op basis van BPMN notatie uitvoeren. Een workflow is een serie van stappen om bepaalde werkprocessen vast te leggen en te automatiseren. Vaak bestaan die deels uit handmatige en deels geautomatiseerde stappen. Omdat er veel data wordt ingevoerd en verrijkt, zijn er veel data handelingen voor nodig of is het gekoppeld aan middleware, zoals brokers, gateways of een ESB.

Voorbeelden: 

* [Activiti](https://www.activiti.org/)
* [Camunda](https://camunda.com/)
* [jBPM](https://www.jbpm.org/)
* [IBM BPM](https://www.ibm.com/cloud/automation-software/business-process-management?S_PKG=&cm_mmc=Search_Google-_-Hybrid+Cloud_Digital+Business+Automation-_-WW_IBN-_-+software++bpm_Broad_&cm_mmca1=000031IZ&cm_mmca2=10002492&cm_mmca7=9064803&cm_mmca8=kwd-299321881581&cm_mmca9=_k_EAIaIQobChMI_7_3_7mk3wIVyZTVCh18ow2NEAAYAyAAEgL_kvD_BwE_k_&cm_mmca10=292862654093&cm_mmca11=b&mkwid=_k_EAIaIQobChMI_7_3_7mk3wIVyZTVCh18ow2NEAAYAyAAEgL_kvD_BwE_k_|482|535998&cvosrc=ppc.google.%2Bsoftware%20%2Bbpm&cvo_campaign=000031IZ&cvo_crid=292862654093&Matchtype=b&gclid=EAIaIQobChMI_7_3_7mk3wIVyZTVCh18ow2NEAAYAyAAEgL_kvD_BwE)
* [Oracle Unified BPM](http://www.oracle.com/us/technologies/bpm/overview/index.html)
* [Software AG BPM](http://www1.softwareag.com/resources/products/webmethods_process/bpm/overview/default.asp)



### Pipelines


### ETL 

ETL (Extract, Transform and Load) zijn een aantal fases om data geschikt te maken om in een standaard formaat te worden opgeslagen, gecombineerd en geanalyseerd. Meestal is dit data voor een Data Ware House, waarbij data uit verschillende bronnen data wordt verzameld en hier één coherent geheel wordt gemaakt in de database.

Voorbeelden: 

* [Apache Nifi](https://nifi.apache.org/)
* [Apache Flume](https://flume.apache.org/index.html)
* [GETL](https://github.com/ascrus/getl)
* [Mare](https://github.com/mara/data-integration)
* [Streamsets](https://streamsets.com/)

# API

Vrijwel alle grote internetondernemingen, zoals Facebook, Google en Twitter stellen hun functionaliteit beschikbaar via een API (Application Programming Interface). Daarom behandelen we dit onderwerp in een apart hoofdstuk. Bij een API kun je denken dat je eigen twitter account via programmatuur kan benaderen om bijvoorbeeld je tweets via de beschikbare API op te halen. Die data zou je vervolgens weer kunnen opslaan en voor heel ander functionaliteit gebruiken. API's hebben daarom zowel een technisch als functioneel component, die vaak dicht bij applicatie aan zit. Net als simpele point-to-point koppelingen zijn er bij kleinschalige implementaties geen middleware componenten nodig. In een grote omgeving met meerdere API's is er vaak een API Gateway nodig. Bij nog grotere omgeving er sprake een API Management die zaken als toegang en API documentatie regelt.
 
## Wat is een API?

Een API (Application Programming Interface) is een “set of clearly defined methods of communication between various software components. A good API makes it easier to develop a computer program all the building blocks, which are then put together by the programmer”. (Wikipedia)

Het gebruik van API’s is gegroeid vanuit het modulair opzetten van software. Neem bijvoorbeeld een programmeur die een script schrijft om zijn werk te automatiseren. De acties in het script worden eenvoudigweg onder elkaar uitgevoerd. Om sommige acties op meerdere plekken uit te voeren, maakt de programmeur een generieke functie. Al snel blijkt dat deze functie ook in andere scripts gebruikt kan worden. De generieke functies verzamelt hij ten slotte in een library die vanuit allerlei scripts aangeroepen kan worden. In basis is een API ook een library die van verschillende plekken aangeroepen kan worden. 

Een API gaat echter nog een stap verder dan een library. Ten eerste maakt een API een duidelijk verschil tussen functies die publiek toegankelijk zijn en interne functies. Ten tweede abstraheert een API van de implementatie van deze functies door een interface laag er bovenop te leggen. Deze is gericht op de clients die deze functies aanroepen. 
Al in de jaren 70 werden zo API’s in de programmeertaal C gemaakt. In Java is zelfs het maken van een API onderdeel van de taal zelf. Er kleeft echter een sterk nadeel aan API’s van deze programmeertalen. De programma’s die de API’s aanroepen, moeten of in dezelfde taal zijn geschreven of er moet een brug tussen beide programmeertalen worden gemaakt. Zo maakt Sonic gebruik van de Java API JMS (Denk aan queues en topics). De programma’s die deze API aanroept moeten dan of in Java zijn geschreven of gebruiken maken van een bridge (een adapter of een library). 

## Webservices

Een uitweg hieruit is de publieke functies beschikbaar te stellen via het internet. Dit staat meestal bekend als webservices, waarbij het transport via HTTP verloopt. In eerste instantie is gebruik gemaakt van XML om (SOAP) webservices te definiëren, tegenwoordig zijn REST webservices de standaard. In een REST webservice wordt een request (aanroep van de functie) gemaakt op een URI (meestal een HTTP URL). Het response bericht bevat de data als tekst. Een verzameling van REST webservices wordt een REST API genoemd. 

Bij Java is REST Webservices ondersteuning zelfs het belangrijkste punt op de roadmap voor de Java Enterprise Edition . Een update van de JMS API heeft veel minder prioriteit dan de REST API, zodat er  een duidelijke verschuiving plaats vindt van interfacing via JMS middleware naar interfacing via REST. 

 
## Waarom API Management?

Er zijn meerdere manieren om een API op te bouwen. Hetzij in de applicatie zelf, of met behulp van een externe tool of een combinatie van beide. Snakeware maakt bijvoorbeeld gebruik van eerste methode om met behulp van het .Net framework webservices aan te bieden (SOAP/REST). Ook Mendix (SOAP werd vanaf het begin ondersteund en REST is native sinds versie 6) en APEX bieden mogelijkheden om API’s op te bouwen. 

Tegenwoordig hebben de meeste programmeertalen niet alleen ondersteuning voor het aanmaken van een webservice API, maar zelfs mogelijkheden voor het beheer ervan. Het beheer, het API Management, regelt alle zaken rondom de API. Denk hierbij aan publicatie en beheer: 

“API management is the process of creating and publishing API’s, enforcing their usage policies, controlling access, nurturing the subscriber community, and collecting and analyzing usage statistics.” (Wikipedia)
Sonic biedt bijvoorbeeld wel native ondersteuning voor SOAP en REST (via Apache CFX), maar van management is niet echt sprake. Hiervoor bieden ze een aparte API management tool (Intermediary) aan. Deze is bijvoorbeeld bij Lufthansa en British Airways in gebruik. Andere aanbieders van API management platforms zijn IBM en Tibco. Bekende open source spelers op dit gebied zijn Mule, WS02, TYK en Kong. 

API Management zorgt ervoor dat je de regie in het beheer op je interfacing behoudt. Vanuit technisch en beheer oogpunt is het duidelijk waarom je API Management nodig hebt. Je moet immers je omgeving kunnen schalen, maar ook inzichtelijk houden als er iets mis gaat. Er zijn ook nog andere redenen voor API management die in het volgende hoofdstuk aan bod komen. 
 
## Wie doet het API management?

Als je met API’s gaat werken zijn er twee belangrijke vragen: Hoe zijn de API’s opgezet en hoe worden de API’s beheerd? In het begin liggen deze twee zaken heel dicht bij elkaar. Met name bij maatwerkapplicaties, omdat daar makkelijker afspraken over de inrichting kunnen worden gemaakt. Zodra er meerdere API’s ontstaan en er meerdere applicaties op worden aangesloten, wordt het management ervan steeds belangrijker.
Een API bestaat uit een verzameling van functies. Er zullen afspraken gemaakt moeten worden welke functies er worden aangeboden inclusief naamconventies en formaten. Allereerst zal er een besluit moeten worden genomen of de voorkeur ligt de API via SOAP webservices of REST webservices te ontsluiten. Tegenwoordig wordt algemeen geadviseerd om REST te gebruiken, omdat deze een hoop complexiteit vermijd. Een aantal andere best practices zijn:

1. Ontkoppelen van client en server, zodat functionaliteit onafhankelijk ontwikkeld kunnen worden. Dit staat bekend als het HATEOAS principe (https://en.wikipedia.org/wiki/HATEOAS). Het ontkoppelen kan ook via een API gateway (zie bijlage).
2. De API moet opgesteld worden op wat voor de ontvangers makkelijk is. Er zit geen ESB laag tussen, dus het moet makkelijk zijn voor de client die de aanroep doet. Dit in tegenstelling tot een API maken op basis van het datamodel van de database.
3. Duidelijke naamconventies: API moet altijd op dezelfde manier zijn opgebouwd (dus niet addArticle en InsertArticle). Als dit inconsistent is dat leidt dit tot verwarring en zal je dit steeds weer moeten aanpassen.
4. Duidelijke foutmeldingen, zodat ontwikkelaars en beheerders van de client applicatie niet de hele tijd moeten navragen
5. Biedt je XML of JSON? Meestal werken mobiele en webapplicaties met JSON.
6. Gebruik een security API (meestal oAuth) vanaf het begin.
7. Welke acties van REST ga je gebruiken? In hoeverre blijft het read-only (GET)? Een API heeft bij REST een GET. Om de data te inserten zal er ook POST/PUT/DELETE (en wellicht Patch/Head) ontwikkelt moeten worden. Houden we eraan vast dat er voor één type data, maar één bron is die insert/update gebruikt. Zal het niet snel een uitwisseling worden van applicaties die zowel GET als POST  gebruiken?
8. Documentatie van de API. Hoe kunnen Client ontwikkelaars de API onderzoeken.. 
 
Vaak bevatten API Management tools ook een API Gateway. Een gateway is een laag bovenop de API’s die voor generieke ontsluiting van de data zorgt. Dit zorgt ervoor dat een organisatie zelf de regie kan houden, ook al zijn er meerdere API’s van externe leveranciers of standaard applicaties waar geen invloed op is. Naast een gateway gaat het API management over alle zaken rondom de API. Wie krijgt toegang tot de applicatie, wat gebeurt er als er iets mis gaat? Hoe regel je load balancing? De logging, rollback, gebruiksstatistieken etc? Kan de applicatie dit zelf of gebruik je hier een extern tool voor? 

Momenteel vindt de overgrote meerderheid van interfacing plaats via Sonic als middleware. In enkele gevallen wordt er gebruik gemaakt van directe interfaces (db links, scripts). API’s zouden een derde manier van interfacen bieden. Dit heeft voordelen met name bij de ontwikkeling van mobiele en webapplicaties. De eerste vraag die beantwoord moet worden is, gaan we deze manier van interfaces gebruiken? Het is dan niet meer vanzelfsprekend dat de interfacing via Sonic verloopt.

De andere vraag is wie het API Management uitvoert. Gaan we dit intern of extern doen? Bij laatstgenoemde zal je heldere en strikte afspraken moeten hebben over het ontwikkelen en beheren van API’s. Eerst zal dan gecontroleerd en getest moeten worden of de middelen hiervoor toereikend zijn. Als je de regie te allen tijde wilt behouden in het kader van snelheid van beheer, business continuity en flexibiliteit bij het werken met meerdere API’s, dan is het belangrijk de kennis en kunde binnen de organisatie te beleggen en een API Management tool aan te schaffen.  
 
## REST API: Voor- en nadelen

### Voordelen

Één van de belangrijkste voordelen van REST is dat het gebruik maakt van internetstandaarden. Hiermee is het technologie onafhankelijk. Dit maakt het niet alleen onafhankelijk van infrastructuur, maar ook van programmeertalen. Een aanroep kan vanuit een .Net applicatie gedaan worden op een REST API met daarachter een Java applicatie. Omdat de URI via het internet gebruikt kan de hardware resources overal worden geplaatst en opgeschaald. 

Zo zie je dat voor user interfaces een website/webapp de belangrijkste standaard is en voor data interfaces is dit REST. Mendix, dat op de achtergrond simpelweg Java is, heeft bijvoorbeeld bewust gekozen om JMS niet te ondersteunen, maar alleen SOAP en REST (REST is native sinds Mendix 6). Ook bijvoorbeeld Sonic en APEX hebben ondersteuning voor REST. 
REST is ook populair, omdat het in basis een aantal acties bevat, namelijk GET, POST, PUT en DELETE die snel in te bouwen zijn en goed aansluiten bij de database laag. Er kunnen ook meerdere applicaties op dezelfde API aangesloten worden. Meerdere applicaties kunnen bijvoorbeeld een artikel op vragen. Een aanroep is bijvoorbeeld http://example.nl/api/artikel?type=basis. Deze geeft de basis informatie terug. Een andere applicatie kan een uitgebreider verzoek doen. 

Doordat REST één van de belangrijkste manieren van interfacen is geworden, is een andere voordeel betere tooling en samenwerking tussen tools (hoewel sommige zaken nog in de kinderschoenen staan). Deze tools werken meestal ook via het internet, zodat derde partijen hier makkelijk bij kunnen en, via links, zelf ontdekken hoe dit in elkaar steekt.
 
### Nadelen

Net als bij het maken van een database of programma vereist het opzetten van een API veel werk en tuning. Net als bij eerder genoemde technieken, is het verkeerd opzetten later een probleem als zaken niet modulair en consistent zijn. Het nadeel is zelfs nog groter, omdat er meerdere applicaties mee verbonden zijn. Het is geen één op één koppeling, maar de koppeling tussen applicatie en API is wel sterker dan bij bijvoorbeeld interfacing via Sonic.
 “REST does not help you organize things. It forces you to use API supported by server-side library you are using. You can organize your application the same way (or better) when you are using non-REST approach. It all depends on how well you organize and document your application. REST will not magically make your application better.”

REST staat er ook om bekend dat het geen duidelijke definities biedt voor acties en foutcodes. Bijvoorbeeld wanneer je POST en PUT moet gebruiken. Buiten GET, POST, PUT en DELETE zijn er ook andere acties, zoals PATCH en TRACE, maar die zijn vaak niet geïmplementeerd en kan je dus ook niet zomaar gebruiken. Ditzelfde geldt deels ook voor de HTPP code:
“Consider, for example, when we might use the 200 OK response code. Should we use it to indicate the successful update of a record, or should we use 201 Created? It seems we really should use a code like 250 Updated but that code doesn’t exist. And can anyone out there explained to me what 417 Expectation failed really means?” 

Doordat er niet een heel strikte standaard is, levert het opstellen en debuggen meer tijd op. Een ander nadeel is dat een API als webservice weinig meer biedt dan het uitwisselen van data. Voor het loggen, bewerken, caching, bufferen enzovoorts is additionele tooling nodig in de vorm van een API Management platform.

 
### Interfacing: ESB vs API

De voordelen en nadelen van een API zijn in grote mate gelijk aan die van middleware (MQ/ESB). Toch zijn ze conceptueel verschillend. Middleware richt zich op een éénduidige manier van het uitwisselen van berichten. Deze worden in de ESB aangepast aan de ontvanger. Dit gebeurt zowel op inhoudelijk (bericht formaat) als op technisch niveau (protocol, eventueel via adaptoren).

Middleware (ESB) voorbeeld

Bij een API is het internet het technische transport. Bij een update zal de aanbieder van de API (webserivce) de afhandeling verzorgen en bij het opvragen zal de ontvanger dit doen. 
API Management (Gateway) voorbeeld

Dit verschuift ook de manier van interfacen:

“Over the last ten to fifteen years, most of the problems we were trying to solve involved connecting system A to system B. This is integration. The problems most companies are trying to solve today involve time to market for new ideas, and reaching and connecting new devices, new partners, and new market segments.
We need more agility to react to fast-changing conditions. We need visibility.  These aren't integration problems. But, because we have been solving integration problems for years, it is almost muscle memory to try and view today's exposure and consumption problems as yesterday's integration problems.
If you focus on integration, you will sacrifice agility and consumability.”

De verwarring met ESB komt vaak ook omdat er voor API management tools/gateways nodig zijn die ook als een stukje middleware fungeren:

“The reason you're getting the concepts jumbled up is that the vendors are selling them in a package. But they are definitely separate concepts. An API Gateway provides a central access point for managing, monitoring, and securing access to your publicly exposed web services. It would also allow you to consolidate services across disparate endpoints as if they were all coming from a single host. For example let's say you had ten different service endpoints that were all part of a single "suite" of services. Rather than informing consumers of your service to use service1.yourcompany.com for one service and service2.yourcompany.com for another and so forth, you can instead have them all point to api.yourcompany.com/service1 or api.yourcompany.com/service2 and the gateway would be responsible for redirecting the requests to the appropriate endpoints.

An ESB is an internal "Bus" that allows applications and services to communicate with each other in an uncoupled fashion. All applications can hook into the bus and they can receive any message that interests them when published by another application. They can also publish their own messages that another application may listen for and respond to. The applications are not responsible for connecting with each other directly, they publish their messages to the bus and all interested parties listen and react.
Logically the API Gateway is not a replacement for an ESB but rather an enhancement for a service oriented architecture.” (http://softwareengineering.stackexchange.com/questions/264280/differences-between-api-gateways-and-esbs)
 
### API op CRUD applicaties

Een valkuil die je veel ziet is dat je webservice rechtstreeks afleidt vanuit de database. Databases zijn via SQL grotendeels CRUD (Create, Read, Update, Delete) gebaseerd. Dit wordt in veel gevallen rechtstreeks vertaald naar de webservice

"Falling for the trap of thing that it is about crud (database) services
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

[next](https://github.com/skin27/integratie/wiki/proces)
