# Wat is data integratie?

Als je aan integratie denkt, dan denk je wellicht aan buitenlanders die integreren in de Nederlandse samenleving. Het Syrisch gezin Mohammad moet bijvoorbeeld zijn weg vinden in Nederland. Hoe spreek ik de taal? Wat zijn de weten en regels? Hoe ga ik met de buren om? Zij doen wellicht een inburgeringscursus, maar ze doen het integratie vooral zelf. Ze passen zich aan de samenleving en als er veel ‘vreemden’ zijn, past de samenleving zich vervolgens ook hieraan aan. 

Hoewel hier veel debat en zorgen over zijn, zijn mensen wat integratie betreft heel flexibel. Wanneer we spreken van integratie tussen systemen dan is dit niet zo. Stel je zet een programmatuur uit het ene systeem in het andere dan zal het systeem onmiddellijk crashen. Bij programmatuur luistert dit zeer nauw, één vreemd teken kan een applicatie al laten vastlopen. Twee verschillende systemen, bijvoorbeeld AFAS en SAP zullen dus niet automagisch kunnen laten samenwerken. 

Bij data integratie is er daarom altijd overbrugging nodig. Nu kan dit heel specifiek betekenen dat er een vreemd component geïntegreerd, zodat het als één systeem te gebruiken. In brede zin spreken we over alle overbruggingstechieken om data met elkaar uitwisselen. In dit boek spreken we in brede zin over data integratie. Het belangrijkste kenmerk van deze vorm van data integratie, is dat er altijd sprake is van **dataverkeer** tussen componenten. Een component is bijvoorbeeld een systeem, applicatie, server, database, url of locatie. Als data tussen zulke componenten stroomt spreekt men in het Engels wordt ook wel over _Data in motion_ of _Data in transit_. Er zijn drie manier waarop dat kan stromen:

1. Versturen

A --> B

2. Ophalen

B <-- A

3. Interactie

A <--> B

 
# Waarom data integratie?

Keren we terug naar het Syrisch gezin. Safwan en zijn vrouw wonen in Zaandam. Safwan is jarig. Hij is gek op appeltaart. Gelukkig weet de buurvrouw Anneka dat en brengt ze er één. Wat heeft dit nu met integratie te maken? Ja, de buren hebben contact en de buurvrouw ‘integreert’ de ingrediënten tot een taart? De analogie met data integratie is dat er iets van van A naar B gaat, namelijk de taart

	Anneke --> Taart --> Safwan

Als de taart in de oven zit, staat de taart stil, maar als Anneke de taart naar de buurman brengt dan is deze onderweg. Zodra deze bij Safwan op de tafel staat dan is deze weer stil.Bij data integratie gaat er natuurlijk geen taart, maar data van A naar B:

	A --> data --> B

Zolang data bij applicatie A is, is de data in rest, maar zodra uitwisseling met een extern component is er sprake van data in motion. Gezien applicatie A de data maakt, wordt deze ook wel de producer genoemd en applicatie die ontvangt de consumer.

       Producer --> Data --> Consumer

In het eerst hoofdstuk zijn drie integreren besproken, namelijk versturen, ophalen en interactie. Of Anneke neemt het initatief, omdat ze weet dat Safwan het lekker vindt. Zij brengt de taart naar hem. In het geval van sturen spreken we van een push-mechanisme. Het kan ook zijn dat Safwan zijn buurvrouw vraagt om taart en deze komt ophalen. In dit geval spreken we van een pull-mechanisme. Er kan overleg ontstaan, zo kan de buurvrouw vragen of hij van appeltaart houdt, als die bevestiging is dan kan ze taart bakken en brengen en ten slotte kan Safwan de buurvrouw bedanken.

Nu is er bij mensen iets bijzonders aan de hand. Het zijn sociale wezens. Anneke is op de hoogte van wat Safwan lekker vind. Bij systemen is dit niet zo. Data overdracht moet dus of dit nu push of pull is geïnitieerd worden. Bij push initieert de producer, bij pull initieert de consumer. 

Nu kennen Safwan en Anneke elkaar erg goed. Ze wonen naast elkaar. Anneke heeft niemand nodig om de taart te brengen. In 10 seconden staat ze voor de deur. Bij data integratie geldt hetzelfde principe. Stel je hebt twee applicaties in het bedrijf dan kan je die betrekkelijk makkelijk met elkaar verbinden. Je hebt geen extra tooling nodig, maar kan met directe koppeling met elkaar verbonden.

