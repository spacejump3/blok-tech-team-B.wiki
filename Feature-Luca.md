# Registreren 🐰
Voor mijn feature heb ik registreren. Dit houdt in dat mensen een account kunnen aanmaken waarmee zij kunnen inloggen.
Ik heb er voor gezorgd dat de pagina in de juiste huisstijl is waardoor het goed past bij de rest van de website. Hieronder is de registreren pagina te zien.
![Registreren pagina](https://user-images.githubusercontent.com/96444157/229501301-f518d581-709d-48e0-9dce-b288cf332e69.png)
:--:
_Registreren pagina_

## Database 🗳️
In `MongoDB` heb ik een collectie users aangemaakt waar de gebruikers in komen te staan die zich registreren voor onze website.

![MongoDB collectie](https://user-images.githubusercontent.com/96444157/229502759-2cd00aeb-446d-4b42-bfe8-82b558105543.png)
:--:
_MongoDB database_

In deze collectie is de user id, username, email en wachtwoord terug te vinden. Dit is van belang omdat het niet mogelijk is dat een user zich meerdere keren kan registreren. Daarnaast is het belangrijk om deze data op te slaan zodat de user zich later kan inloggen met deze gegevens.

## Dubbel registreren ❌
Het is niet mogelijk om een account aan te maken met een email of username dat al geregistreerd is in de database. Dit is erg belangrijk omdat er zo geen dubbele accounts kunnen ontstaan wat ook de veiligheid van de site ondersteund. Wanneer je probeert te registreren met een email of username, wat al bekend is in de database, wordt dit afgekapt en wordt de user naar een error pagina geleid. Op deze pagina krijgt de user feedback over dat er al een account bestaat met deze data en kan de user ervoor kiezen om opnieuw een account te registreren. 
Omdat de user wordt afgekapt, wordt er niet dubbele data opgeslagen in de user collectie. Dit is fijn omdat het zo overzichtelijk en actueel blijft.
![Error pagina](https://user-images.githubusercontent.com/96444157/229505250-907e879f-ddf8-4fd0-947a-956ee73ea5ee.png)
:--:
_Error pagina_

## Hoe werkt het? 📝

