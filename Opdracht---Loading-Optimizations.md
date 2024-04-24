## [Adaptive media loading {21} en Use of webp or avif {23 en 24}]()

Helaas halen wij uit de RedPers database fotos die al in een bepaald format zijn gezet en die kunnen wij zelf helaas niet aanpassen. Dus voor de opdracht heb ik ervoor gekozen om het RedPers logo in verschillende formats aan de browser te bieden waardoor de ondersteunende browsers van het bepaalde format er ook een beetje op vooruit zal gaan kwa performance. Zie hieronder de HTML.
```html
                <picture>
                    <source srcset="/images/logo.avif" type="image/avif">
                    <source srcset="/images/logo.webp" type="image/webp">
                    <img src="/images/logo.png" class="logo_desktop" alt="Redpers logo">
                </picture>
```


## [Lazy Load Expensive Components / nr46]()

Op mijn homepagina staan de meest recentelijke artikelen (27) en elk artikel heeft een image, helaas kunnen we deze niet aanpassen kwa format of de originele size. Het lazy load attribuut zorgt ervoor dat foto's binnen de viewport pas worden geladen als die inzicht komen / in het viewport komen te staan. 

```html 

<img src="<%= post.jetpack_featured_media_url %>" class="article-img" alt="<%= post.jetpack_featured_media_alt_text ? 
                        post.jetpack_featured_media_alt_text : "" %>" loading="lazy" width="auto">

```

## [Prevent Layout Shifts and Repaints / nr60]()

Gebruik van aspect ratios : padding-top 

```css
padding-top: 5%;
```
^ Gebruik ik op meerdere plekken in mijn css

Fonts laden met fallbacks

```css
    --medium-text: 'Tiempos-Headline-Medium', sans serif;
    --regular-text: 'Tiempos-Headline-Regular', sans serif;
    --content-text: 'Inter', sans serif;
```