Maar hoe is het nu met de ingrediënten van de taart? Anneke is niet allerlei boeren langsgegaan om appels, graan en suiker te halen. De graanboeren leveren graan aan de fabrikant die er meel van maakt die brengt deze weer naar distributie centrum en die tenslotte in de supermarkt. Daar koopt Anneke de benodigdheden voor de taart. Er zitten dus tussen boer en consument allerlei logistieke schakels. Als dit niet het geval, zou je bij wijze van spreken naar de fabriek in China moeten gaan om je iPhone op te halen.

Bij data integratie zijn er zo allerlei schakels bedacht die uitvoerlijk in deel 2 worden besproken. Belangrijk om hier mee te nemen is dat producer en consumer van elkaar worden ontkoppelt, zodat ze een deel van de distributie van data kunnen uitbesteden. Dit kan zowel op technisch als functioneel niveau
 
## Whatsapp

Messaging dat is toch Whatsapp? Ja, instant messaging is een vorm van messaging die iedereen kent. Het werkt op magische wijze. Je typt een paar regels, zet er wat smiley’s bij. Vervolgens krijg één of meer vrienden het bericht. Je ziet dat het bericht is aangekomen en ten slotte als de vinkjes blauw worden dat je bericht is gelezen. Heel veel consumenten populaire internetplatformen berusten op het feit dat er data wordt uitgewisseld, of dit nu Instagram, Twitter of Facebook. Één kant creeërt de data en de andere kant consumeert deze. Dit is een simpel principe en als deze begrijpt, begrijp je ook het basisprincipe van messaging bij bedrijven. 

Toch is het omgekeerde vaak het geval. Bij bedrijven draait alles om applicaties. Gebruikers hebben een interactie met applicaties en de integratie blijft ontzichtbaar. Tel daar bij om dat het bij integratie de technieken die erachter spelen aan bod komt en dan wordt het een ver van bed-show. 

Laten we dan eerst maar terug gaan naar het Whatsapp voorbeeld. Jan Koum, oprichter van Whatsapp, ging in 2007 weg bij Yahoo! met vierhonder duizend dollar op zak. Na rondgereisd te hebben, frisbee te hebben gespeeld en het geld langzaam minder werd, besloot hij te solliciteren bij Facebook, maar werd uiteindelijk afgewezen. Toen Apple bij de tweede versie met de appstore kwam, besloot hij een eigen bedrijf op te richten. Hij richtte zich in eerste instantie op push berichten en pas in de tweede versie 2.0 voegde hij het messaging element toe. Terwijl hij op een gegeven moment op voedselbonnen leefde begon het aantal gebruikers rap te groeien, waardoor uit Yahoo! collega’s in zijn bedrijf investeerden. Uiteindelijk groeide whatsapp uit tot het instant messaging bedrijf met sinds 2016 meer dan een miljard gebruikers. Hij verkocht zijn bedrijf aan Facebook voor 19 miljard dollar twee jaar eerder. 

Natuurlijk steekt “time-to-market” een grote rol, maar ook de technologische keuzes en de er architectuur wat het tot een succes maakte. Ten eerste besloot Jan om Erlang als programmeer taal te kiezen. Niet één van de meest populaire, maar deze kenmerkt zich in hoge mate van concurrency, high availibility en fault-tolerancy. Functies worden niet na elkaar, maar gelijktijdig aangeroepen en als de één niet werkt heeft dat geen invloed op de andere processen. Hierdoor bleef het schalen bij de grote gebruikersgroei, terwijl niet plotseling veel meer server aangeschaft hoefde te worden. Sallient detail is dat Facebook daarom in het begin ook veel Erlang gebruikt (uiteindelijk is het ook messaging), maar andere technologie ging gebruiken omdat er onvoldoende gekwalificeerde gebruikers te vinden waren.

Daarnaast gebruikte Whatsapp het XMPP (Extensible Messaging and Presence Protocol) protocol. Dit is een protocol gebaseerd op XML, dit was indertijd al een bewezen en goed ondersteunde open standaard.  Kenmerkend is dat gedecentraliseerd (er is geen centrale server, maar veel servers die als nodes fungeren). 
 
 
“What protocol is used in Whatsapp app? SSL socket to the WhatsApp server pools. All messages are queued on the server until the client reconnects to retrieve the messages. The successful retrieval of a message is sent back to the whatsapp server which forwards this status back to the original sender (which will see that as a "checkmark" icon next to the message). Messages are wiped from the server memory as soon as the client has accepted the message”
De stap naar bedrijfsintegratie is nu een stuk makkelijker te maken. Ook bij bedrijven is er vaak sprake van message-orientated-middeware die concurrent, high available en fault tolerant en decentraal is. De message-orientated middleware zorgen voor de afhandeling van berichten, verschil is dat het niet om berichten tussen mensen op hun mobiel, maar om berichten tussen systemen op servers gaat. De belangrijkste verschillen zijn:

