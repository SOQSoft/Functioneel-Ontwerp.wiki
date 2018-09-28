# Inhoudsopgave

- [Sollicitant meldt zich aan](#sollicitant-meldt-zich-aan)
- [Sollicitant uitnodigen voor gesprek](#sollicitant-uitnodigen-voor-gesprek)
- [Sollicitant aannemen](#sollicitant-aannemen)
- [Nieuw template maken](#nieuw-template-maken)
- [Template ophalen](#template-ophalen)
- [Template wijzigen](#template-wijzigen)
- [Vragenlijst maken](#vragenlijst-maken)
- [Nieuwe opdracht aanmaken](#nieuwe-opdracht-aanmaken)
- [Offerte opstellen](#offerte-opstellen)
- [Opdracht verwerken tot een inspectie](#opdracht-verwerken-tot-een-inspectie)
- [Inspectie annuleren](#inspectie-annuleren)
- [Factuur opstellen](#factuur-opstellen)
- [Festival rapport maken](#festival-rapport-maken)
- [Managementrapportage opvragen](#managementrapportage-opvragen)
- [Inspecteurs inplannen](#inspecteurs-inplannen)
- [Ziekmelden](#ziekmelden)
- [Vervanging regelen voor zieken](#vervanging-regelen-voor-zieken)
- [Wijziging inspecteurgegevens doorvoeren](#wijziging-inspecteurgegevens-doorvoeren)
- [Inspecteurgegevens wijzigen](#inspecteurgegevens-wijzigen)
- [Beschikbaarheid opgeven](#beschikbaarheid-opgeven)
- [Inspectie uitvoeren](#inspectie-uitvoeren)
- [Vraag beantwoorden](#vraag-beantwoorden)
- [Ingevulde vragenlijst verzenden](#ingevulde-vragenlijst-verzenden)
- [Antwoord wijzigen](#antwoord-wijzigen)
- [Betermelden](#betermelden)
- [Nieuwe klant aanmelden](#nieuwe-klant-aanmelden)

# Product use cases
### Sollicitant meldt zich aan

**BUC nr.**: 1

**PUC nr.**: 1

**PUC naam**: Sollicitant meldt zich aan

**Trigger**: Gegevens sollicitant 

**Pre-Conditie**: -

**Actor**: Sollicitant

**Stapsgewijze beschrijving (scenario): **

* Sollicitant voert zijn of haar NAW gegevens in

* Systeem controleert de validiteit van de gegevens

* Sollicitant, voegt een CV toe

* Systeem controleert het formaat van het CV

* Systeem slaat gegevens op

* Systeem verzendt een bevestigingsmail naar de sollicitant 

**Resultaat**: Sollicitant heeft zich succesvol aangemeld bij FestiSpec

---

### Sollicitant uitnodigen voor gesprek

**BUC nr.**: 1

**PUC nr.**: 2

**PUC naam**: Sollicitant uitnodigen voor gesprek

**Trigger**: Het is tijd voor het inplannen van sollicitatiegesprekken

**Pre-Conditie**: Er zijn nog openstaande aanmeldingen voor een sollicitatie

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager haalt gegevens op van sollicitanten

* Manager voert een tijdvak in het systeem in

* Manager laat het systeem uitnodigingen versturen naar de sollicitanten met daarin alle relevante gegevens

**Resultaat: ** Alle sollicitanten zijn uitgenodigd voor een sollicitatiegesprek

---

### Sollicitant aannemen

**BUC nr.**: 1

**PUC nr.**: 3

**PUC naam**: Sollicitant aannemen

**Trigger**: Succesvol afronden sollicitatiegesprek

**Pre-Conditie**: Sollicitant is op gesprek geweest

**Actor**: Sollicitant/inspecteur & manager

**Stapsgewijze beschrijving (scenario): **

* Manager voert gegevens van sollicitant in in het systeem als inspecteur

* Systeem stuurt bevestiging naar nieuwe inspecteur

**Resultaat**: Sollicitant is succesvol inspecteur geworden, zijn of haar gegevens staan nu in het systeem.

---

### Nieuw template maken

**BUC nr.**: 7

**PUC nr.**: 4

**PUC naam**: Nieuw template maken

**Trigger**: Het is tijd voor een nieuwe vragenlijst

**Pre-Conditie**: 

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager maakt een nieuw template aan op basis van het type inspectie in het systeem

* Manager vult de gevraagde gegevens in

* Manager slaat het nieuwe template op in het systeem

**Resultaat**: Er is een nieuw template gemaakt op het systeem door Manager.

---

### Template ophalen

**BUC nr.**: 7

**PUC nr.**: 5

**PUC naam**: Template ophalen

**Trigger**: 

**Pre-Conditie**: De template moet bestaan

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager zoekt het betreffende template op in het systeem

* Manager haalt de template op

**Resultaat**: De gezochte template is opgehaald.

---

### Template wijzigen

**BUC nr.**: 7

**PUC nr.**: 6

**PUC naam**: Template wijzigen

**Trigger**: De doorgegeven wijziging

**Pre-Conditie**: Het template wat gewijzigd moet worden moet bestaan

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager haalt de template op (zie Puc 5) van het systeem

* Manager voert de wijzigingen door op het betreffende template

* Manager slaat het gewijzigde template op

**Resultaat**: Het template is aangepast door Manager.


---

### Vragenlijst maken

**BUC nr.**: 6

**PUC nr.**: 7

**PUC naam**: Vragenlijst maken

**Trigger**: Het is tijd voor een nieuwe vragenlijst

**Pre-Conditie**: Er moet een template aanwezig zijn

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager haalt een template op naar keus (zie puc 6)

* Manager gebruikt de template voor het maken van de vragenlijst in samenspraak met de klant

* Manager slaat de vragenlijst definitief op in het systeem

**Resultaat**: Er is een nieuwe vragenlijst aanwezig die de inspecteurs kunnen gebruiken.

---

### Nieuwe opdracht aanmaken

**BUC nr.**: 5

**PUC nr.**: 8

**PUC naam**: Nieuwe opdracht aanmaken

**Trigger**: Een klant heeft gebeld

**Pre-Conditie**: Er moet een template aanwezig zijn

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager belt met de klant over het aanmaken van een nieuwe opdracht

* Manager stelt vast wat voor soort inspectie er nodig is

* Manager vult dit in het systeem aan als een opdracht

**Resultaat**: Er is een opdracht in het systeem ingevoerd op basis van het klantgesprek.


---

### Offerte opstellen

**BUC nr.**: 9

**PUC nr.**: 9

**PUC naam**: Offerte opstellen

**Trigger**: Nieuwe opdracht in het systeem

**Pre-Conditie**: Er is een opdracht aangevraagd door de klant

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Het systeem opent na het sluiten van de opdracht de kostenberekening

* Het systeem telt alle kosten op op basis van de gewenste opdracht

* Manager stelt een offerte samen

* Manager slaat deze offerte op in het systeem

* Het systeem verzendt de offerte naar de klant

**Resultaat**: Er is een offerte verstuurd naar de klant die een wens had voor een nieuwe opdracht.

---

### Opdracht verwerken tot een inspectie

**BUC nr.**: 5

**PUC nr.**: 10

**PUC naam**: Opdracht verwerken tot een inspectie

**Trigger**: Telefoontje van de klant

**Pre-Conditie**: Klant staat in het systeem, klant gaat akkoord met offerte

**Actor**: Manager, klant

**Stapsgewijze beschrijving (scenario): **

* Manager haalt gegevens op van de klant

* Manager voert type inspectie in in het systeem

* Manager voert de datum van de inspectie in in het systeem

* Manager stelt vragenlijst af met klant en voert dit in in het systeem in

* Systeem stuurt bevestiging per mail naar de klant met alle doorgesproken gegevens

**Resultaat**: De klant heeft een inspectie in het systeem laten zetten door Manager en heeft hiervan een bevestigingsmail van ontvangen

**Alternatief scenario stapsgewijze beschrijving (De klant bestaat nog niet in het systeem): **

* Manager verwerkt de gegevens van de nieuwe klant in het systeem

* Manager voert type inspectie in in het systeem

* Manager voert de datum van de inspectie in in het systeem

* Manager stelt vragenlijst af met klant en voert dit in in het systeem in

* Systeem stuurt bevestiging per mail naar de klant met alle doorgesproken gegevens

**Resultaat**: Er is een nieuwe klant verwerkt. De klant heeft een inspectie in het systeem laten zetten door Manager en heeft hiervan een bevestigingsmail van ontvangen.

---

### Inspectie annuleren

**BUC nr.**: 5

**PUC nr.**: 11

**PUC naam**: Inspectie annuleren

**Trigger**: Telefoon klant, reden voor annulering

**Pre-Conditie**: Er moet een inspectie zijn aangemaakt voor die klant

**Actor**: Manager, klant

**Stapsgewijze beschrijving (scenario): **

* Het systeem haalt de gegevens van de klant op

* Manager navigeert naar de klant zijn opdracht

* Manager annuleert de inspectie

* Het systeem stuurt een bevestiging naar de klant

**Resultaat**: Een inspectie is geannuleerd.

---

### Factuur opstellen

**BUC nr.**: 9

**PUC nr.**: 12

**PUC naam**: Factuur opstellen

**Trigger**: Rapport is verstuurd naar de klant

**Pre-Conditie**: Er is een inspectie volledig afgerond

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager haalt de opdracht op van de klant

* Manager verwerkt de opdracht naar ‘afgerond’

* Manager verwerkt de offerte naar een factuur

* Manager slaat de nieuwe factuur op

* Het systeem stuurt een factuur naar het betalingsbedrijf

**Resultaat**: Er is een factuur opgestuurd naar het tussenbedrijf die de betalingen regelt.

---

### Festival rapport maken

**BUC nr.**: 8

**PUC nr.**: 14

**PUC naam**: Festival rapport maken

**Trigger**: Het is tijd om een rapport op te sturen naar de klant

**Pre-Conditie**: Vragenlijst staat op het systeem van FestiSpec en is verwerkt

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager haalt het verslag op van het systeem

* Manager verwerkt het verslag tot statistieken

* Manager schrijft een conclusie op basis van de statistieken

* Manager slaat het rapport op bij de desbetreffende inspectie op het systeem

* Manager stuurt het rapport op naar de klant

**Resultaat**: Het systeem heeft een verwerkt rapport opgestuurd naar de klant.

---

### Managementrapportage opvragen

**BUC nr.**: 8

**PUC nr.**: 15

**PUC naam**: Management rapport opvragen

**Trigger**: Het is tijd voor een jaarlijks rapport

**Pre-Conditie**: Er moet een boekjaar voorbij zijn gegaan

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Manager navigeert naar het rapportage gedeelte

* Manager selecteert een boekjaar naar keus, of de meest recente

* Het systeem genereert een managementrapportage op basis van het gekozen boekjaar

* Manager print het rapport uit

**Resultaat**: Er is een managementrapportage opgehaald en uitgeprint.

---

### Inspecteurs inplannen

**BUC nr.**: 5

**PUC nr.**: 16

**PUC naam**: Inspecteurs inplannen

**Trigger**: Een inspectie is nodig

**Pre-Conditie**: Er is een inspectie, de inspecteur is beschikbaar

**Actor**: Manager, inspecteur

**Stapsgewijze beschrijving (scenario): **

* Manager selecteert de opdracht

* Manager zoekt door de lijst van beschikbare inspecteurs

* Manager selecteert een inspecteur

* Manager plant deze in op de betreffende opdracht

* Manager slaat de opdracht op

* Het systeem stuurt een bevestiging naar de inspecteur

**Resultaat**: Er is een inspecteur ingepland op een inspectie.

---

### Ziekmelden

**BUC nr.**: 3

**PUC nr.**: 17

**PUC naam**: Ziekmelden

**Trigger**: Ziek zijn

**Pre-Conditie**: De inspecteur staat als actief in het systeem

**Actor**: Inspecteur, Management

**Stapsgewijze beschrijving (scenario): **

* De Inspecteur neemt contact op met het management

* Management veranderd de status van de Inspecteur naar ziek

**Resultaat**: De Inspecteur staat ziekgemeld in het systeem.

---

### Vervanging regelen voor zieken

**BUC nr.**: 3

**PUC nr.**: 18

**PUC naam**: Vervanging regelen voor zieken

**Trigger**: Ziekmelding inspecteur

**Pre-Conditie**: Er zijn nog andere beschikbare inspecteurs voor de desbetreffende dienst

**Actor**: Manager, Inspecteur

**Stapsgewijze beschrijving (scenario): **

* Manager neemt contact op met inspecteur

* Manager zet vervangende inspecteur in het systeem

* Het systeem slaat de wijziging op

**Resultaat**: De zieke inspecteur is vervangen door een nieuwe.

---

### Wijziging inspecteurgegevens doorvoeren

**BUC nr.**: 

**PUC nr.**: 19

**PUC naam**: Wijziging inspecteurgegevens doorvoeren

**Trigger**: Het is tijd om de gegevens-wijzigingsverzoeken te verwerken

**Pre-Conditie**: Er zijn verzoeken ingediend

**Actor**: Manager

**Stapsgewijze beschrijving (scenario): **

* Het systeem haalt alle ingediende verzoeken op

* Manager slaat de acceptabele gegevens op

* Het systeem stuurt de desbetreffende inspecteur een bericht met daarin de bevestiging van de gewijzigde gegevens of met de reden waarom de gewijzigde gegevens zijn afgewezen

**Resultaat**: Het verzoek tot wijziging is afgehandeld.

---

### Inspecteurgegevens wijzigen

**BUC nr.**: 

**PUC nr.**: 20

**PUC naam**: Inspecteurgegevens wijzigen

**Trigger**: de wijziging van gegevens

**Pre-Conditie**: De inspecteur staat als actief in het systeem

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* De inspecteur gaat naar zijn gegevens

* De inspecteur geeft aan een verzoek voor wijziging te willen invoeren

* Het systeem geeft de gegevens van de inspecteur weer in wijzigbare velden

* De inspecteur wijzigt de relevante gegevens

* Het systeem verzendt de nieuwe data naar de database van FestiSpec

**Resultaat**: Een verzoek om de gegevens van de inspecteur te wijzigen is verstuurd naar het management van FestiSpec.

---

### Beschikbaarheid opgeven

**BUC nr.**: 2

**PUC nr.**: 21

**PUC naam**: Beschikbaarheid opgeven

**Trigger**: Het is tijd om de beschikbaarheid door te geven

**Pre-Conditie**: De inspecteur staat als actief in het systeem van FestiSpec

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* Het systeem toont de inspecteur de agenda

* De inspecteur vult in het systeem in op welke dagen hij of zij beschikbaar is

* Het systeem slaat deze data op in de database van FestiSpec

**Resultaat**: ** **de beschikbaarheid van de inspecteur is opgeslagen.

---

### Inspectie uitvoeren

**BUC nr.**: 7

**PUC nr.**: 22

**PUC naam**: Inspectie uitvoeren

**Trigger**: Het is tijd om een inspectie uit te voeren

**Pre-Conditie**: De vragenlijst staat klaar

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* De inspecteur haalt de vragenlijst op

* De inspecteur voert de vragen in

* De inspecteur verzend de ingevulde vragenlijst

**Resultaat**: ** **de inspectie is uitgevoerd.

---

### Vraag beantwoorden

**BUC nr.**: 7

**PUC nr.**: 23

**PUC naam**: Vraag beantwoorden

**Trigger**: Het is tijd voor de inspectie

**Pre-Conditie**: De vragenlijst is nog niet ingevuld

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* De Inspecteur haalt de lege vragenlijst op 

* De inspecteur vult een vraag in (multiple-choice of open)

* Het systeem slaat het antwoord lokaal op

**Resultaat**: Een vraag uit de vragenlijst is beantwoord en opgeslagen.

---

### Ingevulde vragenlijst verzenden 

**BUC nr.**: 7

**PUC nr.**: 24

**PUC naam**: Ingevulde vragenlijst verzenden 

**Trigger**: De volledig ingevulde vragenlijst

**Pre-Conditie**: Er is een internet verbinding

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* Het systeem vraagt de inspecteur of deze klaar is met het invullen van de vragenlijst

* De inspecteur bevestigd deze vraag

* Het systeem synchroniseert de, lokaal, opgeslagen vragenlijst met de database van FestiSpec

**Resultaat**: De ingevulde vragenlijst staat op de server van FestiSpec.

---

### Antwoord wijzigen

**BUC nr.**: 7

**PUC nr.**: 25

**PUC naam**: Antwoord wijzigen

**Trigger**: het gewijzigde antwoord

**Pre-Conditie**: De vragenlijst is niet al verzonden

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario): **

* De inspecteur pakt de, te wijzigen vraag, erbij

* De inspecteur geeft aan dat hij of zij het antwoord wil wijzigen

* Het systeem geeft de vraag opnieuw weer, met het oude antwoord al ingevuld

* De inspecteur voert het nieuwe antwoord in

* Het systeem slaat het nieuwe antwoord op

**Resultaat**: Een vraag is gewijzigd.

---

### Betermelden

**BUC nr.**: 3

**PUC nr.**: 26

**PUC naam**: Betermelden

**Trigger**: Een inspecteur is hersteld

**Pre-Conditie**: Inspecteur staat nog ziekgemeld in het systeem

**Actor**: Inspecteur

**Stapsgewijze beschrijving (scenario)**: 

* Een inspecteur gaat naar zijn gebruikerspagina

* Een inspecteur meld zich als beter

* Het systeem verstuurd een mail naar de manager met de boodschap dat de inspecteur beter is

* Het systeem wijzigt de status van een inspecteur naar actief

**Resultaat**: Inspecteur staat betergemeld in het systeem.

---

### Nieuwe klant aanmelden

**BUC nr.**: 5

**PUC nr.**: 27

**PUC naam**: Nieuwe klant aanmelden

**Trigger**: Een nieuwe klant belt op

**Pre-Conditie**: De nieuwe klant komt in aanmerking voor inspectie

**Actor**: Manager, Klant

**Stapsgewijze beschrijving (scenario): **

* Manager voer NAW gegevens in van de klant

* Systeem controleert de validiteit van de gegevens

**Resultaat**: Nieuwe klant staat in het systeem van FestiSpec
