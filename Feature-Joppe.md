# Nieuwe dieren toevoegen
De feature die ik voor deze applicatie heb gemaakt is het formulier om nieuwe dieren toe te voegen. Via dit formulier kan een dieren asiel bijvoorbeeld dieren toevoegen. Een gebruiker kan deze dieren vervolgens vinden in de matching feature.
  
Om dit goed te laten verlopen moet de data natuurlijk op zo een manier in de database komen dat de matching feature hier gebruik van kan maken. Verder heb ik ook de sessie van de inlog feature gebruikt om er voor te zorgen dat de persoon die het dier plaats aan de advertentie gekoppeld wordt.

## Het formulier
![Post Feature](./assets/post-feature.png)

## De werking
Veel van de frontend is hetzelfde gebleven als mijn individuele feature, zoals de afbeeldings input en het versturen van het formulier. Zie hiervoor: [Blok Tech Joppe Koops: Client-side Component](https://github.com/joppekoops/blok-tech/wiki/Component)

Vooral in de back-end heb ik aanpassingen moeten doen om mijn feature samen te laten werken met de andere features.

### Data verwerken
```js
let images = []

req.files.forEach((file) => {
    images.push(file.path)
})

let traits = []

req.body.trait.forEach((trait) => {
    traits.push(xss(trait))
})
```

Met deze code zet ik de images en de checkboxes om naar een array, omdat de eerdere data zo was op geslagen en de matching feature daarmee werkt.

```js
let newPet = {
    date: new Date(),
    userid: new ObjectId(req.session.userid),
    age: xss(req.body.age),
    name: xss(req.body.name),
    species: xss(req.body.species),
    trait: traits,
    images: images,
    liked: false,
    comments: []
}
```

Vervolgens maak ik het opject aan voor de database. Hierbij haal ik de door de gebruiker ingevulde data door `xss()`.

Andere form validatie die bijvoorbeeld controleerd of alle velden zijn ingevuld gebeurt in de front-end. Dit betekend wel dat de gebruiker die kan uitschakelen, maar een gebruiker die een normale advertentie wil plaatsen zal dit nooit doen.

### Data structuur
![Database collectie voor de dieren](./assets/post-feature-database.png)

Vervolgens komt de data in de database. Ik heb de structuur hetzelfde gehouden, zoals die al in de applicatie van Luca was en een paar extra velden toegevoegd die voor andere features nodig waren. De userid zodat de advertentie aan een gebruiker is gekoppeld, een liked veld om in op te slaan of de advertentie geliked is en een comments array om comments in op te slaan.

### Afbeeldingen opslaan
Afbeeldingen opslaan doe ik met multer. Omdat er per afbeeldingen meerdere advertenties zijn wilde ik per advertentie een nieuw mapje aan maken met de ObjectId als naam. Dit deed ik met de volgende code.

```js
const storage = multer.diskStorage({
	destination: (req, file, callback) => {

		let id = new ObjectId()

		if(!fs.existsSync(`static/upload/${id}`)) {
			fs.mkdirSync(`static/upload/${id}`, { recursive: true });
		}

		callback(null, `static/upload/${id}`)
	},
	filename: (req, file, callback) => {
		callback(null, file.originalname)
	}
})
```

Dit bleek helaas niet mogelijk te zijn, omdat de destination voor elke afbeelding op nieuw wordt bepaald. Daardoor kwam elke afbeelding in zijn eigen map.

Omdat elke afbeelding hierdoor los in de upload map moet, voeg ik nu aan elke afbeelding de timestamp toe, zodat er niet twee afbeeldingen met één naam kunnen zijn.

```js
const storage = multer.diskStorage({
	destination: (req, file, callback) => {

		callback(null, `static/upload/`)
	},
	filename: (req, file, callback) => {
		callback(null, `${new Date().getTime()}${file.originalname}`)
	}
})
```