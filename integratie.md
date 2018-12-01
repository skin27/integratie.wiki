# Wat is integratie?

Als je aan integratie denkt, dan denk je wellicht aan integratie van buitenlanders in de Nederlandse samenleving. Als een Syrisch gezin is gevlucht dan zal het zijn weg moeten vinden. Hoe spreek ik de taal, wat zijn de weten en regels, de cultuur. Deze mensen doen wellicht (verplicht) een inburgeringscursus, maar ze doen het integratie vooral zelf. Ze passen zich aan de samenleving en als er veel ‘vreemden’ zijn, past de samenleving zich vervolgens ook hieraan aan. Hoewel veel debat en zorgen zijn, zijn mensen wat dat betreft heel flexibel.

Wanneer we spreken van integratie tussen systemen dan gebeurt dit niet vanzelf. Stel je zet een programmatuur uit het ene systeem in het andere dan zal het systeem onmiddellijk crashen. Bij programmatuur luistert dit zeer nauw, een vreemd teken kan een applicatie al laten vastlopen. Twee verschillende systemen, bijvoorbeeld AFAS en SAP zullen dus niet automagisch kunnen samenwerken of gegevens kunnen uitwisselen of. Bij data integratie is er altijd een element nodig om dit te overbruggen.

Er is data integratie in strikte zin en brede zin, namelijk een paraplu van overbruggingstechnieken

Er is altijd sprake van dataverkeer:
Data in motion of data in transit
A  B
B  A
A B
 
# Waarom integratie?

Albert is jarig. Hij is gek op appeltaart. Gelukkig weet de buurvrouw Anneka dat en brengt ze er één. Wat heeft dit nu met integratie te maken? Ja, ze ‘integreert’ de ingrediënten tot een taart? Het punt is hier dat hier van A naar B gaat.

	Anneke --> Taart --> Albert

Bij data integratie gaat er geen taart, maar data van A naar B:

	A --> data --> B

Als de taart in de oven zit, staat de taart stil, maar als Anneke de taart naar de buurman brengt dan is deze onderweg. Zodra deze bij Albert op de tafel staat dan is deze weer stil 

Bij data is hetzelfde. Zolang data bij applicatie A is, wordt de data verwerkt. De data is in rest.  
Bij data integratie is er altijd sprake van data verkeer tussen verschillende component. Ook wel data in motion of data in transit genoemd. Gezien applicatie A de data maakt, wordt deze ook wel de producer genoemd en applicatie die ontvangt de consumer.

	Producer  Data  Consumer

Nu zijn er twee manieren van integreren. Of Anneke heeft de integratie en weet dat Albert het lekker vind. Zij brengt de taart naar hem. In het geval van sturen spreken we van een push-mechanisme. Het kan ook zijn dat Albert zijn buurvrouw vraagt om taart en deze komt ophalen. In dit geval spreken we van een pull-mechanisme. 
Nu is er bij mensen iets bijzonders aan de hand. Het zijn sociale wezens. Anneke is op de hoogte van wat Albert lekker vind. Bij systemen is dit niet zo. Data overdracht moet dus of dit nu push of pull is geïnitieerd worden. Bij push initieert de producer, bij pull initieert de consumer. 

Nu kennen Albert en Anneke elkaar erg goed. Ze wonen naast elkaar. Anneke heeft niemand nodig om de taart te brengen. In 10 seconden staat ze voor de deur. Bij data integratie geldt hetzelfde principe. Stel je hebt twee applicaties in het bedrijf dan kan je die betrekkelijk makkelijk met elkaar verbinden. Je hebt geen extra tooling nodig, maar kan met directe koppeling met elkaar verbonden.

Maar hoe is het nu met de ingrediënten van de taart? Anneke is niet allerlei boeren langsgegaan om appels, graan en suiker te halen. De graanboeren leveren graan aan de fabrikant die er meel van maakt die brengt deze weer naar distributie centrum en die tenslotte in de supermarkt. Daar koopt Anneke de benodigdheden voor de taart. Er zitten dus tussen boer en consument allerlei logistieke schakels. Als dit niet het geval, zou je bij wijze van spreken naar de fabriek in China moeten gaan om je iPhone op te halen.

Bij data integratie zijn er zo allerlei schakels bedacht die uitvoerlijk in deel 2 worden besproken. Belangrijk om hier mee te nemen is dat producer en consumer van elkaar worden ontkoppelt, zodat ze een deel van de distributie van data kunnen uitbesteden. Dit kan zowel op technisch als functioneel niveau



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
