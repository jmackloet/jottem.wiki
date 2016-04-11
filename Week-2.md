# Prototype

## Definition of Done: voldoende

code voor het knipperen van de LED in de Arduino, met commentaar
individueel: een korte beschouwing van wanneer jij voor een Arduino zou kiezen en waarom

    // the setup function runs once when you press reset or power the board
    void setup() {
      // initialize digital pin 13 as an output.
      pinMode(13, OUTPUT);
    }

    // the loop function runs over and over again forever
    void loop() {
      digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)
      delay(1000);              // wait for a second
      digitalWrite(13, LOW);    // turn the LED off by making the voltage LOW
      delay(1000);              // wait for a second
    }

## Definition of done: goed

individueel: per sensor:
typenummer en fabrikant
prijs
soort sensor
moeilijkheidsgraad in één, twee of drie sterren
grenswaarden en nauwkeurigheid
mogelijkheden binnen het concept

Licht, om te zien of het overdag of avond is.
⁃5,50 euro.
⁃https://opencircuit.nl/Product/10810/TSL2561-Digitale-licht-sensor-module

Beweging, om te zien of er iets gaande is in huis, of ben je aan het chillen?
⁃3,50 euro.
⁃https://opencircuit.nl/Product/10119/PIR-bewegings-detectie-module
⁃Bereik: hoek van 120 graden, 7 meter.

Geluid, is er veel rumoer? 
⁃4,00 euro.
⁃https://opencircuit.nl/Product/10249/Geluids-detectie-sensor-module
⁃Bereik: Instelbaar

Vingerafdruk, wie is er binnen welke voorkeuren heeft die persoon?
⁃45,00 eur.
⁃https://opencircuit.nl/Product/10558/Vingerafdruk-lezer-module

Temperatuur, Is het warm? Is er behoefte aan zomerse muziek?
⁃12,50 eur.
⁃https://opencircuit.nl/Product/11140/GY906-Contactloze-temperatuur-sensor-module
- Bereik: -70 tot 380°C.

# Test

## Definition of Done: voldoende

Maak een top-view layout van je experimenteer (test) ruimte en de functionaliteit beschrijving ervan vindbaar op de team Wiki.
Maak de serie schetsen die benoemen / inzichtelijk maken wat de basis elementen zijn van een gedragsexperiment beschikbaar op de team Wiki.
Schijf je zelf in voor een RDM MakerSpace Workshop, gebruik daarvoor de in de testruimte aanwezige inschrijflijst; reflecteer in je persoonlijk lab-journaal op het waarom van deze keuze en welke verwachting je daarbij hebt.

## Definition of Done: goed

Maak de visualisatie m.b.t. de gedragsexperiment begrippen vindbaar op de team
Wiki.
Maak de beschrijving / reflectie m.b.t wat volgens jouw de basis elementen zijn van
een gedragsexperiment en hoe dit gerelateerd is aan het verkrijgen van betrouwbare
kwalitatieve data & Kwantitatieve data beschikbaar op je persoonlijke Labjournaal.

# Analyse

## Definition of done: voldoende

Maak foto’s beschikbaar op de TEAM wiki als bewijslast voor de uitvoering van de opdrachten.

Reflecteer op de volgende vragen in je persoonlijke Labjournaal:

Waarom is het van belang om te weten over welke cognitieve functies mensen beschikken?
Is er een analogie met User Interface Design?
Welke cognitieve functies kun je benoemen? Kun je een rangorde aanbrengen in
belangrijkheid m.b.t. CMD? B.v.
Hoe verhoudt cognitie zicht tot zoiets als Product Design.
Kun je het verschil uitleggen tussen een Mentaal model en Conceptueel Model in relatie tot CMD?
Perceptie legt een FILTER over onze waarneming (niet alles wat waar te nemen valt kunnen we ook daadwerkelijk voelen/horen/zien).
Geldt een dergelijk probleem ook voor onze cognitieve functies?
Ken je multimedia uitingen die zijn gebaseerd op inzichten die direct voortvloeien uit kennis van COGNITIEVE functies van de MENS?

## Definition of Done: goed

