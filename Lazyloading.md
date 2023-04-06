# Performance & Building

## Wat is het?📄
Lazyloading is een techniek in webontwikkeling waarbij afbeeldingen, video's of andere media-inhoud pas worden geladen wanneer ze nodig zijn, in plaats van allemaal tegelijkertijd. Hierdoor kan de laadtijd van een webpagina worden verminderd en kan de prestatie van de website worden verbeterd.

Bij lazyloading wordt de media-inhoud bijvoorbeeld pas geladen wanneer de gebruiker naar beneden scrolt en de afbeelding of video in beeld komt. Dit wordt bereikt door het gebruik van JavaScript en de Intersection Observer API om te detecteren wanneer de media-inhoud zichtbaar is op het scherm en deze vervolgens dynamisch te laden.

Door het toepassen van lazyloading kan de website sneller worden geladen en kunnen de laadtijden van pagina's worden verkort, waardoor de gebruikerservaring wordt verbeterd.

## Hoe werkt het?💬
Ten eerste hebben we een javascript bestand aangemaakt genaamd `intersectionObserver.js`. Hier draait de code van de intersection observer in combinatie met lazyloading. Deze code is gebruikt
```javascript
const targets = document.querySelectorAll('.petpicture');

const observer = new IntersectionObserver((entries, observer) => {

  entries.forEach(entry => {
    if (entry.isIntersecting) {
      const lazyImage = entry.target;
      lazyImage.src = lazyImage.dataset.src;
      lazyImage.classList.remove('petpicture');
      observer.unobserve(lazyImage);
    }
  });
});

targets.forEach(target => {
  observer.observe(target);
});
```
In ons ejs bestand hebben we een script tag geplaatst en bij de image een loading="lazy" toegevoegd.
```ejs
<script src="/static/intersectionObv.js"></script>
```

## Hoe ziet het eruit? 🫣
Nadat de user de form heeft ingevuld over welk dier bij diegene past, komen er veel resultaten uit. Met lazyloading zorgen we ervoor dat niet gelijk alle images worden ingeladen maar er op gewacht wordt tot dat deze in beeld komen. Hieronder is een foto te zien waarbij de eerste paar foto's op beeld staan:
![eerste images](https://user-images.githubusercontent.com/96444157/230386279-9d32eb32-7e28-4be0-bfca-acd9e7643645.jpg)

Zodra je naar onder scrolt worden de andere images ook ingeladen.
![alle images](https://user-images.githubusercontent.com/96444157/230386572-abcee59a-a18e-41e2-a788-f91896b2c3d6.jpg)

