# Week 2 

# [Analyseren 🌀 ]()
🎯 Voor deze week

* Performance van de site verbeteren door diagnostics op te lossen van Lighthouse test en door aangeboden principes. 

* Feedback van code review verwerken voor de performance.

* Scroll progress bar maken voor detailpage / Scroll driven animations. 

Ik wil dus graag deze week de performance van mijn website nogmaals proberen te optimaliseren door de aangeboden principes van deze week toe te passen op mijn project. Daarnaast ga ik ook de feedback van Krijn voor de code review verwerken wat ook gaat zorgen voor een betere performance. Als ik weet hoe, wil ik graag ook een loading state toepassen voor meerdere functies en sections op mijn pagina.

Als ik tijd over heb eventueel een Scroll progress bar maken voor de detailpage aan de hand van Scroll driven animations, dit zou ik ook eventueel de volgende sprint kunnen doen. 

Loading state maken als de gebruiker naar een ander pagina gaat https://antinomy.studio/ in volgende sprint?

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

## Feature queries effectiever toepassen ❔ 

Voor bepaalde properties is de supports rule handig bijvoorbeeld display flex of grid maar voor veel voorkomende properties zoals margins en paddings niet. Hiervoor had ik ook feature queries geschreven maar die waren onnodig dus heb ik die weggehaald. Daarnaast zou ik ook een feature query kunnen schrijven met meerdere properties in de plaats voor aparte classes.

