Aan het begin van het boek, schreven we altijd systemen niet op magische wijze data met elkaar kunnen delen. Mensen zijn al veel flexibeler. Denk maar aan volgende video's

<html>
<div align="center">
  <a href="https://www.youtube.com/watch?v=GErEbUXCpiM"><img src="https://img.youtube.com/vi/GErEbUXCpiM/0.jpg" alt="IMAGE ALT TEXT"></a>
</div>
</html>

Er staan geen verkeersborden of verkeerslichten iedereen rijdt gewoon langs elkaar heen. En dit gaat meestal op magische wijze goed. Nou ja, bijna dan. Er bestaan evenveel filmpjes op YouTube waarbij het dan ook net fout gaat. Het punt is natuurlijk dat we op magische wijze data tussen applicaties willen laten stromen. 

## Bionics

In het dierenrijk zijn ze wat dit betreft al verder. Bijen vliegen in zwermen door elkaar heen zonder elkaar ooit te raken. Met behulp van [bionics](https://en.wikipedia.org/wiki/Bionics) proberen ingenieurs nu drones op dezelfde te laten vliegen en samen te werken. In de logistieke sector zijn er experimenten die voertuigen, zoals auto's en vrachtwagen, met elkaar laten communiceren, waardoor het video van een Indiaas kruispunt ook in andere landen een alledaags verschijnsel wordt. En zonder ongelukken natuurlijk.

## Zeecontainers

Twee andere analogieën die tegenwoordig veel worden gebruikt zijn containers. Containers ontkoppelen bijvoorbeeld de goederen van het transportmiddel en standaardiseren het formaat. Een container of deze nu op een containerschip, een vrachtwagen of een trein, ze hebben allemaal dezelfde afmetingen. Van de buitenkant weten we niet wat er in zit. In data integratie hebben data formaten al enigszins deze functie. Maar het gangbare binnen software is natuurlijk [Docker](https://en.wikipedia.org/wiki/Docker_(software)) containers. Docker heeft een lichtgewicht laag (die in seconden is te starten), zodat dezelfde docker container over werkt, in plaats van 'het werkt op mijn computer'. Het is ook geen wonder dat in analogie met de eerdere analogie van een zwerm bijen en Docker cluster wordt vermarkt onder de term Docker Swarm.

## Lego

Een analogie die al langer in software wordt gebruikt is de van lego. Lego laat je met eenvoudige bouwstenen complexe constructies bouwen. Uiteraard beginnend met instructies, maar ten slotte creatieve manieren om iets nieuws vinden. Uiteraard zit er ook een andere kant aan. Immers een beperkte set bouwblokken en materialen beperkt ook en het lastig te vertalen naar zaken in praktijk. 

# Flexibele Data integratie

We hebben Docker al genoemd, maar daarnaast vinden er nog een aantal ontwikkelingen plaats die een meer flexibele en intelligentere manier van data integreren mogelijk maakt in de toekomst.

## Hybrid cloud

Hybrid cloud is een applicatielandschap die van mix van omgevingen gebruik maakt om de applicatie te hosten. Bijvoorbeeld on premisse, private cloud and public cloud (AWS/Azure). Dit biedt meer opties waar applicatie en business functionaliteit wordt uitgevoerd, maar brengt voor data integratie wel uitdagingen met zich mee. Ten eerst afhankelijker van meerdere netwerken en meer security barrières. Een feit is dat hybrid cloud een gangbaar is geworden en data integratie hier mee om moet kunnen gaan.

## Low-Code

Low-code ontwikkel omgeving proberen bij de creatie van applicatie, de code zoveel mogelijk te minimaliseren. Vaak ligt de nadruk bij modeleren en het maken van grafische user interfaces. Zulke omgevingen zijn ook wel bekend onder de naam Rapid Application Development of Model-Driven development. Idee is natuurlijk dat je sneller, dichter bij de business en meer gestandaardiseerd applicaties kan creëren. Bedrijven als Outsystems en Mendix hebben goede resultaten geboekt om hiermee mobiele/webapplicaties te bouwen. Low-code omgevingen zijn vaak te beperkt om integratie modules of data interfaces mee te bouwen. Toch zie je dat de concepten van een meer high-level manier van integreren belangrijker wordt. Voorbeeld is bijvoorbeeld Apache NiFi waar je in de browser data flows moduleert en de eigenschappen configureert. Low-code integratie.

## Containerization & Serverless

We hebben Docker al meerdere keren besproken. Docker is een goede basis bouwblok om integratie module als microservices te bouwen. Je kan modules hebben die technisch integratie (gateway/brokers) vervullen en modules die functionele integratie vervullen (DataFlow/ESB/API). Het idee is dat deze modules in a cluster, zoals Docker Swarm of nog populairder [Kubernetes](https://en.wikipedia.org/wiki/Kubernetes) worden opgenomen. Er zullen dus applicatie modules in het cluster zijn en integratie modules. Door middel van infrastructure-as-a-service en service discovery worden nieuwe modules automatisch opgenomen in het cluster. Op de applicatielaag is deze [serverless](https://en.wikipedia.org/wiki/Serverless_computing). De IT'ers die met deze modules werken weten niet wat voor hardware er achter zit. Deze kan automatisch schalen. Het kan nog een stap verder gaan door ook op software niveau automatisch integratie modules/schakels er tussen en bij te plaatsen.

## Standaardisatie en data knooppunten

Een andere beweging is verdere mate van standaardisatie van data formaten. Denk hierbij aan HL7, GS1, Arts en dergelijke. Hier zijn het voornamelijk standaardisatie organisaties die uitwisseling willen vergemakkelijken. In de praktijk zijn er vaak zoveel mogelijkheden, zodat een standaard die door een sector gedragen wordt nog lijvig is en daar ook lastig te implementeren. Binnen standaardisatie van formaten is er ook niet veel standaardisatie tussen formaten of enigheid of de bouwblokken. Wel zie je dat bedrijven en instellingen hier op inspreken en als knooppunten fungeren. Denken aan wigo4it en stichting inlichtingen bureau voor gemeentes of verwerkers van EDI berichten.

## Quic

Het internet is oorspronkelijk ontwikkelt bij de Amerikaanse defensie. Doel was een robuust decentraal netwerk te bouwen die nog steeds werkt, als een deel uitvalt bijvoorbeeld bijvoorbeeld door een aanval of door een aanslag. Deze is oorspronkelijk opgebouwd op basis van het TCP protocol. Dit protocol breekt data op in kleine pakketten die door meerdere netwerklagen gaan en zet deze bij de client weer bij elkaar. Deze data pakketten kunnen dynamisch meerdere routes afleggen tot het geconsumeer wordt. Bovenop het TCP is later HTTP protocol gebruikt om websites te draaien. Inmiddels is dit zo gegroeid dat het tegen de beperkingen aan loopt. Er is daarom behoefte aan veiliger en robuuster internet. Deze zijn iniatieven op het TCP protocol te vervangen door het QUIC protocol en HTTP door HTTP/3. Nu is dat een boek op zich, wat overigens al geschreven is en [hier](https://http3-explained.haxx.se/en/) te lezen is. Wel is de verwachting dat toekomstige integratie modules, zoals brokers, van Quic gebruik gaan maken.

Daarnaast is het de vraag of het idee van robuuste datapakketten die via verschillende routes op plaats van bestemming komen, ook in de applicatielaag kan worden verwezenlijkt. Dus als één integratiemodule niet kan worden bereikt dat deze door een andere module kan worden verwerkt.

## Streaming en Reactive

We kennen streaming voornamelijk van streaming media en diensten als Netflix. Hier hoef je niet eerst de media te downloaden voor het te consumeren. Bij integratie gaat het om een stroom van data die al geconsumeert (en gebruikt wordt) voordat het geheel is binnen. Deels kan dit al worden bereikt door data in kleine gedeeltes op te delen en op basis van events te triggeren.

# Het ideaal plaatje

Er is natuurlijk geen ideaal plaatje, omdat die vaak van de use case afhankelijk is en de realiteit weerbarstig is. Toch kan een ideale integratie beter verwezenlijkte door de juiste mix van bovengenoemde nieuwe ontwikkelingen. Het is magie.





