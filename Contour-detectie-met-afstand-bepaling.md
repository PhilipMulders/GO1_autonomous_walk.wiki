
Dit is een Open_CV voorbeeld, geschreven in Python. Uitgewerkt om natief op Windows OS te kunnen draaien.

Dependencies: [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/) , 
[Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10), externe camera op poort 1.

Wij spreken hier over de file [contour_n_distance](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/contour_n_distance)

Dit voorbeeld focust zich op get herkennen van objecten met behulp van Open_CV's contour detectie. Eenmaal het contouren heeft herkend kan hij de afstand er toe berekenen. Uit eenvoud wordt enkel het dichtstbijzijnde object berekend en geannoteerd. Om het visueel draagbaarder te maken word er om de 4 frames gewerkt.

2 problemen kunnen worden bemerkt: 
1. Het detecteren van afstand is eenvoudiger op de GO1 in deze voorbeelden omdat wij met 1 camera punt werken. De GO1 heeft 2 ter beschikking om een afstandsbepaling te doen op basis van de afwijking tussen de 2 cameras naar hetzelfde punt toe. Maar voor dit voorbeeld zal een vooraf bepaalde grootte moeten bestaan voor het object je wilt detecteren, als ook een vooraf gedefinieerde afstand waarop je verwacht het voorwerp te zien.
2. Contour detectie verslechterd snel naarmate de lichtintensiteit afneemt. Met een meer dynamisch contrast in de Canny() methode kan dit in maten worden verbeterd.

Instelbare waardes zijn
``` 
known_height = 0.3  # meters, adjust based on the object you're detecting
focal_length = 900.0  # Approximation, adjust based on testing
```
en

`if cv2.contourArea(contour) > 200:  # Filter out small contours to reduce noise`


Commando in de directory:

  `python Contour_n_Dist.py`
door op Q te drukken sluit het python programma. 

Al direct zal het programma contouren tekenen rond de dichtstbijzijnde objecten. 