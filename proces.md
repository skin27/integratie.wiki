Het integratieproces is vergelijk met het application lifecycle management proces. Het verschil is dat bij integratie

* Data of databerichten centraal staan (niet applicaties)
* Er minstens 2 partijen: producer en consumer nodig zijn. Vaak zijn hier nog één of meerdere middleware componenten tussen. Het kan ook zijn dat hetzelfde databericht meerdere producers of consumers kent.

# Checklist voor aanvraag van een data interface

## Producer

* Zijn er één of meerdere systemen die bron van data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de bron (naam, email, telefoonnr)?
* Waar komt de data vandaan?
** Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)
** Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?

## Consumer

* Zijn er één of meerdere systemen die doelvan data zijn (de producers)
* Hoe heet het systeem? (applicatie, datawarehouse, server, url)
* Wat is de functie van het systeem?
* Wie is het contact persoon voor de deol (naam, email, telefoonnr)?
* Waar komt de data vandaan?
** Stuurt de producer deze actief op (push) of dient het opgehaald te worden (pull)
** Dient er toegang te worden verleend?  
* Welke protocol wordt voor integratie gebruikt (HTTP, FTP)?
* Wat voor data format wordt gebruikt (CSV, XML)
* Is er een validatie schema voor het data format?


