## [Break the Web](https://github.com/Jason2426/break-the-web/wiki)
> Het Web laten 'breken' door features van het platform bewust uit te zetten. Internet snelheid, afbeeldingen, custom fonts, kleur, muis en JavaScript.

***

## [Analyseren 🌀](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)

Best fijn dat ik mijn code netjes en gestructureerd heb achtergelaten de vorige sprint, nu verder. Doelen voor deze sprint : Gestructureerd te werk blijven gaan, zoveel mogelijk functies client sided maken zoals de Luister knop, daarnaast nog even de like/share button styling aanpassen en de performance van de site optimaliseren door aangeboden principes.

🎯 

* Shares/Likes knop fixen met ontwerp verschillende states. < Ook client side maken

* Client side voorleesknop ontwerpen en maken. 

* Site kwa performance verbeteren.
 
***

## [Ontwerpen 🌀 ](https://d33v4339jhl8k0.cloudfront.net/docs/assets/5d92648a2c7d3a7e9ae1cfab/images/5e72b5f504286364bc96e951/file-PTMC3sn5R3.png)

### [Wireflow / User experience States voor Like/Share knop 🖥️ ✏️ ](https://github.com/Jason2426/user-experience-enhanced-website/wiki/Ontwerpen#ui-states-voor-like-knop)
> Ontwerp in Figma voor verschillende UI states voor de like knop.


***

## [Bouwen 🌀 ]()
Waarom Client side beter is als Server side ? 
* Snellere interactie wat resulteert in betere performance 
* Minder serverbelasting 

Core Javascript voor Like Button
```js
/* Client sided like button */

document.getElementById("likeBtn").addEventListener("click", async () => {
    // Get the post slug from the server side
    const postSlug = '<%= post[0].slug %>';

    try {
        // Send a POST request to the server to like the post
        const response = await fetch(`/detail/${postSlug}`, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json'
            },
            body: JSON.stringify({ slug: postSlug })
        });

        // If the response is successful
        if (response.ok) {
            // Update the share count displayed on the client side
            const shareCountElement = document.getElementById("shareCount");
            shareCountElement.innerText = parseInt(shareCountElement.innerText) + 1;
        } else {
            console.error('Error:', response.statusText);
        }
    } catch (error) {
        console.error('Error:', error);
    }
});

```

***