[FAQ about Supports rule](https://www.sitepoint.com/an-introduction-to-css-supports-rule-feature-queries/#:~:text=The%20%40supports%20rule%20is%20commonly,don't%20support%20these%20features.)
> What are some common use cases for the @supports rule?
The @supports rule is commonly used to progressively enhance a website by applying advanced CSS features only if they’re supported by the browser. This can include things like CSS Grid, Flexbox, custom properties, and more. It’s also used to provide fallback styles for browsers that don’t support these features.


***

# [Bouwen 🌀]()

### Opdracht Responsive Images  

Helaas halen wij uit de RedPers database fotos die al in een bepaald format zijn gezet en die kunnen wij zelf helaas niet aanpassen. Dus voor de opdracht heb ik ervoor gekozen om het RedPers logo in verschillende formats aan de browser te bieden waardoor de ondersteunende browsers van het bepaalde format er ook een beetje op vooruit zal gaan kwa performance. Zie hieronder de HTML.

```html

       <picture>
            <source srcset="/images/logo.avif" type="image/avif">
            <source srcset="/images/logo.webp" type="image/webp">
            <img src="/images/logo.png" class="logo_desktop" alt="Redpers logo">
        </picture>

```

***

# [Testen 🌀]()

Na de code refactor en wat andere dingen te hebben aangepast nogmaals de lighthouse test doen om te kijken of er verbeteringen zijn geboekt. 

Testresultaten vorige sprint om te kunnen vergelijken : [Resultaten](https://github.com/Jason2426/the-web-is-for-everyone-interactive-functionality/wiki/Week-2-%F0%9F%8C%80#test-fase-2-)

### Voorpagina/Home

> Desktop
<img width="418" alt="" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/6efa7819-2198-4c19-9405-4511e046afea">

> Mobiel
<img width="418" alt="" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/033bb757-9a47-4608-856d-ac44c0777546">

### Detailpage/Artikel pagina

> Desktop 
<img width="418" alt="" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/aa7507ea-fcb1-48c2-9bc0-1876b790e352">

> Mobiel
<img width="418" alt="" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/93d0be1e-8503-4c5e-9843-df6fe9147d91">

## [Analyseren 🌀]()

De scores zijn redelijk hetzelfde gebleven maar de SEO is daarin tegen wel veel verbeterd door wat meer [Meta info](https://developer.chrome.com/docs/lighthouse/seo/meta-description/?utm_source=lighthouse&utm_medium=devtools) toe te voegen. Er zijn en blijven een paar diagnostics die ik helaas niet eenvoudig zou kunnen oplossen, bijvoorbeeld 'Properly size images' omdat wij als RedPers de fotos uit een database halen die eigenlijk veels te groot zijn. Daarnaast heb ik wel geprobeerd om het logo en de auteurs foto in verschillende formats aan de browser te bieden als die ze ondersteund wat de performance een klein beetje heeft kunnen verbeteren. 

### [Bouwen 🌀]()

Optimaliseren SEO 

```html 
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="author" content="Jason">
    <meta name="title" content="RedPers podium voor journalistiek">
    <meta name="description" 
    content="Red Pers is hét podium voor journalistieke ontwikkeling,
     door studenten en jongeren. Verfrissend en Vastberaden.">
```

***

# [Analyseren 🌀 ]()

**Code review 26 April met Justus en Berat**
> Cool dat je een promise al gebruikt. Je kan hier de diepte in de duiken en verder gaan, maar dat hoeft niet. Je snapt de code die je geschreven hebt en kan deze ook uitleggen als het gevraagd wordt, op bepaalde dingen zoals de catch:error's moet je nog naar kijken, ook op de manier waar je jouw variable schrijft.

> Kies 1 van de manieren van code schrijven en pas die constitent toe. Je schrijft dezelfde code in andere documenten op een andere manier.

> Alles heeft te maken met de Clean-Coding, het is nu belangrijk te kijken hoe je zo net mogelijke code kan schrijven. Dat is een volgende slag die je kan maken.

Tijdens de code review heb ik aantekeningen gemaakt voor punten waar ik mijn code op zou kunnen optimaliseren. Zie de aantekeningen hieronder.

```html 
/* Notes */ 

- Alle variables bij elkaar zetten en pas na de imports in het document [x]

- Alle roots eerst definieren. [x]

- regel 64 , 65 onnodig om variable weer aan te maken. Reques.params.slug in de plaats van ${postSlug}.[x]

- Regel 53 likeBtn?.addEventListener.[x]

- likeIcon en andere variablen buiten de functie declareren.  [x]

- Een aanroep per promise.all, misschien graphQ. [0]

- Eventueel map en of filter gebruiken in de plaats van forEach. [0]

- Eerste twee images normaal en de rest op lazy loading.[0]

- Regel 76 onnodige catches weghalen [0]

- Script js functies eventueel opsplitsen. [0]

- 53 async hoef ik niet te gebruiken. [0]
```

***

# [Bouwen 🌀]()

Zie hieronder de commits voor het verbeteren van mijn Server js en Script js code. 

### [Server JS commit 1](https://github.com/Jason2426/user-experience-enhanced-website/commit/70675bdc629c308ab8819c5178cbede30c3895d8)
> Alle url variables bij elkaar gezet en onnodig aangemaakte variables in een GET verwijderd. 

### [Server JS en Script JS commit 2](https://github.com/Jason2426/user-experience-enhanced-website/commit/929f78133ccc13cb712b15b118b99bd67f49f7df)
> Onnodige if statements in script js verwijderd en '?' toegepast. Variables en selectors buiten click event gezet. Onnodig aangemaakte variables in functies verwijderd

### [Server JS commit 3](https://github.com/Jason2426/user-experience-enhanced-website/commit/635cfdd71bbc8e21463e853298c0586c3175577f)
> Gebruik van .map functie in de plaats van een foreach En onnodige .catch blocks verwijderd. 

***

# [Testen 🌀]()

Om nogmaals te kijken of de performance erop vooruit is gegaan na het optimaliseren van mijn JS code, heb ik weer de lighthouse test gedaan. Zie hieronder de resultaten. 

> Desktop Voorpagina
<img width="450" alt="Screenshot 2024-05-04 at 23 55 37" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/3dfa6e1b-9263-41a8-80d5-a3fab849707f">

> Mobiel Voorpagina
<img width="450" alt="Screenshot 2024-05-04 at 23 59 38" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/dbe53a91-ac33-475c-b331-906c351d9825">

> Desktop Detailpage
<img width="450" alt="Screenshot 2024-05-05 at 00 06 07" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/40b9967d-ff32-495a-8dff-2d7759c9e6cb">

> Mobiel Detailpage
/// 

## [Analyseren 🌀 ]()
De resultaten zijn nogmaals redelijk hetzelfde gebleven het grootste probleem bij het optimaliseren van de performance ligt nog steeds bij 'Properly size images' wat wij als RedPers niet kunnen doen omdat we de foto's uit een DB halen en die al groot zijn en vaste waardes hebben. 

Ik heb ook alle errors die in de console log terecht kwamen opgelost wat de performance waarschijnlijk een klein beetje heeft kunnen verbeteren en daarnaast heb ik ook mijn Javascript geoptimaliseerd waarin ik onnodige JS uit mijn code gehaald heb. 

***
***
***

# Week 3

# [Analyseren 🌀]() 

**[Can I use - View transitions](https://caniuse.com/?search=view%20transition)** word nog niet gesupport door alle browsers om deze reden schrijven we altijd een if statement om te checken of de browser de API support. Zo niet hebben we een fallback functie klaar staan.

### [Bouwen 🌀]()

>HTML
```html 
// Stelt de instellingen in van de overgangsweergave
<meta name="view-transition" content="same-origin" />

```

> Javascript code - VTA
```js
// Definieer een functie genaamd spaNavigate met een parameter genaamd data
function spaNavigate(data) {
  // Controleer of de browser deze API niet ondersteunt - Progressive Enhancement
  if (!document.startViewTransition) {
    // Voer een update van de DOM uit op een of andere manier met de data
    updateTheDOMSomehow(data);
    // Cancel de functie hier als er geen ondersteuning is voor de API
    return;
  }

 // Maak een snapshot van huidige staat
  document.startViewTransition(() => updateTheDOMSomehow(data));
}
```

> CSS crossfade animatie van chrome documentatie
```css
@keyframes fade-in {
    from { opacity: 0; }
  }
  
  @keyframes fade-out {
    to { opacity: 0; }
  }
  
  @keyframes slide-from-right {
    from { transform: translateX(50px); }
  }
  
  @keyframes slide-to-left {
    to { transform: translateX(-50px); }
  }
  
  ::view-transition-old(root) {
    animation: 120ms cubic-bezier(0.4, 0, 1, 1) both fade-out,
      400ms cubic-bezier(0.4, 0, 0.2, 1) both slide-to-left;
  }
  
  ::view-transition-new(root) {
    animation: 180ms cubic-bezier(0, 0, 0.2, 1) 150ms both fade-in,
      400ms cubic-bezier(0.4, 0, 0.2, 1) both slide-from-right;
  }

```

### [Analyseren 🌀]()

Wat ik net heb gebouwd is een simpele crossfade view-transition uit de [documentatie](https://developer.chrome.com/docs/web-platform/view-transitions/#the_simplest_transition_a_cross-fade) van Chrome voor Devs. 

Nu wil ik gaan proberen om een andere view-transition te bouwen iets wat lijkt op die van [Antinomy studios](https://antinomy.studio/) aan de hand van view-transition op multi-apps. Gekregen documentatie van krijn : [Getting started with view transitions on multi-page apps](https://daverupert.com/2023/05/getting-started-view-transitions/)

### [Ontwerp 🌀]() 

Simpel ontwerp schets, nog niet helemaal concreet maar tijdens het bouwen zal ik kijken hoe ver ik kom en of ik het mooier zou kunnen maken. 


<img width="500px" src="https://github.com/Jason2426/user-experience-enhanced-website/assets/143999883/a87a7df1-c5dd-4237-bb54-a9f12acb717c">

### [Bouwen 🌀]()

```html
<a href="/detail/<%= post.slug %>" aria-label="<%- post.title.rendered %>" tabindex="0"
style="view-transition-name= <%- post.id %>;">
```

***

## [Integreren 🌀 ]()

De site staat live op : [RedPers Live Website - Via Cyclic ](https://weak-lime-hatchling-cape.cyclic.app/)



