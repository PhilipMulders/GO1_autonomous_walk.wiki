Dit is een puur theoretisch stuk wat wij bespreken.

De soorten Keras API modellen:

## Het sequentieel model

Het sequentieel model is eenvoudiger voor de beperkte tijd van het project, maar de andere model types hebben nut naar uitbreidbaarheid toe, wat in de toekomst relevanter zal zijn voor XP-Lab. De beperking ligt deels in het feit dat slechts 1 input bestaat en slechts 1 output zal geven. Lagen worden sequentieel toegevoegd. Ze kunnen niet onderling worden verbonden, daarnaast kan er geen worden geskipt. [Uitleg over het gebruik van Sequentiële API](https://keras.io/guides/sequential_model/). Wij hebben een voorbeeld uitgewerkt voor de [detectie van trappen](https://github.com/PhilipMulders/GO1_autonomous_walk/wiki/Trappen-Detectie-Model).


## functional model
Geeft de mogelijkheid om meerdere inputs en outputs te gebruiken. Daarnaast worden de interne lagen gedeeld voor de output bepaling, hiervoor zullen strengere definities nodig moeten om de input data te interpreteren, om vervolgens een voorspelling te maken. Er zijn 2 manieren om de lagen te verbinden:

Het is nuttig voor ons om hier verder op te werken. Hiervoor bestaat ook het volgend uitgewerkt voorbeeld [Link].

## Model subclassing
Hierbuiten bestaat ook nog het Model subclassing. Dit bied meer mogelijkheden, maar is complexer en is voornamelijk relevant indien de input data verandert. Omdat we met camera beelden werken die altijd van een vaste formattering zijn zal deze laatste niet relevant zijn.

Algemene bronnen: 
[Wat is een Keras model](https://www.activestate.com/resources/quick-reads/what-is-a-keras-model/)

[Uitleg over het gebruik van Functionele API](https://keras.io/guides/functional_api/)

[Code beduiding tussen de modellen](https://medium.com/thedeephub/sequential-vs-functional-vs-subclassing-api-in-tensorflow-8bfcfe91859d).