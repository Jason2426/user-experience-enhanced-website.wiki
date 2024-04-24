# [Analyseren 🌀 ]()
🎯 Voor deze week

* Feedback van code review verwerken, natuurlijk ook voor de performance.

* Loading state voor de like button maken.

* Performance van de site verbeteren door diagnostics op te lossen van Lighthouse test. 

* Kijken of ik Lazy loading op een andere/effectievere manier zou kunnen toepassen.

* Luister knop verschillende states en functies bouwen zoals op pauze kunnen zetten. 

* Scroll progress bar maken voor detailpage / Scroll driven animations 

Ik wil graag dus deze week een loading state toevoegen aan mijn like knop en eventueel een loading state voor de hele home en detailpagina. Als er op de like button geklikt word en dit duurt langer als een bepaald aantal seconden laat dan een loader zien in de plaats van het like icoon [CSS Loaders](https://css-loaders.com/spinner/) en als die klaar is om te laden verander dan naar de succes state van de like knop. 

Daarnaast zal ik de site nogmaals kwa performance proberen te optimaliseren door te kijken hoe ik lazy loading eventueel nog effectiever zou kunnen toepassen met een fallback functie voor oudere browsers en door daarnaast nog meer diagnostics op te lossen van de lighthouse test. 

***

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

Een lokale variable aangemaakt voor een margin die ik vaak gebruik in de desbetreffende stylesheet ongv 10x en een padding variable gemaakt. Zie de CSS hieronder. 

/public/styles/detail.css

```css 
main {
    --default-margin : 5%;
    align-items: center;
    margin: var(--default-margin);
    margin-top: clamp(3rem, 2.5vw, 2rem);
}

.action-bar {
        margin-top: calc(var(--default-margin));

h2 {
    --h2-padding: 20px;
    padding-left: var(--h2-padding);
    padding-right: var(--h2-padding);
}
```

## @import element vervangen in stylesheets 🛳️ 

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

# [Bouwen 🌀]()

### Opdracht Responsive Images  

Helaas halen wij uit de RedPers database fotos die al in een bepaald format zijn gezet en die kunnen wij als devs helaas niet aanpassen. Dus voor de opdracht heb ik ervoor gekozen om het RedPers logo in verschillende formats aan de browser te bieden waardoor de ondersteunende browsers van het bepaalde format er ook een beetje op vooruit zal gaan kwa performance. Zie hieronder de HTML.

```html

       <picture>
            <source srcset="/images/logo.avif" type="image/avif">
            <source srcset="/images/logo.webp" type="image/webp">
            <img src="/images/logo.png" class="logo_desktop" alt="Redpers logo">
        </picture>

```