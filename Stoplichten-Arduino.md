## INLEIDING

Welkom bij onze wiki van ons Arduino project!

Met het vak informatica op het ATC hebben Quinn en Laurens in opdracht van school een stoplicht systeem met Arduino gebouwd. Het systeem heeft een voetgangersstoplicht en een buslijn systeem ingebouwd. Ook zit er een systeem bij met knipperend groen licht, hierdoor weten mensen dat het stoplicht bijna op rood gaan. Als een soort oranje licht maar dan op onze eigen manier.
De opdracht was dat we een kruising van stoplichten moesten voorzien. Dit hebben wij gedaan en we hebben er ook twee verdiepingsopdrachten bij gedaan, namelijk de buslijn en het voetgangersstoplicht.

## INHOUD

In ons kruispunt hebben we vijf stoplichten. vier werken voor de auto's, waaronder een van die stoplichten werkt ook als stoplicht voor de buslijn. Ook hebben we een voetgangers stoplicht. 

### DE STOPLICHTEN

De stoplichten in het kruispunt gaan een voor een aan. Elk stoplicht staat 15 seconden op groen. Nadat het stoplicht 10 seconden op groen heeft gestaan begint het groene licht te knipperen, dan weet je dat het over 5 seconden rood wordt. We hebben geen oranje licht in ons kruispunt, alleen rood en groen. Nadat het stoplicht op rood is gegaan, moet je ongeveer 45 seconden wachten voordat hij weer op groen springt. Dit is zo omdat de andere drie stoplichten 15 seconden op groen gaan, dus moet elk stoplicht 45 seconden wachten totdat die weer op groen springt. Tenzij er een bus of een voetganger aankomt, die hebben altijd voorrang. Dus als stoplicht 1 15 seconden op groen staat, staan de stoplichten 2, 3 en 4 15 seconden op rood. Als vervolgens stoplicht 2 na 15 seconden op rood gestaan te hebben op groen gaat, staan de stoplichten 1, 3 en 4 weer 15 seconden op rood. Enzovoort.

### BUSLIJN

Het buslijn stoplicht kan geactiveerd worden door een knop die ingedrukt wordt. Hierdoor weet het systeem dat er een bus staat te wachten, zo krijgt de bus voorrang. In ons geval is stoplicht 2 voor de buslijn. Als bijvoorbeeld stoplicht 1, 2 en 4 op rood staan en stoplicht 3 op groen en er op het knopje van de buslijn gedrukt wordt, gaat stoplicht 2 als eerstvolgende stoplicht op groen. Als stoplicht 2 op groen heeft gestaan voor 15 seconden gaat die weer op rood en gaat stoplicht 4 op groen in plaats van 3, dit is omdat anders de stoplichten 1 en 4 langer moeten wachter voordat deze op groen gaan en dat zou niet eerlijk zijn.
Voor de rest werkt het stoplicht voor de buslijn precies hetzelfde als alle andere stoplichten. Deze staat dus ook weer 15 seconde op groen.

### VOETGANGERS

Het voetgangersstoplicht werkt precies hetzelfde als het buslijn stoplicht. Deze heeft ook weer voorrang. De voetgangers hebben alleen wel een eigen stoplicht. Ook dit stoplicht gaat 15 seconden op groen, en gaat daarna weer op rood.

## DE PINOUT

![](https://raw.githubusercontent.com/Alberdingk-Thijm-College/4-vwo-arduino-2018-2019-quinnenlaurens/master/Foto's%20Wiki/IMG_1753.jpeg)

## DE CODE

