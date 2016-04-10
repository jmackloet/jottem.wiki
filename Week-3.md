# Prototype

## Definition of done: voldoende

Elke student gaat aan de slag om één (unieke) sensor te laten werken. Dit gaat naast het werk om een testbaar prototype te maken, om je concept te verbeteren. Handig zou zijn om deze werkende sensor te gebruiken in je test.

In je verslag zet je:

wat heb je nodig om de sensor te laten werken?
hoe weet je dat je sensor werkt?
beschrijf de technische eigenschappen van deze sensor
wat is een alternatief, als je het niet aan de praat krijgt?

> We zijn deze week aan de slag gegaan met een lichtsensor. Wat we wilden testen is of we beweging om konden zetten in muziek. Hiervoor hebben we een stuk code geschreven die de waarde van de lichtsensor nam. en deze vertaalde naar een hoeveelheid Hertz die vervolgens naar een klein speakertje gestuurd werd. Hierdoor zou er dus als er iets dichtbij was minder licht in de sensor terecht komen, waardoor er een lagere toon geproduceerd werd. Wanneer er een lamp op de sensor geschenen werd kwam er een veel hogere toon uit. 

> Wat we nodig hadden om de werking van de sensor te testen was de log die bij het de arduino software zit, waar de metingen van de sensor constant naar doorgestuurd werden. deze metingen hebben we vervolgens vertaald en doorgestuurd naar de output.

