# Wat is data integratie?

Het Syrische gezin Mohammad is gevlucht naar Nederland. Eenmaal in Nederland moeten zij zelf hun weg vinden. Hoe spreek ik de taal? Wat zijn de wetten en regels? Hoe ga ik met de buren om? Zij doen wellicht een inburgeringscursus, maar ze doen het integreren vooral zelf. Ze passen zich aan de samenleving aan en als er veel ‘vreemden’ zijn, past de samenleving zich vervolgens ook aan de nieuwe mensen aan. 

Als je aan integratie denkt, dan denk je waarschijnlijk aan buitenlanders die integreren in de Nederlandse samenleving. Hoewel hier veel debat en zorgen over zijn, zijn mensen wat integratie betreft heel flexibel. Wanneer we spreken van integratie tussen systemen dan is dit niet zo. Stel je zet programmatuur uit het ene systeem in het andere dan zal het systeem onmiddellijk crashen. Bij programmatuur luistert dit namelijk ontzettend nauw, één vreemd teken kan een applicatie al laten vastlopen. Twee verschillende systemen, bijvoorbeeld AFAS en SAP, kunnen dus niet op magische wijze met elkaar samenwerken. 

Bij data integratie is er daarom altijd een brug nodig. Het kan heel specifiek betekenen dat een extern component geïntegreerd wordt, zodat het als één systeem te gebruiken is. In brede zin spreken we over alle overbruggingstechnieken om data met elkaar uit te wisselen. In dit boek spreken we in brede zin over data integratie. Het belangrijkste kenmerk van deze vorm van data integratie, is dat er altijd sprake is van _dataverkeer_ tussen componenten. Een component is bijvoorbeeld een systeem, applicatie, server, database, url enzovoorts. Als data tussen zulke componenten stroomt, spreekt men in het Engels ook wel over _Data in motion_ of _Data in transit_. Er zijn drie manieren waarop data tussen componenten kan stromen:

1. Versturen

`A --> B`

2. Ophalen

`B <-- A`

3. Interactie

`A <--> B`

 
# Waarom data integratie?

Keren we terug naar het Syrische gezin. Safwan en zijn vrouw wonen in Zaandam. Safwan is jarig en hij is gek op appeltaart. Gelukkig weet zijn buurvrouw Anneke dit en brengt ze er één langs. Wat heeft dit nu met integratie te maken? Ja, de buren hebben contact en de buurvrouw ‘integreert’ de ingrediënten tot een taart? De analogie met data integratie is dat er iets van van A naar B gaat, namelijk de taart:

	Anneke --> Taart --> Safwan

Als de taart in de oven zit, staat de taart stil, maar als Anneke de taart naar de buurman brengt dan is deze onderweg. Zodra de taart bij Safwan op de tafel staat dan is deze weer stil. Bij data integratie gaat er natuurlijk geen taart, maar data van A naar B:

	A --> data --> B

Zolang de data nog in applicatie A is, is de data _in rest_, maar zodra uitwisseling tussen componenten plaats vindt, is er data _in motion_. Gezien applicatie A de data maakt, wordt deze ook wel de producer genoemd en applicatie die ontvangt de consumer.

       Producer --> Data --> Consumer

## Push & pull

Er zijn drie manieren van integreren, namelijk versturen, ophalen en interactie. Anneke kan het initiatief nemen, omdat ze weet dat Safwan appeltaart lekker vindt en brengt de taart naar hem toe. In het geval van sturen spreken we van een push-mechanisme. Het kan ook zijn dat Safwan de taart ophaalt. In dit geval spreken we van een pull-mechanisme. Er kan ook overleg ontstaan, zo kan de buurvrouw vragen of hij van appeltaart houdt, als die bevestiging er is, kan ze taart gaan bakken en een appje sturen als deze klaar is. Safwan kan ten slotte de taart ophalen en de buurvrouw bedanken (als de taart lekker is ten minste).

Nu is er bij mensen iets bijzonders aan de hand. Het zijn sociale wezens. Anneke is op de hoogte van wat Safwan lekker vindt. Bij systemen is dit niet zo. Data overdracht moet geïnitieerd worden. Bij push initieert de producer, bij pull initieert de consumer. 

## Direct vs. indirect