1. Er zijn een stuk meer type clients die niet op elkaar afgestemd zijn.
2. De servers kunnen niet als mensen berichten interpreteren, maar moeten in een gestructureerd formaat worden opgestuurd.

De uitdaging van message-orientated middleware, ofwel een integratieplatform is deze hordes te overwinnen. 



http://www.ijcset.com/docs/IJCSET16-07-07-015.pdf
https://stackoverflow.com/questions/19640703/what-is-the-technology-behind-wechat-whatsapp-and-other-messenger-apps
 

## Waarom niet gewoon direct?

In 2011 onderzocht het Parool het imago van makelaars. Dat was niet al te best, een snelle jonge in pak op scooter met te hoge provisies, te arrogant, gebrekkige kennis. De beroepsgroep  is zo is het idee eigenlijk overbodig. Tegenwoordig is het imago niet veel beter, maar makelaars worden nog altijd inschakelt. In de praktijk is het kopen van een huis toch vaak een emotionele aangelegen. De makelaars leiden dit in goede baan. Ze fungeren als intermediair, in het Engels brokers, kennen ze lokale markt, stellen ze de prijs vast, regelen administratie enzovoorts.
Ook bij message brokers kan het idee van overhead onstaan. Uiteindelijk moet toch alleen een bestand van A naar B. 

 

Slechts een eenvoudige verbinding. Applicaties kunnen niet op magische wijze teleporteren. In de praktijk komt er toch meer bij kijken. Stel applicatie A zet bestanden neer in een map en applicatie B heeft een script deze bestanden ophaalt en inleest.
 
Het script is speciaal gemaakt voor deze data interface. Dat wil zeggen er is een afspraak gemaakt over de directory, de naam van het bestand en het script converteert het bestand naar iets wat applicatie B begrijpt. In de praktijk worden vaak aan één kant maatwerk geleverd om de systemen op elkaar af te stemmen. 

Al met het al is het de meest intuïtieve weg om van A naar B te gaan in een rechtstreekse lijn. Maar dit is één interface tussen twee applicaties. Als de omgeving slechts een paar applicaties die enkele bestanden 
Wat gebeurt er als het aantal applicaties, koppelen en het aantal gegevens groeit? Wat gebeurt er als de applicaties veranderen en het applicatielandschap in de tijd evalueert?
Dit mondt uit in de volgende issues:
1)	Interoperabiliteit
Er zijn tientallen programmeertalen, protocollen en bestandsformaten. Sommige zijn oud en andere zijn nieuw. Het is vaak onmogelijk deze allemaal op elkaar af te stemmen. Gelukkig zijn er een aantal protocollen, zoals https, tcp, ftp etc die dit vereenvoudigen. Ook zijn er berichts en dataformaten om gegevens in te transporteren. Maar moet een applicatie die allemaal ondersteunen. De meeste applicaties, zeker de standaardapplicaties, ondersteunen slechts één combinatie en dan moet je de rest zelf maar uit zoeken als die niet matched.
                                                                                                                    Box (Bestand vs Bericht)
2)	Overzichtelijkheid:

Wat is precies verbonden met wat en hoe loopt de interface. Omdat elke applicatie uniek is met eigen technologie, is het vrijwel onmogelijk om directe koppelingen te standaardiseren. Dit is ook wel bekend als het spaghetti-probleem (plaatje).

3)	Afhankelijkheid: 

Bedrijven maken tegenwoordig gebruik  van applicaties in eigen organisatie of eigen stuk in het datacentrum. Daarnaast draaien er applicaties in de cloud en zijn ze verbonden met externe applicaties. De ene applicatie kan sneller data verwerken als de andere. Ook kan een applicatie tijdens offline zijn. Koppel je direct, dan zijn de gevolgen ook direct zicht

Dominoeffect

							Box: Transactie

4)	Schaalbaarheid
Zodra het aantal uit te wisselen data groeit, wil je modules kunnen bij plaatsen. Zo heb je meer ‘handjes’ om de grotere datastroom te kunnen verwerken.

5)	Veiligheid

Zeker zodra er berichten met derden via het internet uitgewisseld worden, maar ook binnen de organisatie is veiligheid van belang. Hierin staat concurrentie en soms privacy gevoelige informatie. Hoe veilig is dit via script

