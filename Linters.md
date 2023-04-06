# Linters regels 👩🏼‍⚖️
Voor dit onderdeel is het ook belangrijk dat iedereen op één lijn werkt. Dit zorgt voor minder werk op het eind.

## Algemeen 🔍
- Comments in het Nederlands
- Classes, variables in het Engels
- We gebruiken ESLint met prettier als plugin als formatter/linter

### HTML 👨🏽‍💻
- We gebruiken EJS als templating engine
- We gebruiken double quotes

### JavaScript ⚙️
- We gebruiken single quotes
- We sluiten niet af met ';' 
- We gebruiken ES6 functies
- We zetten een spatie tussen de conditionals en arguments. Voorbeeld:

```js
if (true) {
	return true
} else {
	return notTrue
}
```
- Daarnaast zetten we de 'else' naast de curly brackets

### CSS 🎨
- properties proberen we zoveel mogelijk te groeperen. We gebruiken deze website als voorbeeld https://9elements.com/css-rule-order/
- We gebruiken altijd hex codes voor kleuren
- We laten één regel ruimte tussen de property groepen. Voorbeeld:

Fout:
```css
li {
	list-style: none;
	background-color: #0003;
	margin: 1em;
	outline: #df851b solid 0.1em;
	box-shadow: 0.1em 0.1em 0.5em #0005, inset 0 0 0.2em #000;
	display: flex;
	flex-direction: column;
	justify-content: space-between;
	align-items: center;
}

```

Goed:
```css
li {
	display: flex;
	flex-direction: column;
	justify-content: space-between;
	align-items: center;
	
	margin: 1em;
	box-shadow: 0.1em 0.1em 0.5em #0005, inset 0 0 0.2em #000;
	outline: #df851b solid 0.1em;
	
	list-style: none;

	background-color: #0003;
}
```
### Gebruik van linter

Voor een linter gebruiken we ESLint met de Prettier plugin zodat er automatisch wordt gekeken of onze regels ook worden toegepast in de code. Hierbij worden de regels ook automatisch toegepast bij het veranderen/opslaan van de code voor het gemak.

De regels hebben we in een `.eslintrc.json` en een `.prettierrc.json` bestand gezet in de root die worden gebruikt voor het enforcen van de regels:
- `.eslintrc.json`:
```json
{
    "env": {
        "browser": true,
        "commonjs": true,
        "es2021": true,
        "node": true
    },
    "extends": ["eslint:recommended", "plugin:prettier/recommended"],
    "plugins": ["prettier"],
    "parserOptions": {
        "ecmaVersion": "latest"
    },
    "rules": {
        "indent": ["error", "tabs"],
        "linebreak-style": ["error", "windows"],
        "quotes": ["error", "single"],
        "semi": ["error", "never"],
        "no-console": "off",
        "no-unused-vars": "off"
    }
}
```
Hier is ook onder `"extends"` en `"plugins"` te zien dat Prettier wordt gebruikt.
<br></br>
<br></br>
- `.prettierrc.json`:
```json
{
	"printWidth": 80,

	"semi": false,

	"singleQuote": true,

	"tabWidth": 4,

	"useTabs": false,

	"trailingComma": "none",

	"endOfLine": "auto",

	"bracketSpacing": true
}
```
Dit staat gelijk aan de linter regels die eerder beschreven staan.

### Bronnen
- https://dev.to/andrewbaisden/how-to-use-eslint-and-prettier-for-code-analysis-and-formatting-1b4g
- https://prettier.io/docs/en/options.html
- https://prettier.io/docs/en/configuration.html
