# Linters

Write about how you implemented linters and how you researched them.

## Regeltjes

## ALGEMEEN
- Comments in het Nederlands.
- Classes, variables in het Engels
- We gebruiken prettier als formatter/linter

### HTML
- We gebruiken EJS als templating engine
- We gebruiken double qoutes

### JavaScript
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

### CSS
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


* What linters did you research and why did you chose a specific linter to install into your project?
* What formatters did you research and why did you chose a specific linter to install into your project?
* How are your linters and formatters being used? Through NPM run script? With an extension in your code editor?
* How did you configure the linters and what rules are you using?