Nu kennen Safwan en Anneke elkaar al erg goed. Ze wonen naast elkaar. Anneke heeft niemand nodig om de taart te brengen. In 10 seconden staat ze voor de deur. En Safwan herkent al haar klopje op het raam. Bij data integratie geldt hetzelfde principe. Stel je hebt twee applicaties in het bedrijf dan kun je die betrekkelijk makkelijk met elkaar verbinden. Je hebt geen extra tools nodig, maar je kunt ze direct met elkaar verbinden.

Maar hoe is het nu met de ingrediënten van de taart? Anneke is niet allerlei boeren langsgegaan om appels, graan en suiker te halen. De graanboeren leveren graan aan de fabrikant die er meel van maakt en die brengt deze weer naar het distributie centrum, waarna een vrachtwagen het tenslotte samen met de appels en suiker bij de supermarkt aflevert. Daar koopt Anneke alle benodigdheden voor de taart. Er zitten dus tussen boer en consument allerlei logistieke schakels. Als dit niet het geval zou zijn, zou je bij wijze van spreken naar de fabriek in China moeten gaan om je iPhone op te halen.

Bij data integratie zijn er zo allerlei schakels bedacht die uitvoerig in deel 2 besproken worden. Dit kunnen zowel schakels op technisch als functioneel niveau zijn. Het centrale punt is dat producer en consumer van elkaar worden ontkoppelt, zodat applicaties een deel van de distributie van data kunnen uitbesteden. 

## Waarom niet gewoon direct?

In 2011 onderzocht het Parool het imago van makelaars. Dat was niet al te best, een snelle jongen in pak op een scooter met te hoge provisies, arrogante houding en gebrekkige kennis. De beroepsgroep is, zo is het idee, eigenlijk overbodig. Tegenwoordig is het imago niet veel beter, maar makelaars worden nog altijd ingeschakeld. In de praktijk is het kopen van een huis toch vaak een emotionele aangelegen. De makelaars leiden dit in goede banen. Ze fungeren als intermediair, in het Engels brokers. Ze kennen de lokale markt, stellen de prijs vast, regelen de administratie enzovoorts. Bij data integratie kun je ook (message) brokers tussen applicaties zetten. En ook hier kan het idee van overhead ontstaan. Uiteindelijk moet toch alleen een bestandje van A naar B?

In de praktijk komt er toch vaak meer bij kijken. Stel applicatie A zet bestanden neer in een map en applicatie B heeft een script die deze bestanden ophaalt en inleest. Het script is speciaal gemaakt voor deze data interface. Dat wil zeggen er is een afspraak gemaakt over de directory, de naam van het bestand en het script converteert het bestand naar iets wat applicatie B begrijpt. In de praktijk worden vaak aan één kant maatwerk geleverd om de systemen op elkaar af te stemmen. 

Al met het al is het de meest intuïtieve weg om van A naar B te gaan in een rechtstreekse lijn. Maar dit is één interface tussen twee applicaties. Als de omgeving slechts een paar applicaties kent die enkele bestanden uitwisselen is hier niets mis mee. Maar wat gebeurt er als het aantal applicaties, koppelingen en het aantal gegevens groeit? 