Leg het uitgevoerde stroop-taak experiment vast op video en maak deze beschikbaar op de TEAM wiki.
Beschrijf in je eigen woorden in je persoonlijk labjournaal wat je hebt geleerd van het zelf bedachte en uitgevoerde stroop-taak experiment.
Refelecteer in je persoonlijk labjournaal op het fenomeen lateralisatie van het brein. Wat is volgens jouw de betekenis ervan voor ontwerpers?

# Ontwerp

## Definition of Done: voldoende

heldere begin- en doelsitatie van het probleem op de teampagina
per student: een diagram om van A naar B te komen
per student: een omschrijving van een test die bewijst dat je het fout hebt

## Definition of Done
heldere begin- en doelsitatie van het probleem op de teampagina
per student: een diagram om van A naar B te komen
per student: een omschrijving van een test die bewijst dat je het fout hebt



**Student 1 Marilyn:** Stroom diagram: Beginsituatie: De muziek waar de gebruiker naar wilt luisteren moet handmatig geselecteerd worden. Gevolg: Lang aan het zoeken naar het juiste nummer. Er staat wellicht muziek aan waar de gebruiker eigenlijk geen behoefte aan heeft.

Oplossing: De gebruiker gebruikt de wearable. Deze meet de gemoedstoestand en de omgeving van de gebruiker. Aan de hand van deze data wordt automatisch de juiste muziek geselecteerd. Doelsituatie: De muziek loopt synchroon aan de stemming van de gebruiker.

**Student 2 Yorick:** Muziek aan het luisteren > Kent alle nummers al > Kan geen nieuwe muziek vinden > Wilt muziek hebben die aansluit op hoe je voelt > Apparaatje die automatisch muziek voor je opzet die dat doet.

**Student 3 Jorg:**

Beginsituatie: De gebruiker moet zich door een oerwoud van muziek spitten om de juiste muziek te vinden voor zijn stemming. Hierdoor is hij meer tijd kwijt in zijn smartphone, die hij net zo goed in de wereld om zich heen had kunnen besteden.

Doelsituatie: Muziek die zich op basis van allerlei data die hij leest over de gebruiker en de omgeving van de gebruiker, aanpast aan de sfeer en stemming van de gebruiker.

Stroomdiagram: Gebruiker wordt wakker > wearable detecteert beweging en een kleine toename in de hartslag > Er wordt een rustig muziek je gespeeld op een zacht volume. > De gebruiker gaat uit bed en ontbijt maken > de wearable detecteert nog meer beweging en ziet dat er over een uur een afspraak staat in de agenda > de muziek wordt iets opgewekter en en neemt een klein beetje in volume toe. > De gebruiker gaat de deur uit > De wearable neemt veel beweging waar, ziet een verplaatsing in GPS-positie en leest het weer uit > Actieve vrolijke muziek wordt afgespeeld terwijl de gebruiker onderweg is. > Gebruiker komt aan op werk. > Wearable detecteert dit aan de GPS locatie > De muziek wordt wat monotoner en rustiger zodat de gebruiker goed zijn werk kan doen

**Student 4 Dennis:**

Beginsituatie: De gebruiker heeft na een lange tijd al zoveel gehoord en weet ondertussen niet meer wat hij of zij wilt luisteren. Dat zorgt voor keuzestress bij de gebruiker.

Oplossing: De wearable leest de gebruiker en leert hem of haar kennen. De wearable selecteert en speelt muziek af op basis van de gemoedstoestand van de gebruiker. Zo hoeft de gebruiker niet na te denken over wat hij of zij wilt luisteren, want dat voor de gebruiker gedaan.

**Beschrijving van de test:** 

We willen de mogelijke gebruikers gaan testen door ze te vragen hoe ze zich voelen en daarop muziek laten afspelen uit een door ons samengestelde muziek bibliotheek. We hopen zo te kunnen zien dat de gebruiker het fijn zou vinden als ze nieuwe muziek te horen krijgen die aansluit bij hun gemoedstoestand.

Dingen die fout kunnen gaan: De testpersonen kunnen niet identificeren in wat voor een mood ze zijn. De testpersonen hebben geen zin in de muziek die we voorstellen. De audio apparatuur doet het niet.