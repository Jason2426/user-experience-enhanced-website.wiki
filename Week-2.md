# [Analyseren 🌀 ]()
Wat ik graag wil gaan ontwerpen en bouwen deze week 🎯 

* Feedback van code review verwerken. Ook voor de performance. 

* Loading state voor de like button maken.

* Performance van de site verbeteren door diagnostics op te lossen van Lighthouse test. 

* Kijken of ik Lazy loading op een andere/effectievere manier zou kunnen toepassen.

* Luister knop verschillende states en functies bouwen zoals op pauze kunnen zetten. 

* Scroll progress bar maken voor detailpage / Scroll driven animations 

***

Ik wil graag dus deze week een loading state toevoegen aan mijn like knop en eventueel een loading state voor de hele home en detailpagina. Als er op de like button geklikt word en dit duurt langer als een bepaald aantal seconden laat dan een loader zien in de plaats van het like icoon [CSS Loaders](https://css-loaders.com/spinner/) en als die klaar is om te laden verander dan naar de succes state van de like knop. 

Daarnaast zal ik de site nogmaals kwa performance proberen te optimaliseren door te kijken hoe ik lazy loading eventueel nog effectiever zou kunnen toepassen en daarnaast nog meer diagnostics op te lossen van de lighthouse test. 

# [Bouwen 🌀]()

## [Analyseren 🌀]()
Feedback op Code Refactor verwerken. Keypoints : Kijken of ik het gebruik van partials handiger zou in kunnen zetten, Custom properties er slimmer in zetten in de plaats van het :root property. De @import rule vervangen door de link van de stylesheet op de gewilde paginas te zetten en het gebruik van feature queries minderen. 

## Partials gebruik 🧩

**Dynamische titel voor website per pagina**

/views/partials/head.ejs 

```ejs
 <title><%= title %></title>
```

/views/home.ejs 

```ejs
<%- include('./partials/head' , { title: 'Red Pers - Podium voor journalistiek' }) %>
```

/views/detail.ejs

```ejs
<%- include('./partials/head' , { title: post[0].title.rendered }) %>
```

## Custom properties slimmer inzetten 🛃 

Fallback styles toegepast voor huisstijl kleuren 

```css 
    /* Global colors */
    --main-bg-color: #F7F7F5;
    --main-bg-color: (#F7F7F5, white);
    --secondary-bg-color: #FFFFFF;
    --secondary-bg-color: var(#FFFFFF, white);
    --text-color: #000000;
    --text-color: var(#000000, black);
    --accent-color: #E84340;
    --accent-color: var(#E84340, red);
    --secondary-accent-color: #F2D930;
    --secondary-accent-color: var(#F2D930, yellow);
    --tertiary-accent-color: #5340E8;
    --tertiary-accent-color: var(#5340E8, rgb(83, 55, 241));
```

## @import vervangen 🛳️ 

/views/home.ejs

```html
    <link rel="stylesheet" href="/styles/main.css">
    <link rel="stylesheet" href="/styles/home.css">
```

/views/detail.ejs

```html 
    <link rel="stylesheet" href="/styles/main.css">
    <link rel="stylesheet" href="/styles/detail.css">
```


***

# [Bouwen 🌀 ]()

Dus als er op de button word geklikt en het duurt een bepaalde aantal seconden langer als ... wil ik het laad icoon laten zien totdat die van state zou kunnen veranderen. 

```html 

```

```css

```

```js

```