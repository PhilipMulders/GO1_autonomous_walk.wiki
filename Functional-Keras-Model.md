Met het [Functional Keras API Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/functional_Keras_API_Model) wordt er een model gebruikt om struiken te herkennen op basis van een meegegeven dataset. Dit is een CNN (Convolutional Neural Network) en Grad-CAM voor visualizatie.
Dit model gebruikt functionele lagen in tegenstelling tot het sequentiële gebruikt bij het [Trappen Detectie Model](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/trappen_model_detection).

Uitgewerkt om op Linux te draaien.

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

Eerst worden alle foto's geanalyseerd waarna deze foto's worden gebruik om het model te trainen. Dan gaat het model zelf een test uitvoeren, hoe accuraat het nu eigenlijk is. Daarna wordt het model gebruikt om alle foto's door te nemen. Om te kijken welke struiken zijn en welke niet. Op het einde worden de foutief voorspelde afbeeldingen opgesomd en de eerste 10 er van worden weergegeven.

## Code verduidelijking


### Imports
```
import os
import cv2
import numpy as np
import matplotlib.pyplot as plt
import tensorflow as tf
import tensorflow.keras.backend as K
from tensorflow.keras import Model
from sklearn.model_selection import train_test_split
from tensorflow.keras.layers import Input, Dense, Flatten, Conv2D, MaxPooling2D, BatchNormalization
from tensorflow.keras.optimizers import Adam
from tensorflow.keras.callbacks import EarlyStopping
from tensorflow.keras.preprocessing.image import ImageDataGenerator
```

De eerste 4 zijn de standaard imports om Open_CV in python te gebruiken. De volgende 3 zijn om Tensorflow en het Keras model selectief te kunnen aanpassen. De overige:
* train_test_split dient om 1 dataset op te splitsen in een train en evaluatie set. In theorie is dit niet essentieel, maar we gebruiken het wel nog om de dataset te shuffle, en dit is wel een belangrijk deel om een model efficiënt te trainen. Met test_size=0.2 wordt 20% van de dataset gebruikt voor evaluatie, de overige 80% zal dienen voor het trainen. Meestal is dit 0.2 of 0.3 .
* Adam wordt gebruikt voor Loss reductie. Het vermindert verlies tijdens de training loops.
* EarlyStop om vroegtijdig de training te beëindigen. Nuttig indien het verschil tussen de training loops zeer laag is. Dit bespaart voor het onderzoek zeker 50% van de tijd.
* ImageDataGenerator laat toe input ruimer te interpreteren (bijvoorbeeld het kantelen van een afbeelding met 35° waardoor hij anders niet herkend werd).


### Main

```
def main():
    image_dir = "data/shrubs"
    label_file = "data/labels.txt"

    images, labels, image_names = load_images_and_labels(image_dir, label_file)
    model, X_test, y_test = train_model(images, labels)

    predict_and_show(model, X_test, y_test, image_names)

if __name__ == "__main__":
    main()
```
De directory voor de afbeeldingen en labels wordt geladen. Vervolgens wordt een model opgesteld. We trainen het model. En tot slot een voorspelling waarbij de slechte resultaten worden getoond. (het laatste stuk is typisch gebruik van Python code.)

### Laden van afbeeldingen en labels
 
`def load_images_and_labels(image_dir, label_file):`

Deze functie ontleed het csv bestand tot de dataset en zijn labels, steekt ze in een NumPy array, en returnt de arrays.
De afbeeldingen worden hier ook ge-resized. De term "shrub" wordt gebruikt om te beoordelen of de afbeelding het object wel of niet bevat. Vervang mogelijk die term bij `label = 1 if label_str == "shrub" else 0` indien andere objecten uit het labels.csv bestand worden ingelezen.

### Het model bouwen
 
`def build_model():`

Met behulp van de Keras API gaan wij een model bouwen. De input is 128x128 met RGB. 

De convoluties die er op volgen worden allemaal in het tensorobject "x" gestoken.

