# Reacties toevoegen
Mijn feature is reacties toevoegen aan dieren. Als je bent ingelogd op een account is het mogelijk om op een specifieke dier te klikken en dan een reactie daarop toe te voegen. Je kan ook zien wie de reactie heeft geplaatst en hoe lang geleden de reactie is geplaatst.

## De feature
Om de feature te maken, moest er eerst een focus pagina gemaakt worden waar je alleen maar 1 dier ziet. Op die pagina kan je meerdere foto's van het dier zien en ook natuurlijk reacties plaatsen.

![image](https://user-images.githubusercontent.com/112871518/230160216-e9126273-44fc-458a-8681-e87544c39124.png)

Zoals je ziet, zie je de naam van het dier en extra afbeeldingen die bij die specifieke kat horen. Daaronder staat een simpele formulier met een tekst veld waar je je reactie in kan zetten. Als je niet bent ingelogd, wordt je eerst verstuurd naar de login pagina. Als je wel bent ingelogd kan je een reactie plaatsen.


## Hoe werkt het

### Single animal page

Ik heb allereerst een functie om een pagina te laden van het specifieke dier die je hebt aangeklikt. Ik heb dus eerst link die naar `/result/<%= pet._id %>` gaat:

```html
<form class="favoriteForm" method="post" action="/liked">
    <input type="hidden" name="petname" value="<%= pet.name %>">
    <button class="likeBtn" name="favorite" type="submit" value="<%= pet._id %>">Favorite</button>
    <a class="anchor-button" href="/result/<%= pet._id %>">More info</a>
</form> 
```

Dan heb ik in JavaScript een functie die deze specifieke object_id zoekt van het dier waar je op hebt geklikt:

```js
exports.loadSingleAnimal = async (req, res) => {
	try {
		let resultPet = await req.app.get('database').collection('pets').findOne({
			_id: new ObjectId(req.params.id)
		})

		let sortedComments = resultPet.comments.sort((current, next) => {
			return new Date(next.date) - new Date(current.date)
		})
		
		for(let comment of sortedComments) {
			comment.username = await getUsername(comment.userId, req)
		}

		res.render('single-animal', {resultPet, sortedComments})
	}
	catch (err) {
		console.log(err.stack)
	}
}
```

In `loadSingleAnimal` staan ook functies die ervoor zorgen dat de username wordt gepakt en dat de comments op de juiste volgorde worden laten zien (nieuw naar oud).

### Reacties toevoegen

De code van het reageren zelf ziet er zo uit:

```js
exports.createComment = async (req, res) => {

	if(await req.app.get('database').collection('users').findOne({_id: new ObjectId(req.session.userid)}) == null) { 
		res.redirect('/login') 
		return
	}
	const petId = req.body.petId
	let resultPet = await req.app.get('database').collection('pets').findOne({
		_id: new ObjectId(petId)
	})

	let comments = resultPet.comments
	
	comments.push({
		userId: new ObjectId(req.session.userid),
		comment: req.body.comment,
		date: new Date()
	})

	let pushComment = await req.app.get('database').collection('pets').updateOne(
		{_id: new ObjectId(petId)}, {$set:{comments: comments}}
	)


	res.redirect(`/result/${petId}`)

}
```

Als eerst wordt er gecheckt of iemand is ingelogd. Als dat niet zo is, wordt je naar de inlogpagina gestuurd. Dan moeten we het object (`resultPet`) van het dier in de database vinden, want we willen de comments aan `resultPet` toevoegen. Dan hebben we een `comments.push`. Die zorgt ervoor dat iets wordt toegevoegd aan de comments array in `resultPet`. En als laatst gebruiken we `updateOne` om daadwerkelijk de database up te daten met de nieuwe toegevoegde comment.

### Gebruikersnaam vinden
We hebben ook een functie nodig om de gebruikersnaam te tonen. Die ziet er zo uit:

```js
const getUsername = async(userId, req) => {
	try {
		let username = await req.app.get('database').collection('users').findOne(
			{_id: new ObjectId(userId)},
			{projection: {username: 1, _id: 0}})
		return username.username
	}
	catch (err) {
		console.log(err.stack)
	}
}
```

We zoeken eerst in de database naar de collection `users`. En van die collectie willen we alleen de property `username` terughalen (en dus niet het id). 

### Reacties in EJS

```html
    <% sortedComments.forEach((comment) => { %>
        <div class="comment">
            <h2><%= comment.username %></h2>
            <p><%= timeSince(new Date(comment.date)) + " ago" %></p>
            <p><%= comment.comment %></p>
                <!-- bron: https://stackoverflow.com/questions/3177836/how-to-format-time-since-xxx-e-g-4-minutes-ago-similar-to-stack-exchange-site -->
                <%
                function timeSince(date) {

                    var seconds = Math.floor((new Date() - date) / 1000);
                  
                    var interval = seconds / 31536000;
                  
                    if (interval > 1) {
                      return Math.floor(interval) + " years";
                    }
                    interval = seconds / 2592000;
                    if (interval > 1) {
                      return Math.floor(interval) + " months";
                    }
                    interval = seconds / 86400;
                    if (interval > 1) {
                      return Math.floor(interval) + " days";
                    }
                    interval = seconds / 3600;
                    if (interval > 1) {
                      return Math.floor(interval) + " hours";
                    }
                    interval = seconds / 60;
                    if (interval > 1) {
                      return Math.floor(interval) + " minutes";
                    }
                    return Math.floor(seconds) + " seconds";
                  }
                  var aDay = 24*60*60*1000;
                %>
        </div>
      <% }) %>
```

Voor de comments gebruik ik een `forEach` om alles langs te gaan zodat elke comment wordt geladen. Voor de '1 day ago' tekst heb ik een stukje code gebruik die dat voor me doet. Op die manier kan je mooi zien hoe lang geleden een comment is geplaatst.