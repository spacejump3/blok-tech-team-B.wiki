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
Wanneer mensen zich willen registreren is het van belang dat zij een username, email en wachtwoord invoeren. Omdat de username en email in kleine letters moeten worden opgeslagen heb ik deze code gebruikt.
```javascript
exports.accountAanmaken = async (req, res) => {
    try {
        const username_filled = req.body.username.toLowerCase()
        const email_filled = req.body.email.toLowerCase()
        const password_filled = req.body.wachtwoord
```
Zoals hierboven is uitgelegd is het belangrijk dat gebruikers niet dubbel kunnen registreren en in de database kunnen komen. Hiervoor heb ik deze code gebruikt. Ten eerste wordt er gekeken of de gebruiker al in de database bestaat. Wanneer deze al bestaat wordt de gebruiker naar de error pagina doorgeleid.
```javascript
const userExist = await req.app.get('database').collection('users').findOne({
            $and: [
                { username: username_filled },
                { email: email_filled }
            ]
        })
        if (userExist) {
            res.render('error.ejs');
        }
```
Wanneer de gebruiker niet bestaat in de database wordt er een nieuwe toegevoegd met deze code
```javascript
 else {
            const hashedPassword = await bcrypt.hash(password_filled, 5)
            const newUser = {
                username: username_filled,
                email: email_filled,
                password: hashedPassword
            }

            await req.app.get('database').collection('users').insertOne(newUser)
            res.redirect('/profile')
        }
```