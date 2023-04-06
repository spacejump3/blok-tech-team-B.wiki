# Performance & Building: Afbeeldingen verkleinen met ***sharp***

## Wat is sharp
Sharp is een node module waarmee je afbeeldingen kan bewerken. Dit werkt goed in combinatie met de Multer module, die we al gebruikten om gebruikers afbeeldingen te laten uploaden en die op te slaan in de upload folder.

Wij gebruiken sharp om de geüploade afbeeldingen om te zetten naar *Webp*, een afbeeldings formaat ontwikkeld door Google wat is geoptimaliseerd voor het web, doordat het kleine bestanden zijn, maar toch goede kwaliteit.
Vervolgens snijden we de afbeeldingen bij tot precies 300px bij 300px. Dit heeft het voordeel dat alle afbeeldingen hetzelfde zijn.

Zo maken we op twee manieren de afbeeldingen kleiner, wat er voor zorgt dat ze sneller kunnen worden geladen. Dit is vooral belangrijk voor de afbeeldingen die door gebruikers worden geüpload, omdat dit over tijd tot heel veel kan oplopen. Dan maakt de grote steeds een groter verschil.

## Hoe werkt sharp
Sharp is makkelijk te installeren met `npm install sharp`. In controller waar we sharp gebruiken roepen we deze aan met

```js
const sharp = require('sharp')
```

Daarna gebruiken we sharp om de afbeeldingen na het uploaden bij te snijden en vervolgens te vervangen in de upload folder.

Als eerste bepalen we de nieuwe naam voor de afbeelding en vervangen we de extentie voor `.webp`

```js
const filename = `${file.destination}${new Date().getTime()}${file.originalname.split('.')[0]}.webp`
```

Daarna kunnen we onze bewerkingen doen.

```js
const resizedImage = await sharp(file.path)
	.resize({ width: 300, height: 300 }) //afbeelding bijsnijden
	.webp() //omzetten naar webp
	.toFile(filename) //afbeelding oplaan
```

Als laatste verwijderen we de onbewerkte afbeelding.

```js
fs.unlinkSync(file.path)
```

## Het verschil
Voor de laadtijden maakt dit nu niet zo'n heel groot verschil, maar zoals ik al eerder schreef, naarmate er meer afbeeldingen bij komen heeft deze verandering een grotere impact.

Wat we wel kunnen zien, is dat een afbeelding eerst verschillende grotes kon hebben van 31 KB tot 4,6 MB en dat nu alle afbeeldingen rond de 10 KB zitten.

|![voor het verkleinen van de afbeeldingen](./assets/voorwebp.png)|
|---|
|Voor het verkleinen van de afbeeldingen|

|![na het verkleinen van de afbeeldingen](./assets/nawebp.png)|
|---|
|Na het verkleinen van de afbeeldingen|