Hieronder een stuk uit de documentatie van de integratie module [Assimbly](https://github.com/assimbly/gateway/wiki/Rationale-&-Advantages) over de problemen die dan ontstaan:

> When you want to integrate two systems, you soon find out that integration was an afterthought. This is because applications are designed with one main function in mind.

> For example an application created for customer relation management is designed around managing customers. The designer creates a datamodel that matches exactly the needed business functionality. All technological components like the database and code are derived from this main function. Mostly the focus is hereby on one interface: The user interface.
> This is all logical, but what if another application needs some customer related data as well?

> **When it's still easy...**

> A webshop has another function with other business needs. That's why its data model is completely different from the CRM system. Now both have no well-defined data interface, so how do we exchange data?
> What mostly is done that in one of the applications some custom module is created. This module acts as a bridge between the two data models.

> Another aspect is that the data needs to be transported from one application to another. In this case the CRM system could have a daily export to a fileshare on the webshop server. The custom module of the webshop can now import the exported data into its database.

> So one custom module and a fileshare needed to be created, so what the problem?

> **More possibilities**

> In our example we have two systems and one type of message. What when there is another system that manages data like articles and prices. This data should also go to the webshop. But there is also a warehouse management system that needs this data. And the webshop orders should go to warehouse management system and update customer data should go back to the CRM system. All of these data should be sent to an analytics platform.
> With every messagetype, every system, more possibilities arise. In the first example we have only one flow, but in second example we already have 11 flows.

> More systems, more message types mean more possible flows. It's impossible (and just too much work) to create custom modules every time. Besides using file shares aren't safe and don't scale.

Als we bovenstaande opsommen dan ontstaan er de volgende issues:

**1. Interoperabiliteit**

Er zijn tientallen programmeertalen, protocollen en bestandsformaten. Sommige zijn oud en andere zijn nieuw. Het is vaak onmogelijk deze allemaal op elkaar af te stemmen. Gelukkig zijn er enkele protocollen, zoals HTTPS, TCP, FTP die dit vereenvoudigen. Ook zijn er berichts- en dataformaten om gegevens in te transporteren. Maar moet een applicatie die allemaal ondersteunen? De meeste applicaties, zeker de standaardapplicaties, ondersteunen slechts één protocol en dan moet je de rest zelf maar uit zoeken als deze niet matched met de andere kant.
                                                                                                                    
**2. Overzichtelijkheid**

Omdat elke applicatie uniek is met eigen technologie, is het vrijwel onmogelijk om directe koppelingen te standaardiseren. Er wordt telkens een nieuwe verbinding gebouwd. Mensen vertrekken, infrastructuur en het applicatielandschap veranderd. Op gegeven moment is de vraag: Wat is precies verbonden met wat? Dit is ook wel bekend als het spaghetti-probleem.

**3. Afhankelijkheid** 

Bedrijven maken tegenwoordig gebruik van applicaties on premisse. Daarnaast draaien er applicaties in de cloud en zijn ze verbonden met externe applicaties. De ene applicatie kan sneller data verwerken als de andere. Ook kan een applicatie tijdelijk offline zijn. Koppel je direct, dan zijn de gevolgen ook direct zichtbaar.

**4. Schaalbaarheid**

Zodra het aantal uit te wisselen data groeit, wil je modules kunnen bij plaatsen. Zo heb je meer ‘handjes’ om de grotere datastromen te kunnen verwerken.

**5. Veiligheid**

Zeker zodra er berichten met derden via het internet uitgewisseld worden, maar ook binnen de organisatie is veiligheid van belang. Hierin staat concurrentie en soms privacy gevoelige informatie. Hoe veilig is dit via een direct koppeling? Is hier überhaupt wel rekening mee gehouden?

**6. Reactiviteit**

Allereerst zijn er veel gebeurtenissen die kunnen leiden dat een andere applicatie deze data nodig heeft. Er kan iets zijn dat veranderingen detecteert en vervolgens beschikbaar maakt, ook kan degene die iets nodig heeft een verzoek doen of dit beschikbaar is. Er moeten dus mechanismen zijn die reageren op gebeurtenissen. In het verleden, ook in het voorbeeld, is dit niet het geval en worden er met tijdsintervallen gewerkt. 

Naast normale gebeurtenissen (de happy flow), zijn er ook altijd gebeurtenissen die mis kunnen gaan. We hebben al gesproken over systemen die offline kunnen gaan, maar er zijn ook andere gebeurtenissen wat kan gebeuren. Plotseling veel data of data in heel ander formaat als verwacht. Hoe zorg je dan dit niet teveel impact heeft?

**7. Maatwerk**

Om systemen op elkaar af te stemmen is er vaak maatwerk nodig. In het voorbeeld is er een ontvanger van data, maar wat als er nog een paar bij komen. Dan zijn er telkens kopieën nodig. Dit is nog wel te doen, maar elke ontvanger heeft zijn eigen eisen en wensen die vaak terug te voeren zijn op de functie van de applicatie. Hoe ga je zorgen dat elke applicatie precies datgene krijgt wat nodig heeft. Oplossing is maatwerk, waardoor het langdurige trajecten worden. In de applicatie krijg je dan vaak logica van andere applicaties.


# Technische integratie

Er zijn veel oplossingen om goederen te verplaatsen. Dit kan bijvoorbeeld per vliegtuig, trein of schip. Ook hebben we kranen en vorkheftrucks om goederen op de vervoersmiddelen te plaatsen. Kenmerkend is dat ze niets met de inhoud van de goederen doen, ze verplaatsen het alleen maar en zorgen dat de afstand wordt overbrugd. Kortom een _transportmiddel_. 

Transportmiddelen zijn vrij praktisch. Je kunt namelijk pakketjes in de zee gooien, maar de kans is groter dat het zinkt dan dat het op de plaats van bestemming komt. Een containerschip vaart netjes de oceaan over van Singapore naar Rotterdam. In de haven vindt er overslag plaats, de goederen blijven dan tijdelijk in een magazijn tot dat het op de uiteindelijke plaats van bestemming komt.

Als er niets met de inhoud van data gebeurt dan spreken we van technische integratie. Er wordt gezorgd dat data van A naar B komt. Net als dat er tussen Singapore en Rotterdam een grote oceaan ligt, zijn er tussen applicaties ook vaak barrières. Er zijn namelijk enorm veel technologieën om een applicatie te maken. Gelukkig zijn er allerlei protocollen bedacht die dit overbruggen. Een bekende is FTP (File Transfer Protocol). Als applicatie A een bestand neerzet op een FTP directory, kan een andere applicatie daar de data ophalen. De barrière is geslecht.

Technische integratie is echter niet altijd zo eenvoudig. Stel applicatie A is een legacy systeem wat op een AS400 platform draait. Elke nacht om 1 uur zet het duizenden bestanden klaar in een FTP directory. Applicatie B is webapplicatie in de cloud. Hoe gaan deze nu data met elkaar uitwisselen?

Nu is het zo dat applicatie A berichten op een FTP locatie kan neerzetten. Daarentegen biedt applicatie B een REST API aan. Er zijn dus wel integratieprotocollen beschikbaar, namelijk FTP en REST (HTTP), maar deze matchen niet. Er is dan een extra integratie module nodig. Denk bijvoorbeeld aan de kraan die containers van het containerschip op de havenkant plaatst. Daar worden ze vervolgens tijdelijk opgeslagen, waarna ze weer verder wordt vervoerd door een vrachtwagen. 

Bij data integratie kan een module tussen applicatie A en B worden geplaatst:

`A (FTP) --> Integratie Module (Adapter) --> B (HTTP)`

Deze module is de brug tussen de twee protocollen, zodat de applicatie toch gegevens kunnen uitwisselen. Deze functionaliteit wordt vaak een adapter genoemd. In dit geval FTP naar HTTP adapter. Nu zet de applicatie de bestanden ’s nachts in één keer neer. Wat als de ontvangende applicatie even niet beschikbaar is of de bestanden niet zo snel kan verwerken. In dit geval kan er een buffer tussen worden (tijdelijke opslag) worden geplaatst:

`A (FTP) --> Integratie Module (Adapter) --> Integratie Module (Buffer) --> Integratie Module (Adapter) B (HTTP)`

Net als bij logistieke distributie kunnen er meerdere schakels tussen producer en consumer worden geplaatst.

 
# Functionele integratie

Wanneer de goederen de haven binnenkomen, dienen ze eerst worden geklaard door de douane. De douane kijkt of alle papieren in orde zijn en of dit overeenkomt met de goederen. Ze houden zich dus echt bezig met de inhoud van de goederen. Bij functionele integratie is dit altijd het geval. Dit kan net als de douane een controle zijn: Is de data volledig? Is het formaat volgens afspraak geleverd? Het kan ook een stap verder gaan. Bijvoorbeeld door data aan te vullen of weg te laten. Als de douane iets met inhoud doet, is het meestal in overtreding. Bij functionele integratie is het meestal de bedoeling. Het gaat namelijk om het overbruggen van functionaliteit.

Er zijn veel manier van functionele integratie, zoals

* Filteren
* Splitsen
* Converteren
* Verrijken
* Transformeren
* Valideren
* Routeren

## Filteren en splitsen

Bij filteren worden bepaalde data weg gefilterd. Bij filteren worden soms velden met of zelfs het gehele bericht met een bepaalde inhoud niet doorgestuurd. Denk bijvoorbeeld aan artikelberichten van een supermarkt. Één van de ontvangers zijn weegschalen. Er kan een filter op het bericht dat alleen type artikelen voor weegschalen doorgestuurd hoeft te worden.

Bij splitsen wordt één bericht in meerdere opgesplitst. Dit kan zowel vanuit technisch en functioneel oogpunt gebeuren. Een is dat verstuurder meerdere artikelen in één bericht plaatst, maar de ontvanger van één artikel per bericht uit gaat. In dit geval kan het worden opgesplitst. 

## Verrijken en converteren

Data berichten kunnen geconverteerd en verrijkt worden. Converteren betreft de omzetting van een data formaat naar een specifiek andere formaat. Bijvoorbeeld een XML naar JSON. Zie ook https://github.com/assimbly/docconverter

Een verrijking betekent dat data met aanvullende data van een extern systeem wordt voorzien. Bijvoorbeeld verstuurd applicatie A een bericht met artikeldata naar applicatie B. Het bericht bevat 95 % van de gegevens, maar mis je nog data die in een applicatie C staat. Het is mogelijk twee berichten naar de ontvanger sturen. Dus één bericht met data van applicatie A en één bericht van applicatie C, waarna applicatie B deze zal moeten samenvoegen. Je kunt ook het bericht van applicatie A verrijken met extra data van applicatie C. In dit geval krijgt applicatie B één compleet bericht. 

Er kleeft wel een risico aan deze vorm van data integratie. Stel er komt nog een vierde applicatie D bij die alleen maar wat gegevens van applicatie A nodig heeft. Nu kan het zijn dat als de verrijking niet mogelijk is, omdat bijvoorbeeld applicatie C niet beschikbaar is. Nu krijgt applicatie B (en wellicht zelfs applicatie D) geen data.

## Transformeren en valideren

Bij transformeren worden de structuur en inhoud omgezet naar een andere structuur en inhoud. Dit kan technisch redenen hebben (ontvanger verwacht alle velden in hoofdletters en andere volgorde), maar ook inhoudelijk (ontvanger verwacht andere structuur en benamingen).

Bij valideren wordt gecontroleerd of een bericht geldig is. Meestal wordt eerst een schema opgesteld die een bericht bepaalde structuur en eisen aan velden geeft. Als een bericht niet aan deze eisen voldoet, wordt het meestal niet afgekeurd en niet verder doorgestuurd.

## Routeren

Een bericht routeren is de route bepalen van een bericht. Bijvoorbeeld berichten van type X worden gestuurd naar applicatie C en D, maar type Y ook nog naar applicatie E.


# Integratie platform

Net als er niet alleen één vervoersmiddel is voor alle logistieke vraagstukken, is er niet één integratie component die de oplossing is voor alle integratie vraagstukken. Er zijn wel integratie componenten die als product in de markt worden gezet, maar dat is vaak maar één schakel in de totaaloplossing. Vaak zie je dat zulke producten samengevoegd worden tot een productie suite. Zo'n totaaloplossing noemen we een integratie platform.

Een integratie platform is dus een verzamelnaam voor een platform waarmee integratievraagstukken kunnen worden opgelost. Dit kunnen zowel technische als functionele integratie vraagstukken zijn. Vaak zie je dat bij een volwassen platform meerdere middleware componenten worden aangeboden. Wat deze meeste platformen kenmerkt, is dat het zowel middelen voor het maken van integraties (design time) als het draaien van integraties (run time) bevat. Toch is integratie platform een breed begrip, welke componenten en technieken er worden gebruikt is erg verschillend. Deze combinatie is vaak wat een integratie platform uniek maakt en onderscheidt van de concurrenten.

Integratie bestaat uiteraard al zolang er systemen zijn, maar echte integratie platformen zijn opgekomen met het ontstaan van applicatielandschappen. De eerste integratieplatformen zijn vooral gecreëerd door software bedrijven die commerciële software maakten. Hier zie je al in de jaren negentig een beweging toe. Bedoeld om voornamelijk on premisse in een applicatielandschap te draaien. Gezien de lange tijd dat ze bestaan, hebben ze componenten voor een veel tal aan integratievraagstukken met goede ondersteuning aan technologieën en protocollen.

Later ontstonden er ook open source alternatieven. Deze waren lange tijd niet op het niveau van andere open source projecten, zoals die al bestonden voor besturingssystemen (bijv. Linux) of open source databases (bijv. MySQL). Meestal betrof het één specifiek middleware component, zoals een adapter of een broker. Het waren nog niet echt platformen. De laatste vijf jaar zie je dat je dat er verschillende open source spelers zijn die goede platformen aan bieden (Denk aan Mule, Red Hat, WS02 en Talend). 

Een andere beweging is het integratieplatform als cloud oplossing. Dit is beter bekend onder de naam iPaas (integration platform as a service). Vooral bij bedrijven die een cloud strategie hebben, zie je dat deze platformen aan populariteit winnen.


### technical deep dive

Nu is het tijd voor de technische deep dive. We zoomen daarbij eerst in op de kleinste eenheid: data (deel 2). Vervolgens zoomen we weer uit naar middleware (deel 3). Aan het einde zou je je in elke integratiediscussie kunnen mengen.

[next](https://github.com/skin27/integratie/wiki/concepten)
