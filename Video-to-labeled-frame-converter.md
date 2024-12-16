Met [frameMaker](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/frameMaker) kan je een video omzetten naar gelabelde frames, die vervolgens gebruikt kunnen worden voor het trainen van een object herkenningsmodel. De frames worden enkel op aanwezigheid gelabeld, er zijn geen polygon aanduidingen. De teruggegeven file is een csv.

Uitgewerkt om op Linux te draaien.

## Afhankelijkheden
- [Open_CV](https://sourceforge.net/projects/opencvlibrary/files/): Voor het verwerken van video's en het extraheren van frames.
- [Python](https://www.digitalocean.com/community/tutorials/install-python-windows-10): De programmeertaal die gebruikt wordt om het script uit te voeren.

## Configuratie

Open in [frameMaker](https://github.com/PhilipMulders/GO1_autonomous_walk/tree/master/frameMaker) een terminal.
Maak een virtual environment, en source hem:
``` 
python3 -m venv venv
source venv/bin/activate
``` 
Plaats een video in de /data/videos/ folder.
Verander de video verwijzing in de frameMaker.py file, onder regel 77:

` video_path = 'data/videos/20241129_112149.mp4' ` 

Start het project via de terminal met behulp van het volgend commando:

``` python3 frameMaker.py ```

De video wordt om de 10 frames bekeken. De gebruiker zal worden gevraagd met "s" of "n" de frames te beoordelen. "s" beduid in deze situatie de aanwezigheid van een object, "n" de afwezigheid. 

De frame wordt opgeslagen in /data/frames .

Een csv wordt opgemaakt met naam en object labeling, opgeslagen in de /data/ folder. Let op, met resize_to=(64, 64) wordt de afbeelding geresized naar 64x64 pixels. Ze horen te worden gecompresseerd om een lagere kern telling te hebben voor de input naar onze Tensorflow modellen. Onze toepassing beperkt zich tot 64x64 en 128x128.