6)	Reactiviteit
Allereerst zijn er veel gebeurtenissen die kunnen leiden dat een andere applicatie deze data nodig heeft. Er kan iets zijn dat veranderen detecteert en vervolgens beschikbaar maakt, ook kan degene die iets nodig heeft een verzoek doen of dit beschikbaar is. Er moeten dus mechanismen zijn die reageren op gebeurtenissen. In het verleden, ook in het voorbeeld, is dit niet het geval en worden er met tijdsintervallen gewerkt. 
Naast normale gebeurtenissen (de happy flow | plaatje), zijn er ook altijd gebeurtenissen die mis kunnen gaan. We hebben al gesproken over systemen die offline kunnen gaan, maar er zijn ook andere gebeurtenissen wat kan gebeuren. Plotseling veel data of data in heel ander formaat als verwacht. Hoe zorg je dan dit niet teveel impact heeft?


Maatwerk: 

Om systemen op elkaar af te stemmen is er vaak maatwerk nodig. In het voorbeeld is er een ontvanger van data, maar wat als er nog een paar bij komen. Dan zijn er telkens kopieën nodig. Dit is nog wel te doen, maar elke ontvanger heeft zijn eigen eisen en wensen die vaak terug te voeren zijn op de functie van de applicatie. Hoe ga je zorgen dat elke applicatie precies datgene krijgt wat nodig heeft. Oplossing is maatwerk, waardoor het langdurige trajecten worden. In de applicatie krijg je dan vaak logica van andere applicaties.






 





# Technische integratie

Er zijn veel oplossingen om goederen te verplaatsen. Dit kan bijvoorbeeld per vliegtuig, trein of containerschip gaan. Ook hebben we kranen en voorheftrucks om goederen op de vervoersmiddelen te plaatsen. Kenmerkend is dat ze niets met de inhoud van de goederen doen, ze verplaatsen het alleen maar en zorgen dat de afstand afgelegd. Daarnaast is het een middel om iets te komen. Je kan namelijk pakketjes in de zee gooien, maar de kans is groter dat het zinkt dan dat het op de plaats van bestemming komt. Een containerschip vaart netjes de zee over van Singapore naar Rotterdam. Eventueel vindt er overslag plaats en blijft het tijdelijk in magazijn tot dat het op de uiteindelijke plaats van bestemming komt.
Als er niet met de inhoud van data gebeurt dan spreken we van technische integratie. Er wordt gezorgd dat data van A naar B komt. Net als dat er tussen Singapore en Rotterdam een grote oceaan ligt, zijn er tussen applicatie ook vaak barrières. Er zijn namelijk enorm veel technologieën om een applicatie te maken. Gelukkig zijn er allerlei protocollen bedacht die dit overkomt. Een bekende is FTP (File Transport Protocol). Als applicatie A een bestand neerzet op een FTP directory, kan een andere applicatie daar de data ophalen. De barriere is geslecht.

Technische integratie is echter niet altijd zo eenvoudig. Stel applicatie A is een legacy systeem in Cobol wat op een AS400 platform on premisse draait. Elke nacht om 1 uur zet het duizenden bestanden klaar in een FTP directory. Applicatie B is webapplicatie in de cloud. Hoe gaan deze nu data met elkaar uitwisselen.?

Nu is het zo dat applicatie A berichten op een FTP locatie kan neerzetten. Daarentegen biedt applicatie een REST API aan. Er zijn dus wel integratieprocollen beschikbaar, namelijk FTP en REST (HTTP), maar deze matchen niet. Er is dan een extra integratie module nodig. Denk bijvoorbeeld dat een kraan de containers van het containerschip in de haven plaats, daar worden ze tijdens opgeslagen, waarna ze weer verder wordt vervoerd door een vrachtwagen. Bij data integratie kan een module tussen applicatie A en B worden geplaatst:

          A (FTP)  Integratie Module (Adapter)  B (HTTP)

Deze module is de brug tussen de twee protocollen, zodat de applicatie toch gegevens kunnen uitwisselen. Deze functionaliteit wordt vaak een adapter genoemd. In dit geval FTP naar HTTP adapter. Nu zet applicatie de bestanden ’s nachts in één keer plaats. Wat als applicatie even niet beschikbaar is of de bestanden niet zo snel kan verwerken. In dit geval kan er een buffer tussen worden (tijdelijke opslag) worden geplaatst

          A (FTP)  Integratie Module (Adapter)  Integratie Module (Buffer)  Integratie Module (Adapter) B (HTTP)

