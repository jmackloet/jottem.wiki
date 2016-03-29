Om het LED lampje te laten knipperen, moet het volgende stappenplan opgevolgd worden;

1. Open in de Arduino IDE het programma "Blink": Bestand->Voorbelden->01.Basic->Blink.
1. Vertaal dit op de host (knop met "vinkje"),
1. Laad het naar de Arduino (knop met ->).

Vervolgens zou het LED lampje moeten knipperen met deze code:

-------------------------------------------------------------

int led = 13;
 
void setup() {                
  pinMode(led, OUTPUT);   // initialize the digital pin as an output.
}
 
void loop() {
  digitalWrite(led, HIGH);   // turn the LED on (HIGH level)
  delay(1000);               // wait for a second
  digitalWrite(led, LOW);    // turn the LED off by (LOW level)
  delay(1000);               // wait for a second
}

-------------------------------------------------------------

1. een Arduino-programma ("sketch") bestaat uit 3 vaste onderdelen:
   declaraties en definities van constanten, variabele, functies
1. declaratie van de functie setup: deze functie wordt bij een reset van de Arduino één keer uitgevoerd, vóór de uitvoering van de loop.
   deze functie gebruik je voor allerlei initialisaties; in dit voorbeeld, om pin 13 te initialiseren als uitvoer-pin. Een       Arduino-pin kun je meestal op meerdere manieren gebruiken (de pin is "programmeerbaar"); je moet dan van tevoren aangeven hoe je die pin gebruikt.
1. declaratie van de functie loop: deze functie wordt herhaaldelijk aangeroepen (tot de volgende reset).
1. de functie-aanroep digitalWrite(led, HIGH); heeft als resultaat dat er een spanning van 5V verschijnt op pin 13.
   de hardware-schakeling is zo dat hiermee de LED gaat branden
1. de functie-aanroep digitalWrite(led, LOW); heeft als resultaat dat er een spanning van 0V verschijnt op pin 13.
   hierdoor gaat de LED uit.
