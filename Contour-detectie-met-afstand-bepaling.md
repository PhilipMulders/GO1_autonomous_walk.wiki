
Dit is een Open_CV voorbeeld, geschreven in Python. Uitgewerkt om natief op Windows OS te kunnen draaien.

Dependencies: [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/) , 
[Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10), externe camera op poort 1.

Wij spreken hier over de file [contour_n_distance](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/contour_n_distance)

Dit voorbeeld focust zich op het herkennen van objecten met behulp van Open_CV's contour detectie. Eenmaal het contouren heeft herkend kan hij de afstand er toe berekenen. Uit eenvoud wordt enkel het dichtstbijzijnde object berekend en geannoteerd, en slechts om de 4 frames om visuele belasting te verlagen.

2 problemen kunnen worden bemerkt: 
1. De afstandsbepaling is primitief in dit voorbeeld. Slechts 1 camera bestaat waardoor de afstandsbepaling met vaste maten moet worden bepaald. De GO1 heeft zelf 2 camera's waarmee de afstand beter bepaalbaar. 
2. Contour detectie verslechterd snel naarmate de lichtintensiteit afneemt. Met een meer dynamisch contrast in de Canny() methode kan dit in maten worden verbeterd.

Instelbare waardes zijn
``` 
known_height = 0.3  # high of the measured object in meters
focal_length = 900.0
```
en

`if cv2.contourArea(contour) > 200:`

Commando in de directory:

  `python Contour_n_Dist.py`

Door op Q te drukken sluit het python programma. 

Al direct zal het programma contouren tekenen rond het dichtstbijzijnde object. 