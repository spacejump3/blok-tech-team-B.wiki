# Performance & Building

## Wat is het? 
Lazyloading is een techniek in webontwikkeling waarbij afbeeldingen, video's of andere media-inhoud pas worden geladen wanneer ze nodig zijn, in plaats van allemaal tegelijkertijd. Hierdoor kan de laadtijd van een webpagina worden verminderd en kan de prestatie van de website worden verbeterd.

Bij lazyloading wordt de media-inhoud bijvoorbeeld pas geladen wanneer de gebruiker naar beneden scrolt en de afbeelding of video in beeld komt. Dit wordt bereikt door het gebruik van JavaScript en de Intersection Observer API om te detecteren wanneer de media-inhoud zichtbaar is op het scherm en deze vervolgens dynamisch te laden.

Door het toepassen van lazyloading kan de website sneller worden geladen en kunnen de laadtijden van pagina's worden verkort, waardoor de gebruikerservaring wordt verbeterd.

## Hoe werkt het?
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