```
    # First convolutional block
    x = Conv2D(32, (3, 3), activation='relu', padding='same')(inputs)
    x = BatchNormalization()(x)
    x = MaxPooling2D(pool_size=(2, 2))(x)
```

Ze worden stapsgewijs gebruik om een algoritmische structuur op te bouwen. Elke laag gebruikt hier de activerings functie "relu".
Het aantal neuronen `Conv2D(32, (3, 3)` wordt stapsgewijs vergroot, 32 -> 64 -> 128 -> 256; hier met factor 2 verhoogd. De ruimtelijke inname daarentegen wordt stapsgewijs verlaagd `pool_size=(2, 2)`; hier met factor 2.

### Trainen van het model
```
def train_model(images, labels):
    X_train, X_test, y_train, y_test = train_test_split(images, labels, test_size=0.2, random_state=42)
```

De waardes worden gesplitst in trainingswaardes en evaluatie (test) waardes.

Om wisseling tussen de afbeeldingen te verhelpen worden meerdere parametes meegegeven om rekening te houden (kanteling, grootte verschillen, etc)
```
    datagen = ImageDataGenerator(
        rotation_range=40,
        width_shift_range=0.2,
        height_shift_range=0.2,
        shear_range=0.2,
        zoom_range=0.3,
        horizontal_flip=True,
        vertical_flip=True, # new
        fill_mode='nearest'
    )
    datagen.fit(X_train)
```

Vervolgens wordt het model getrained in meerdere herhalingen (20) steeds met batch grootte van 32 :

```
    model.fit(datagen.flow(X_train, y_train, batch_size=32), epochs=20, validation_data=(X_test, y_test), callbacks=[early_stopping])
```


### Voorspellen

voor de functie `def predict_and_show(model, images, labels, image_names):` worden alle afbeeldingen geoordeeld wel of niet overeen te komen met de gelabelde waardes.

Het grootte deel van de functie is bedoel voor visuele weergave (met een heatmap), indien de afbeelding fout werd voorspeld.

### Gradient berekeningen

Grad-CAM (Gradient-weighted Class Activation Mapping).

`def grad_cam(model, img, class_index, layer_name="conv2d"):` focust zich op het homogeen maken en functioneel interpreteren van de data matrix bekomen tot een Heatmap weergave.

Het model wordt opgesteld om dit te doen:
```
grad_model = Model(
    inputs=model.input, 
    outputs=[model.get_layer(layer_name).output, model.output]
)
```

Dimensies worden met `img_tensor = np.expand_dims(img, axis=0) ` toegevoegd om de afbeelding te interpreteren.

Vervolgens wordt er een tensorflow specifieke manier om gradienten te berekenen toe gepast

```
with tf.GradientTape() as tape:
    inputs = tf.convert_to_tensor(img_tensor, dtype=tf.float32)
    tape.watch(inputs)
    conv_outputs, predictions = grad_model(inputs)
    loss = predictions[:, class_index]  # Class-specific loss
grads = tape.gradient(loss, conv_outputs)
``` 

Het gemiddelde moet er uit worden berekend:
`pooled_grads = tf.reduce_mean(grads, axis=(0, 1, 2))`

Dan moet een heatmap worden opgesteld, en halen we de batch dimensies er af (om direct te kunnen interpreteren).
```
    conv_outputs = conv_outputs[0]  # Remove batch dimension
    heatmap = np.mean(conv_outputs * pooled_grads.numpy(), axis=-1)
```

Ten laatste wordt de Heatmap als positief masker teruggeven:
```
    heatmap = np.maximum(heatmap, 0) # strict positive mask
    heatmap /= np.max(heatmap)
    return heatmap
```

De heatmap wordt gevisualiseerd met de functie `def visualize_grad_cam(model, img, class_index, layer_name="conv2d")`. 
Het voornamelijke belang punt bij deze functie is dat opnieuw de visualisatie een vaste dimensie heeft van 128x128. Indien die zou verschillen hoort die hier aangepast te worden. 