[Klik hier om de sensor in actie te zien](https://www.youtube.com/watch?v=Si7ntyjbe3Y&feature=youtu.be)

> Zie hier de code die we gebruikt hebben:

    int LDR = 0;     //analog pin to which LDR is connected, here we set it to 0 so it means A0
    int LDRValue = 0;      //that’s a variable to store LDR values
    int light_sensitivity = 500;    //This is the approx value of light surrounding your LDR
     
    void setup()
      {
        Serial.begin(9600);          //start the serial monitor with 9600 buad
        pinMode(10, OUTPUT);     //we mostly use 13 because there is already a built in yellow LED in arduino     which shows output when 13 pin is enabled
      }
 
    void loop()
      {
        LDRValue = analogRead(LDR);      //reads the ldr’s value through LDR 
        Serial.println(LDRValue);       //prints the LDR values to serial monitor
        delay(50);        //This is the speed by which LDR sends value to arduino
    
        //tone(10, LDRValue); /*<-- prototype 2: theramin*/
    
     /*prototype 1 aan uit*/
     
        /*if (LDRValue < light_sensitivity) 
          {
            tone(10, 440); 
          }
        else
          {
            noTone(10);
          }*/
      }

## Definition of done: Goed

Elke student beschrijft hoe de aansturing van één bestaand product kan werken en hoe het nuttig ingezet kan worden bij de test. Baseer de techniek op dit voorbeeld.

Snuffel bij jezelf thuis, vrienden, familie, zomaar iemand tussen hun kapotte of overbodige electronica en kies iets om aan te sturen met je Arduino. Andere opties: flying tiger, action, aldi. Volgende keer (na Berlijn) neem je een ding mee. Zo nodig koop je ook een ULN2003 of iets vergelijkbaars.

# Test

## Definition of Done: voldoende

Beschrijf in je persoonlijk labjournaal hoe het experiment verlopen is.
Doe dit aan de hand van de in de modulewijzer beschreven Lab Report Guide; deze is te downloaden via N@tschool.

## Definition of Done: goed

Reflecteer/beschrijf in je persoonlijk logboek wat volgens jouw de belangrijkste kenmerken zijn van het uitgevoerde gecontroleerde-gedragsexperiment en hoe dit gerelateerd is aan het verkrijgen van betrouwbare kwalitatieve data & Kwantitatieve data. Doe dit aan de hand van de verkregen data; maak dit zichtbaar met een grafiek. Geef tenslotte aan hoe je het uitgevoerde gedragsexperiment kunt/gaat valideren.

Reflecteer/beschrijf in je persoonlijk logboek op de interactie/communicatieve aspect van het geteste product/service en/of beleving. Hoe zeker ben je ervan dat het cognitieve-fenomeen waarop je de interactie hebt gebaseerd en het design (zoals door het team is bedacht en uitgevoerd) op de juiste wijze is gevalideerd en dat de data betrouwbaar genoeg is om te kunnen bewijzen dat het gemeten-gedrag voldoet aan de verwachtingen.

Maak als team een begin met het de verslaglegging van het experiment zoals beschreven in de Lab Report Guide van de modulewijzer; deze is te downloaden via N@tschool. Toon dit aan de docent.

# Analyse

## Definition of Done: voldoende

Reflecteer op de volgende vragen in je persoonlijke Labjournaal:

Waarom is het van belang om kennis te hebben over de functies van “menselijke” communicatie? Welke vakgebieden houden zich bezig met communicatie?
Wat wordt verstaan onder het zender-ontvanger model & het signaal-ruis verhouding?
Waarom is het concept RUIS van groot praktisch nut voor CMDers? Kun je voorbeelden noemen?
Ben je instaat om de begrippen “Sensory Gap” en “Semantic Gap” te koppelen aan de “communicatieve aspecten” van moderne MULTIMEDIA.

## Definition of Done: goed

Reflecteer op de volgende vragen in je persoonlijke Labjournaal:

Zijn het Zender-Ontvanger / Signaal-ruis model geschikt om deze aspecten van menselijke communicatie te kunnen verklaren/beïnvloeden?
Hoe beïnvloed de signaal-ruisverhouding de inter-menselijke communicatie? / Waarom is het van groot belang voor CMD professionals om dit onderscheid te maken?
Hoe versterken mensen hun onderlinge emotionele-verbondenheid & de emotionele-verbondenheid met de wereld om hun heen?
Hoe beïnvloeden Sociale-media de inter-menselijke emotionele-verbondenheid?

# Ontwerp

## Definition of done: voldoende

Als jullie concept op de markt komt, zal het een onderdeel uitmaken van een ecosysteem van Internet of Things producten. Ga tijdens deze één-na-laatste ontwerpfase (naast het ontwerpen) ook op zoek naar relevante producten in dit ecosysteem.

Als startpunt kun je de periodieke tabel van enchanted objects gebruiken, of de Works with Nest producten.

Elke student verkent ten minste één ander IoT product en vertelt kort hoe het zich verhoudt met jullie concept.

## Definition of done: goed

Leuk dat je weet wat er nu is, maar wat gaat er komen? Hoe zou een huidig IoT product er over een paar jaar -wanneer jullie product op de markt komt- eruit zien? Hoe zullen de fabrikanten reageren op jullie product? Wie zijn partners en wie concurrenten?

Je kunt bijvoorbeeld Google Trends gebruiken om te zien hoe de interesse in zoektermen zoals ubiquitous computing, internet of things, home automation, smart home en smart city zich ontwikkelen. Welke termen dalen en wat zijn de stijgers? Kun je een nieuwe term voorstellen? 
Laat twee concepten vechten met Google Fight. Bekijk wat Consultants voorspellen in de Gartner Hypecycle 2015. Combineer dit met de ladder of enchantment en de human drives in de periodic table om de eigenschappen van het produt van je toekomstige concurrenten of partners te voorspellen.

Elke student extrapoleert één product naar ten minste twee versies in de toekomst. Welke eigenschappen moet je nu aan je eigen concept veranderen? Welk nieuws moet je in de gaten gaan houden?

**Ladder**

Augmentation – De wearable verzameld continue de data en leert hiervan. Zo meet hij bijvoorbeeld de verandering die optreed nadat hij bepaalde muziek op zet en analyseert hij of het effect gewenst is of niet. Hierdoor leert het apparaat je steeds beter kennen en kan hij met betere suggesties komen naarmate de tijd vordert. 

Personalization – De wearable herkent de gemoedstoestand van de gebruiker en past de muziek hierop aan. Dit is eigenlijk de basis van ons concept. We willen muziek persoonlijker maken dan het ooit was door alle bestaande algoritmes te combineren met nieuwe data, waardoor zich nieuwe patronen voordoen die de gebruiker van nog betere suggesties moet voorzien. 

Socialization – De wearable is connected met spotify en andere social media. Hierdoor is het ook mogelijk je emotie muzikaal te syncen met dierbaren in je omgeving. Hierbij kun je je voorstellen dat wanneer twee vrienden bij elkaar in de buurt zijn de muziek wordt afgestemd op een gemene deler die aan de wensen van beide vrienden voldoet. 

Gamification - Als extra toevoeging op ons concept willen we het mogelijk maken om location based music te hebben. Hier door wordt het mogelijk om bijvoorbeeld bij clubs, bars of andere belangrijke plaatsen bepaalde muziek te draaien. (denk bijvoorbeeld aan de artiest die op die dag op een bepaalde plek op treed, of historische muziek op plekken met een bepaalde historische waarde) Het game aspect zit ‘m er in dat je als gebruiker niet weet welke nummers waar spelen en je hier spelenderwijs achter moet komen.  

Storyfication – Iedereen krijgt muziek aangepast naar haar/zijn emotie. Uiteraard wordt de geschiedenis van gespeelde nummers opgeslagen waardoor de gebruiker op elk gewenst moment zijn persoonlijke soundtrack, een muzikaal verhaal als het ware, in kan zien. 