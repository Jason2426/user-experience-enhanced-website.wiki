## [Break the Web](https://github.com/Jason2426/break-the-web/wiki)
> Het Web laten 'breken' door features van het platform bewust uit te zetten. Internet snelheid, afbeeldingen, custom fonts, kleur, muis en JavaScript.

***

# [Analyseren 🌀](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)

Best fijn dat ik mijn code netjes en gestructureerd heb achtergelaten de vorige sprint, nu verder. Doelen voor deze sprint : Gestructureerd te werk blijven gaan, zoveel mogelijk functies client sided maken zoals de Luister knop, daarnaast nog even de like/share button styling aanpassen en de performance van de site optimaliseren door aangeboden principes.

**Week 1** 🎯 

* Client side shares/likes knop ontwerpen en werkend maken met verschillende states. 

* Client side voorlees knop ontwerpen en proberen werkend maken met verschillende states. 

* Performance van de website optimaliseren, nog even kijken hoe (PE, CLS, Tests, Lazy Loading). 
 
***

# [Ontwerpen 🌀 ](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)

### [Wireflow / UI States voor Like/Share knop 🖥️ ✏️ ](https://github.com/Jason2426/user-experience-enhanced-website/wiki/Ontwerpen#ui-states-voor-like-knop)
> Ontwerp in Figma voor verschillende UI states voor de like knop. Verschillende kleuren combinaties en dingen getest met als doel, zoveel mogelijk feedback voor de eindgebruiker.


***

# [Bouwen 🌀 ](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)
Waarom Client side beter is als Server side ? 
* Snellere interactie wat resulteert in betere performance 
* Minder serverbelasting 

### Stap 1 Core

Core Javascript voor Like Button, voorheen kreeg ik een error wat met de post slug te maken had maar dit heb ik kunnen oplossen door de post slug uit het input element the halen.

```js
/* Client sided like function */

//Add an event listener to the like button
document.getElementById("likeBtn").addEventListener("click", async(event) => {
   
    event.preventDefault();

    // Get the post slug from the hidden input field
    const postSlugInput = document.querySelector('input[name="slug"]');
    const postSlug = postSlugInput.value;

    try {
        // Send a POST request to the server to like the post
        const response = await fetch(`/detail/${postSlug}`, { 
            method: 'POST',
            headers: {
                // Setting the request header to specify JSON content
                'Content-Type': 'application/json' 
            },
            // Sending the post slug as JSON in the request body
            body: JSON.stringify({ slug: postSlug }) 
        });

        // If the response is successful 
        if (response.ok) {
            // Update the share count displayed on the client side
            const shareCountElement = document.getElementById("shareCount");
            // Incrementing the share count displayed on the client side
            shareCountElement.innerText = parseInt(shareCountElement.innerText) + 1; 
        //Otherwise log error
        } else {
            console.error('Error:', response.statusText);
        }
    } catch (error) {
        console.error('Error:', error);
    }
});
```
### Stap 2 Enhancements 

CSS Verschillende UI States

```css
Zero State 

button {
            display: inline-flex;
            align-items: center;
            border-radius: 2em;
            background-color: inherit;
            color: #AAAAAA;
            font-size: 1em;
            cursor: pointer;
            border: solid 1px #AAAAAA;
        }
```

```css
Hover State 

#likeBtn:hover {
            /* Your styles for the hover state of the third button element */
               border: solid 1px var(--accent-color);

               path {
                fill: var(--accent-color);
               }
        }
```

```css
Focus state 

#likeBtn:focus {
            path {
                fill: var(--accent-color);
               }
        }
```

```css
Succes state 

#likeBtn::after {
   border: solid 1px var(--accent-color);
}

```

```js
likeIcon.querySelector('path').setAttribute('fill', '#E84340');
```
***

# [Ontwerpen 🌀](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)  

### [Luister knop UI States Ontwerp in Figma](https://github.com/Jason2426/user-experience-enhanced-website/wiki/Ontwerpen#ui-states-voor-luister-knop)
> Luisterknop met verschillende UI States, dit is een idee nog niet concreet.

***

# [Bouwen 🌀](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)  

Stap 1 Core Javascript 

```js
/* Text to Speech function */

const luisterBtn = document.querySelector('.listen-btn');

luisterBtn.addEventListener('click', () => {
    const contentText = document.querySelector('.article-content').textContent;
    const speechSynthesis = window.speechSynthesis;
    const speechText = new SpeechSynthesisUtterance(contentText);
    speechText.lang = 'nl-NL'; // Set language to Dutch
    speechText.rate = 0.75; // Adjust the rate to make it slower
    // speechText.volume = 0.75; // Adjust the volume
    speechSynthesis.speak(speechText);
});

````

Stap 2 CSS Enhancements

```css

/* Vervolg in week 2, eerst performance optimaliseren */ 

```

***

# [Analyseren 🌀]()

Een oplossing zoeken voor het toevoegen van ALT teksten voor alle images op de website, na de break the web deeltaak ben ik er achter gekomen dat veel websites dit niet doen of vergeten te doen. Het beste zou zijn als RedPers zelf voor alle images in de database een speciaal object maken bvb : alt_tekst met bijpassende ALT teksten voor alle images die wij dan in de code zouden kunnen aanroepen. RedPers zou bvb alt teksten kunnen genereren aan de hand van AI. 

### [Bouwen 🌀]() 

Eventuele oplossing om alt teksten toe te voegen aan alle images. 
```html

 <img src="<%= post.jetpack_featured_media_url %>" class="article-img" alt="<%= post.jetpack_featured_media_alt_text ? 
  post[0].jetpack_featured_media_alt_text : "" %>">

```
Naast het toevoegen van alt teksten wil en heb ik ook het loading="lazy" element toegevoegd aan al mijn image elementen op de homepagina, wat de performance van de website ook zal verbeteren. Het enige wat hier dan dus mist zijn alt teksten voor alle images maar dat zou RedPers zelf moeten regelen. Daarnaast moet ik nog even kijken hoe ik het zo ga instellen dat alleen zichtbare fotos als eerst geladen worden. 

***

# [Analyseren 🌀 ]()

Mijn website doet het al redelijk goed kwa performance maar ik zal kijken of ik dit nog zou kunnen optimaliseren door naar de diagnostics van de lighthouse test te kijken. 

Een van de diagnostics die veel KiB zou kunnen besparen en dit zou de speed index kunnen verbeteren. Hieronder de link met uitleg om het op te lossen

### [Properly size images](https://developer.chrome.com/docs/lighthouse/performance/uses-responsive-images/?utm_source=lighthouse&utm_medium=devtools)

# [Bouwen 🌀 ]()






