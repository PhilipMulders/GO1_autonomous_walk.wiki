Dit project bespreekt de files [cam_calib](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/cam_calib) en [pose_estim](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/pose_estim)
## Cam_calib
cam_calib is een uitwerking van het [volgende project](https://docs.opencv.org/4.x/dc/d43/tutorial_camera_calibration_square_chess.html).

Hiervoor werd een vierkant uitknipsel gebruikt voor van het voorbeeld's [bijbehorende afbeelding](https://github.com/opencv/opencv/blob/4.x/doc/pattern.png) .
Het uitgeprinte bord werd geprint tot op exact 2 cm zijkanten per vierkant. De grootte hiervan wordt beschreven in main.cpp onder `float squareSize = 2.0f;`

De calibratie file zal 2 matrix waardes geven als xml objecten. 
1. Camera matrix
2. distortie coëfficiënten; (de distortie waardes van de camera lens waar op we willen corrigeren)

Op basis van de afbeeldingen uit de /data/chess folder zullen bovenstaande 2 matrixen worden berekend. 
Er bestaat nog een 2de folder met klassieke schaakborden, maar de methode findChessboardCorners() vraagd een hoog zwart/wit contrast. Ongeacht de instellingen kon dit niet werkende worden gesteld.
Hier bemerken we dat het gebruik van zuiver open_cv onvoldoende zal zijn voor ons project.

De cam_params.xml file wordt gevormd in de /build/ map.

## pose_estim

De positie bepaling gebruikt de camera matrix en de distortie coëfficiënt om op basis van een meegeven afbeelding de afstand te bepalen.

![image](https://github.com/user-attachments/assets/0d8b322d-2701-45a7-b0be-880774ab7c00)

