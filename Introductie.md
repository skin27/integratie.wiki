Google, Whatsapp en Excel. Zomaar wat voorbeelden van technologiën waar we allemaal wel bekend mee zijn. Uitleg niet nodig.

Over andere technologieën, zoals tcp, blockchain en machine learning hebben de meeste wel gehoord. Maar hoe ze precies werken? Toch zijn het stuk voor stuk technologieën waar we al niet meer zonder kunnen. Het is net als de motor van een auto. De meeste weten niet hoe het werkt, maar we maken er wel dagelijks gebruik van. 

Data integratie is ook vaak een achtergrond proces die voor veel mensen vaag is, maar we ongemerkt toch veel mee te maken krijgen. Het is dus niet zondermeer de stille motor op de achtergrond, maar het helpt bedrijven ketens te bouwen die uniek voor hen zijn. Er meer over te weten, helpt ook om het optimaal in te zetten. Er zijn zoveel platformen en producten dat een overzicht vaak ontbreekt. Meeste boeken zijn of vanuit het perspectief van zo'n platform/product geschreven (en aardig gekleurd) of al enigszins verouderd, zoals [Principles of data integration](http://research.cs.wisc.edu/dibook/) uit 2012. Daarom dit boek.

## Mantra's en KISS

Een bekend mantra is “The right tool for the right job”. Als een IT’er een manager ziet die alles met Excel wil oplossen, gaan zijn haren rechtovereind staan. En hoewel vrijwel niets zo flexibel als een spreadsheet is, kent het zijn grenzen. Eigenlijk zijn IT’ers niet anders en zie je dat een database beheerder alles door de bril van een database ziet, een applicatiebeheerder wil alles aan elkaar scripten en een programmeur lost alles met code op. Het mantra is er dan ook vooral voor om om je bril eens af te zetten en buiten de begane paden te treden. Het is voor iedere professional een ontdekkingstocht om zijn eigen gereedschapskist te vullen. 

In sommige gevallen bevat een gereedschapskist de standaard gereedschappen. In dit geval is het mantra simpel. Stel je gaat een hondenhok bouwen. Als basismateriaal heb je spijkers en planken. Je pakt dan de zaag om het maat te zagen en een hamer om de spijkers er in te slaan. Maar wat als je opeens loodgieterswerk moet doen dan zijn er opeens allerlei maten en soorten buizen en heb je pijpsnijders en soldeermateriaal nodig.

Voor een specialisme als data integratie komt hier nog boven op dat alles virtueel is. Je kunt niet zien aan de fysieke grote hoeveel werkt het kost. Of je nu een hondenhok (een simpel script) of een wolkenkrabber (bijvoorbeeld een browser) wilt ontwikkelen het past allemaal op een simpel USB-stick. Uitleggen welke technologie er gebruikt wordt en wat er bij komt kijken, verzand je al snel in specialistisch terminologie. Dit mondt meestal eerst uit in de vraag “Als het maar werkt” en later als de IT’er zijn eigen gang is gegaan “Waarom is het zo gebouwd”. 

Of het nu een huis of een IT project is, het is van cruciaal belang dat eisen en wensen boven tafel komen. Dat is echter een ander thema, maar aan de dooddoener “als het maar werkt” kleeft nog een aspect. Waarom zijn IT projecten, integratieprojecten in het bijzonder, zo ingewikkeld. Luidt een andere IT mantra niet “Keep it simple, Stupid” (KISS). Ook dit heeft weer te maken met eisen en wensen helder te krijgen. Stel iemand wil spullen de rivier overzetten. De makkelijkste oplossen is de spullen in de boot te laden en naar de overkant te varen. Echter als dagelijkse tientallen goederen naar de overkant wilt zetten dan zou een brug handiger zijn geweest. De simpele oplossing wordt door allerlei onvoorziene zaken nodeloos ingewikkeld en voldoet niet meer.

