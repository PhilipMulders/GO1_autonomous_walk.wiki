
Dit is een Open_CV voorbeeld, geschreven in Python. Uitgewerkt om natief op Windows OS te kunnen draaien.

Dependencies: [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/) , 
[Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10), externe camera op poort 1.

Wij spreken hier over de file [contour_n_distance](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/contour_n_distance)

Dit voorbeeld focust zich op het herkennen van objecten met behulp van Open_CV's contour detectie. Eenmaal het contouren heeft herkend kan hij de afstand er toe berekenen. Uit eenvoud wordt enkel het dichtstbijzijnde object berekend en geannoteerd, en slechts om de 4 frames om visuele belasting te verlagen.

De contour vorming komt algemeen overeen met schepstel methodes gebruik in fotoshop. Je maakt een filter, verandert de afbeelding naar grijs, verhoogt het contrast, en beduid op scherpe veranderingen in zwart/wit om de contouren op te bazeren.

2 problemen kunnen worden bemerkt: 
1. De afstandsbepaling is primitief in dit voorbeeld. dit is een "Pin hole camera". Slechts 1 camera bestaat waardoor de afstandsbepaling met vaste maten moet worden bepaald. Dit werkt goed met een voorbeeld object, maar indien de objecten je probeert te detecteren van verschillende afmetingen zijn wordt deze methode al snel inefficiënt. Naar uitbreiding toe: de GO1 heeft zelf 2 fish-eye camera. Hiermee kan de afstand beter bepaalbaar zal zijn door de afwijking van de 2 camera's ten opzichten van het object kan worden gebruikt om een afstandsbepaling te doen.
2. Contour detectie verslechterd snel naarmate de lichtintensiteit afneemt. Met een meer dynamisch contrast in de Canny() methode kan dit in maten worden verbeterd.

Instelbare waardes zijn vooral de volgende 2:
``` 
known_height = 0.3  # high of the measured object in meters
focal_length = 900.0 
```
Door het object als referentie te beschouwen op vaste afstand en op vaste grootte kunnen de positieve en negatieve afstandsafwijkingen worden benaderd.

Omdat dit programma ook contour tekeningen doet kan volgende parameter (200) worden gebruikt als filtering op de oppervlakte die het contour getekend voorwerp zal innemen:

`if cv2.contourArea(contour) > 200:`

Uitvoering kan via het volgend commando in de directory:

  `python Contour_n_Dist.py`

Door op Q te drukken sluit het python programma zich.

Al direct zal het programma contouren tekenen rond het dichtstbijzijnde object. 