Net als bij logistieke distributie kan er meerdere schakels tussen producer en consumer worden geplaatst.

 
# Functionele integratie

Wanneer de goederen de haven binnenkomen, dienen ze eerst worden geklaard door de douane. De douane kijkt of alle papieren in orde zijn en of dit overeenkomt met de goederen. Zij houden zich dus echt bezig met de inhoud van de goederen. Bij functionele integratie is dit altijd het geval, er wordt iets gedaan met de inhoud van de data. Dit kan net als de douane een controle zijn, is de data volledig en is het formaat volgens afspraak geleverd?
Bij functionele integratie gaat het om het overbruggen van functionaliteit. 

When you want to integrate two systems, you soon find out that integration was an afterthought. This is because applications are designed with one main function in mind.
For example an application created for customer relation management is designed around managing customers. The designer creates a datamodel that matches exactly the needed business functionality. All technological components like the database and code are derived from this main function. Mostly the focus is hereby on one interface: The user interface.
This is all logical, but what if another application needs some customer related data as well?
When it's still easy...
A webshop has another function with other business needs. That's why its data model is completely different from the CRM system. Now both have no well-defined data interface, so how do we exchange data?
What mostly is done that in one of the applications some custom module is created. This module acts as a bridge between the two data models.
Another aspect is that the data needs to be transported from one application to another. In this case the CRM system could have a daily export to a fileshare on the webshop server. The custom module of the webshop can now import the exported data into its database.
So one custom module and a fileshare needed to be created, so what the problem?
More possibilities
In our example we have two systems and one type of message. What when there is another system that manage data like articles and prices. This data should also go to the webshop. But there is also a warehouse management system that needs this data. And the webshop orders should go to warehouse management system and update customer data should go back to the CRM system. All of these data should be sent to an analytics platform.
With every messagetype, every system, more possibilities arise. In the first example we have only one flow, but in second example we already have 11 flows.
More systems, more message types mean more possible flows. It's impossible (and just too much work) to create custom modules every time. Besides using file shares aren't safe and don't scale.
Integratie platform

Net als er niet alleen één vervoersmiddel is voor alle logistieke vraagstukken, is er niet één integratie component die alles oplossen. Er zijn wel integratie componenten die als producten in de markt worden gezet, maar dat is vaak maar één schakel in de totaaloplossing. Vaak zie je dat zulke producten samengevoegd worden tot een productie suite. Dit is een integratie platform.

Een integratie platform is dus een verzamelnaam voor een platform waarmee integratievraagstukken kunnen worden opgelost. Dit kunnen zowel technische als functionele integratie vraagstukken zijn. Vaak zie je dat bij een volwassen platform componenten worden aangeboden. Wat deze meeste platformen kennen is dat zowel middelen voor het maken van integraties (design time) als het draaien van integraties hebben (run time). Toch blijft integratie platform een breed begrip, welke componenten en technieken er worden gebruikt is heel erg verschillend. Deze combinatie is vaak wat een integratie platform uniek maakt en onderscheidt van de concurrenten.

Integratie bestaat uiteraard al zolang er systemen zijn, maar echte integratie platformen zijn voor al opgekomen met het ontstaan van applicatielandschappen. De eerste integratie platform zijn vooral gecreëerd door software bedrijven die propetiary software maken. Hier zie je al in de jaren negen een beweging toe. Bedoeld om voornamelijk on premisse in een applicatielandschap te draaien. Gezien de lange tijd dat ze bestaan, hebben ze componenten voor een veel tal aan integratievraagstukken met goede ondersteuning aan technologieën en protocollen.

Later ontstonden er ook open source alternatieven. Deze waren lange tijd niet op het niveau van open source besturingssystemen (bijv. Linux) of database (bijv. MySQL). Ze richten zich soms ook op specifieke component, zoals een adapter op broker en waren niet echt platformen. De laatste vijf jaar zie je dat je dat er verschillende open source spelers zijn die goede platformen aan bieden. 
Een andere beweging is dat er integratieplatform specifiek als cloud oplossing worden aangebod. Dit is beter bekend onder de naam iPaas (integration platform as a service). Vooral bij bedrijven die een cloud strategie hebben, zie je dat deze platform aan populariteit winnen. 

Een algemene trend is dat van oudsher integratie ontwikkelt werden met behulp van programmeertalen (met name Java), maar steeds meer richting low-code omgevingen werkt, waar je high-level integratie flows configureert.
