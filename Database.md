# MongoDB 🔑
Om onze data op te slaan gebruiken wij `MongoDB.` In deze applicatie hebben wij een een test database waarin verschillende collecties zijn. Deze collecties gebruiken wij voor de verschillende features. Hieronder zullen we de verschillende collecties toelichten.


## Collectie pets 🐱
De collectie **pets** wordt gebruikt voor verschillende dingen/features:
- De dieren die gematcht kunnen worden aan mensen
- De dieren die zijn geüpload door users
- De like feature
- De comment feature slaat de comments op in een array

## Collectie users 🤴🏽
De collectie **users** wordt gebruikt voor verschillende dingen/features:
- Registreren feature
- De login feature kijkt of er een email van deze gebruiker in de database staat
- Er wordt gecheckt of er niet een dubbele email of username wordt gebruikt
- Als check of de gebruiker bestaat
- Om informatie over de gebruiker te vinden bij een gebruikers id
