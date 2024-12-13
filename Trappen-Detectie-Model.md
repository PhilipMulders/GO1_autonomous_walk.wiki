Met [Trappen Detectie Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/trappen_model_detection) wordt er een model gemaakt die zich gaat trainen op basis van 300 foto's van trappen en niet trappen. Na dat het model getraind is gaan we deze nog eens door alle foto's laten gaan om te kijken hoe accurate het model is.

Uitgewerkt om op Linux te draaien 

## Afhankelijkheden 
- [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/): Voor het verwerken en analyseren van de foto's
- [Tensor_Flow_keras](https://www.tensorflow.org/guide/keras): Voor het maken en trainen van de model. 
- [Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10): De programmeertaal die gebruikt wordt om het script uit te voeren.

## Configuratie 

Open in [Trappen Detectie Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/trappen_model_detection) een terminal.

Maak een virtual environment (doe dit slechts 1 maal).
``` 
python -m venv venv
``` 
Source vervolgens de environment:
```
source venv/bin/activate
```
In de map data staan twee mappen, non_stairs en stairs. In de map non_stairs voegt u allemaal foto's toe dat geen trappen zijn. In de map stairs voegt u allemaal foto's toe die wel trappen zijn. Hoe meer foto's, hoe beter het model zich kan trainen.

Start het project via de terminal met behulp van het volgend commando:

``` python Stair_Detection.py ```

Het programma begint te runnen. Eerst worden alle foto's geanalyseerd waarna deze foto's worden gebruik om het model te trainen. Dan gaat het model zelf een test uitvoeren, hoe accuraat het nu eigenlijk is. Daarna wordt het model gebruikt om alle foto's door te nemen. Om te kijken welke trappen zijn en welke niet. Op het einde krijgt u te zien hoeveek foto's er fout zijn voorspelt door het model. 
