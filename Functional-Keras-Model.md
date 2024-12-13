Met het [Functional Keras API Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/functional_Keras_API_Model) wordt er een model gebruikt om struiken te herkennen op basis van een meegegeven dataset. 
Het verschil in dit model zit zich in het gebruik van functionele lagen in plaats van sequentiele zoals bij het [Trappen Detectie Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/trappen_model_detection).

Uitgewerkt om op Linux te draaien 

## Afhankelijkheden 
- [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/): Voor het verwerken en analyseren van de foto's
- [Tensor_Flow_keras](https://www.tensorflow.org/guide/keras): Voor het maken en trainen van de model. 
- [Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10): De programmeertaal die gebruikt wordt om het script uit te voeren.

## Configuratie 

Open in [Functional Keras API Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/functional_Keras_API_Model) een terminal.

Maak een virtual environment (doe dit slechts 1 maal).
``` 
python -m venv venv
``` 
Source vervolgens de environment:
```
source venv/bin/activate
```

Plaats in de /data/ map de file "labels.txt" (die waren foutief csv). In de map /shrubs/ voegt u alle fotos van de betreffende dataset toe. 

Start het project via de terminal met behulp van het volgend commando:

``` python Shrub_Detection.py ```

Het programma begint te runnen. Eerst worden alle foto's geanalyseerd waarna deze foto's worden gebruik om het model te trainen. Dan gaat het model zelf een test uitvoeren, hoe accuraat het nu eigenlijk is. Daarna wordt het model gebruikt om alle foto's door te nemen. Om te kijken welke struiken zijn en welke niet. Op het einde worden de foutief voorspelde afbeeldingen opgesomd en de eerste 10 er van worden weergegeven.
