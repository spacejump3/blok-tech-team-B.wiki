# Performance & Building 🏠

## Wat is gzip? 📜
Gzip is een compressie-algoritme dat wordt gebruikt om de grootte van webpagina's en andere bestanden te verminderen. Wanneer een browser een webpagina laadt, kan de server waarop de pagina wordt gehost, de pagina comprimeren met gzip voordat deze wordt verzonden. Dit betekent dat de pagina sneller kan worden gedownload en dat er minder gegevens hoeven te worden overgedragen, waardoor de laadtijd van de pagina wordt verminderd.

## Hoe werkt gzip? 🙇🏼‍♀️
Ten eerste installeer je de compression module
```
npm install compression
```

Daarna importeer je deze in de index.js bestand
```javascript
const compression = require('compression')
```

Uiteindelijk voeg je de middleware functie toe 
```javascript
app.use(compression())
```

## Hoe ziet het eruit? 💨
Nadat we gzip in onze applicatie hebben geïmplementeerd, bekeken we of we een verschil zagen bij onze server reactie. We hebben gekeken naar de laadtijd van alle bestanden. Hieronder ziet u de vergelijking.
![voor gzip](https://user-images.githubusercontent.com/96444157/230353471-d92d2a6a-bbc5-452d-aeef-5bc1d0f7dc98.jpg)
:--:
_Voor gzip_

![na gzip](https://user-images.githubusercontent.com/96444157/230353572-d0d34408-5928-4a73-85f2-04fb61162ffb.png)
:--:
_Na gzip_

