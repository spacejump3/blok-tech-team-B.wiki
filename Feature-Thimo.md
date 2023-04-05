## Toevoegen van dieren aan favorieten

Binnen de applicatie heb ik het toevoegen van dieren aan favorieten en het verwijderen uit favorieten toegevoegd. Met deze feature kan de gebruiker dieren opslaan als een mogelijke keuze voor het adopteren. De dieren worden weergegeven in de `saved pets` pagina om later nog terug te kunnen zien.
<br></br>
<br></br>
![Schermafbeelding 2023-04-05 212028](https://user-images.githubusercontent.com/94388546/230184276-00274692-5349-47be-aea7-98cffea2bcf0.jpg)

## Werking van de feature

Om een dier te kunnen toevoegen aan favorieten zal er een knop moeten worden toegevoegd bij elk resultaat op de resultaten pagina. Met een post-request wordt er vervolgens voor gezorgd dat het dier wordt geüpdatet als 'liked'. Dit geldt ook voor het verwijderen uit favorieten.

Knop in `result.ejs` voor toevoegen aan favorieten:
```html
<form class="favoriteForm" method="post" action="/liked">
    <input type="hidden" name="petname" value="<%= pet.name %>">
    <button class="likeBtn" name="favorite" type="submit" value="<%= pet._id %>">Favorite</button>
</form>
```

Knop in `favorites.ejs` voor verwijderen uit favorieten:
```html
<form class="favoriteForm" method="post" action="/removelike">
    <input type="hidden" name="favoritename" value="<%= favorite.name %>">
    <button class="unlikeBtn" name="favorite" type="submit" value="<%= favorite._id %>">Remove</button>
</form>
```

Vervolgens moet er aan de database worden verteld dat het specifieke dier moet worden 'geliked'. In de volgende functie wordt het `_id` en de `name` van het specifieke dier opgehaald uit de knop. Het `_id` wordt gebruikt als filter waarbij deze wordt gebruikt om de `liked` van het dier te verander naar `true`. 

```javascript
exports.like = async (req, res) => {
    const favoritePetId = req.body.favorite

    const favoritePetName = req.body.petname

    const filter = { _id: new ObjectId(favoritePetId) }

    const updateDocument = { $set: { liked: true } }

    const update = await req.app.get('database').collection('pets').updateOne(filter, updateDocument)

    res.render('liked', { favoritePetLiked: `Succesfully added ${favoritePetName} to favorites!` })
};
```
Vervolgens wordt de gebruiker gestuurd naar een pagina waarin de naam van het dier wordt weergegeven en dat deze is toegevoegd aan favorieten.
<br></br>
![Schermafbeelding 2023-04-05 215726](https://user-images.githubusercontent.com/94388546/230193990-efb449b9-5d97-452f-b8d1-c2845053f5f7.jpg)
<br></br>

De functie voor het verwijderen van een dier uit favorieten werkt precies hetzelfde alleen wordt hier de `liked` weer veranderd naar `false`
```javascript
exports.removeLike = async (req, res) => {
   const favoritePetId = req.body.favorite

   const favoritePetName = req.body.favoritename

   const filter = { _id: new ObjectId(favoritePetId) }

   const updateDocument = { $set: { liked: false} }

   const update = await req.app.get('database').collection('pets').updateOne(filter, updateDocument)

   res.render('liked', { favoritePetLiked: `Succesfully removed ${favoritePetName} from favorites!` })
}
```
De gebruiker krijgt bij het verwijderen het volgende te zien:
<br></br>
![Schermafbeelding 2023-04-05 215746](https://user-images.githubusercontent.com/94388546/230194155-c5897cd7-3e86-4787-b4b5-d10bc055c1c6.jpg)
<br></br>

Om de dieren weer te geven die zijn toegevoegd aan favorieten wordt bij het bezoeken van de `saved pets` pagina de volgende functie gebruikt waarbij er wordt gekeken of de `liked` van het dier naar `true` is veranderd. Vervolgens worden deze dieren meegestuurd als data bij het renderen van de 'saved pets` pagina.
```javascript
exports.favorites = async (req, res) => {
   const query = { liked: true }

   const cursor = await req.app.get('database').collection('pets').find(query)

   const favorites = await cursor.toArray()

   res.render('favorites', { favorites })
}
```

Om deze data in op de pagina te laden wordt de volgende code gebruikt. Eerst wordt er gekeken of er wel favorieten zijn toegevoegd of niet, afhankelijk van het aantal `favorites` dat is gevonden. Daarna wordt er met een `forEach` gezorgd dat elke dier apart wordt weergegeven.

```ejs
<% if (favorites < 1) { %>
        <h2 class="zerostateFavoritesText">No pets have been saved yet! Click the button below to add favorites</h2>
    <% } else { %>
        <h2 class="zerostateFavoritesText">Here are your saved pets!</h2>
    <% } %>
    <div class="results">
        <% favorites.forEach((favorite) => { %>
            <div class="info"><img class="petpicture" src=" <%= favorite.images[0] %>" alt="photo of a pet" />
               <div><h2><%= favorite.name %></h2>
                    <h2><%= favorite.age %></h2>
                    <h2><%= favorite.soort %></h2>
                    <h2><%= favorite.trait %></h2>
                    <form class="favoriteForm" method="post" action="/removelike">
                        <input type="hidden" name="favoritename" value="<%= favorite.name %>">
                        <button class="unlikeBtn" name="favorite" type="submit" value="<%= favorite._id %>">Remove</button>
                        <a href="/result/<%= favorite._id %>">More info</a>
                    </form>
                </div>
            </div>
        <% }) %>
        <a href="http://localhost:4000/"><button>Add favorites</button></a>
    </div>
```
Als er nog geen dieren aan favorieten zijn toegevoegd, krijgt de gebruiker het volgende te zien bij het bezoeken van de `saved pets` pagina:
![Schermafbeelding 2023-04-05 220514](https://user-images.githubusercontent.com/94388546/230196590-4f05bae2-2b75-420f-b329-66c9ad8a2b7f.jpg)