Bij integratie begint het ook vaak met de wens om data van A naar B te krijgen. Het makkelijkste is toch een directe koppeling? Later blijkt de situatie toch lastiger, omdat zaken veranderen. Een nieuwe technologie, een andere applicatie. Plotseling moet er toch een integratieplatform aangeschaft. Omdat de kennis en visie ontbreekt hoe het uiteindelijke applicatielandschap (het te bouwen huis), worden vaak keuzes gemaakt zonder de gevolgen te overzien.

Data integratie heeft dus vele achtergrond processen gebaseerd op een veel tal technologieën en concepten. Echter te gecompliceerde technologie limiteert onze in ons begrip waar we het voor kunnen gebruiken ([zie](https://www.amazon.com/Overcomplicated-Technology-at-Limits-Comprehension/dp/1591847761)). Het doel van dit boek is om deze concepten te gaan begrijpen en de juiste keuzes te kunnen maken. Wat is data integratie, waarom hebben we nodig en welke concepten en processen zijn er bedacht om deze toepassingen te realiseren. Daar gaat dit boek over. Ten slotte rest ons nog de vraag waar het heen gaat. De huidige ontwikkelingen zal in het laatste deel beschikbaar komen.

## Whatsapp

Laten we voor dat we starten eerst nog terug gaan naar het Whatsapp voorbeeld. Jan Koum, de oprichter van Whatsapp, ging in 2007 weg bij Yahoo met vierhonderdduizend dollar op zak. Na rondgereisd te hebben, frisbee te hebben gespeeld, werd het geld langzaam minder en besloot hij te solliciteren bij Facebook. Daar werd hij afgewezen. Toen Apple bij de tweede versie met de appstore kwam, besloot hij een eigen bedrijf op te richten om een app te bouwen. Hij richtte zich in eerste instantie op push berichten en pas in de tweede versie voegde hij er messaging aan toe. Terwijl hij op een gegeven moment op voedselbonnen leefde, groeide het aantal gebruikers rap. Uiteindelijk groeide Whatsapp uit tot het instant messaging bedrijf met sinds 2016 meer dan een miljard gebruikers. Hij verkocht zijn bedrijf aan Facebook voor 19 miljard dollar twee jaar eerder. 

Natuurlijk steekt “time-to-market” een grote rol, maar ook de technologische keuzes en de er architectuur wat het tot een succes maakte. Bijvoorbeeld gebruikte Whatsapp het XMPP (Extensible Messaging and Presence Protocol) protocol. Dit is een protocol gebaseerd op XML, dit was indertijd al een bewezen en goed ondersteunde open standaard. Kenmerkend is dat gedecentraliseerd is. Er is geen centrale server, maar veel servers die als nodes fungeren. 

“What protocol is used in Whatsapp app? All messages are queued on the server until the client reconnects to retrieve the messages. The successful retrieval of a message is sent back to the whatsapp server which forwards this status back to the original sender (which will see that as a "checkmark" icon next to the message). Messages are wiped from the server memory as soon as the client has accepted the message”

De stap naar bedrijfsintegratie is nu een stuk makkelijker te maken. Ook bij bedrijven is er vaak sprake van dataverkeer. Het verschil is dat het niet om berichten tussen mensen op hun mobiel, maar om berichten tussen systemen op servers gaat. 

De belangrijkste verschillen zijn:

1. Er zijn een stuk meer type clients die niet op elkaar afgestemd zijn.
2. De servers kunnen niet als mensen berichten interpreteren, maar moeten in een gestructureerd data formaat worden opgestuurd.

Whatsapp we gebruiken het dagelijks. Je typt een paar regels, zet er wat smiley’s bij. Vervolgens krijgen je vrienden het bericht. Je ziet dat het bericht is aangekomen en ten slotte als de vinkjes blauw worden dat je bericht is gelezen. Heel veel populaire internetplatformen berusten op het feit dat er data wordt uitgewisseld, of dit nu Instagram, Twitter of Facebook zijn. Één kant produceert de data en de andere kant consumeert deze. Dit is een simpel principe en als je dit begrijpt, begrijp je ook het basisprincipe data integratie. 


