## Web API

The API I use for my application is Drag and Drop. I apply this in the user's favorite list. In the fav list of the user the animes will be in an automatic order, but sometimes you want it in a different order. Insted of clicking every time the user is able to drag and drop the anime in the preferred position.

The reason I chose this api was to make it easier for the user, we want to provide the user with the best user experience.
|Drag & Drop   	|buttons  	|
|---	|---	|
|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/API/drag-drop.PNG)|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/API/PEmove.PNG)|

### Third party API

To use an external API I chose Animechan, this api didn't have exactly what I was looking for but I could use it well. To test the users' knowledge. The API adds random quotes of animes at the bottom of the detail page for animes. Do you watch a lot of anime? can you guess which anime the quote comes from?

Animechan didn't have an authentication so I could fetch the data easily.
The API has opver 10.000 anime quoats, so every time an user checks de detail page, it renders a new quote.
![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/API/quote.PNG)

This is my code I wrote to get the API. I use fetch to store the data from the link in a variable.

```const quoteInput = document.getElementById('quote-text'),
  name = document.getElementById('quote-name');

fetch('https://animechan.vercel.app/api/random')
  .then((response) => response.json())
  .then((quote) => {
    quoteInput.textContent = `'${quote.quote}'`;
    name.textContent = `~${quote.character}~`;
  });```
