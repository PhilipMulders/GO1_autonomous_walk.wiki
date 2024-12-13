Dit is een puur theoretisch stuk wat wij bespreken.

Keras is een ingebouwd deel van Tensorflow zelf. Het kan extern worden gebruikt, maar er bestaat ook een ingebouwde API. Hierdoor kan het model eenvoudig in de code zelf de benodigde parameters instellen zonder de complexiteit van de onderliggende lagen zelf te moeten begrijpen. Alternatieve tussen weg zou zijn om het Keras model in de interne laag handmatig aan te passen, wat omslachtig is.

Keras model bestaat uit meerdere delen. Ten eerste, de architectuur vorm. Uit eenvoud hebben wij initieel het sequentiële model gekozen, er bestaat ook het Functioneel model en model Subclasses. De keuze hiervan bepaalt de hoeveelheid inputs/outputs en hoe ze worden gebruikt tot op het niveau van de tussen liggende lagen.


De soorten Keras API modellen:

## Het sequentieel model

Het sequentieel model is eenvoudiger voor de beperkte tijd van het project, maar de andere model types hebben nut naar uitbreidbaarheid toe, wat in de toekomst relevanter zal zijn voor XP-Lab. De beperking ligt deels in het feit dat slechts 1 input bestaat en slechts 1 output zal geven. Lagen worden sequentieel toegevoegd. Ze kunnen niet onderling worden verbonden, daarnaast kan er geen worden geskipt. [Uitleg over het gebruik van Sequentiële API](https://keras.io/guides/sequential_model/). Wij hebben een voorbeeld uitgewerkt voor de [detectie van trappen](https://github.com/PhilipMulders/GO1_autonomous_walk/wiki/Trappen-Detectie-Model).


## functional model
Geeft de mogelijkheid om meerdere inputs en outputs te gebruiken. Daarnaast worden de interne lagen gedeeld voor de output bepaling, hiervoor zullen strengere definities nodig moeten om de input data te interpreteren, om vervolgens een voorspelling te maken. Er zijn 2 manieren om de lagen te verbinden:

Het is nuttig voor ons om hier verder op te werken. Hiervoor bestaat ook het volgend uitgewerkt voorbeeld [Link].

## Model subclassing
Hierbuiten bestaat ook nog het Model subclassing. Dit bied meer mogelijkheden, maar is complexer en is voornamelijk relevant indien de input data verandert. Omdat we met camera beelden werken die altijd van een vaste formattering zijn zal deze laatste niet relevant zijn.

## algemene structuur:

1. Het opbouwen van een keras model.

2. Compilatie van het model.

3. Evaluatie.

Voor de compilatie zijn volgende 3 parameters belangrijk: Loss, Optimizer, en Metrics. 

* Loss is het verlies t.o.v. de voorspelling.

* Optimizer is gebruikte methode voor zelf optimalizatie. 

* Metric is de gemeten waarde: ‘mean’ of ‘accuracy’. Mean wordt gebruikt bij continue outputs (constante video beelden). Accuracy wordt gebruikt bij individuele outputs (een individuele afbeelding). 

De evaluatie en training wordt gedaan op volgende manier. Fit(), train_ - genoemde methodes zoals train_test_split() of train_on_batch(), .evaluate(), en .predict(). Zoals de methode namen ook meegeven, hiermee wordt het model zijn parameters meegegeven, getraind, geëvalueerd, en getest.
Ten laaste wordt het getrainde model opgeslagen in een .h5 file, of omvat in een .keras zip folder met daarin een .h5 file.

Algemene bronnen: 
[Wat is een Keras model](https://www.activestate.com/resources/quick-reads/what-is-a-keras-model/)

[Uitleg over het gebruik van Functionele API](https://keras.io/guides/functional_api/)

[Code beduiding tussen de modellen](https://medium.com/thedeephub/sequential-vs-functional-vs-subclassing-api-in-tensorflow-8bfcfe91859d).