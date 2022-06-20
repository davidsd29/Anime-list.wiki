## What is progressive enhancement?

Progressive enhancement is creating a design that achieves the best user experience de developer can deliver. But not all browsers can support the best user experience. That's why the developers have to build the application/sites that's useable for everyone. From there we can make it more and more efficient and easier for the user. By building it like this everyone can use it and people with a better laptop/browser get a better experience.

In short: It is a useful technique that allows web developers to focus on developing the best possible websites while making those websites work on multiple user.

## Research

I looked up sites that I use a lot, for example youtube, hva site, nike and more. These sites look good at first, nice interaction, looks good. But the moment javascript is turned off it's not the same.

Here are the before and after pics:
|With Javascript   	|Without Javascript   	|
|---	|---	|
| ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/google.PNG)  	|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/google1.PNG)   	|
|   ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/hva.PNG)	|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/hva1.PNG)   	|
| ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/nike.PNG)  	|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/nike1.PNG)   	|
|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/youtube.PNG) 	|![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/youtube1.PNG)   	|


As you can see, some sites use javascript to generate their content, like youtube and nike. But if you look at the hva site, it remains the same the only thing what I noticed was that the banner didn't change from images. Would you say that youtube an nike are user friendly? probabky not, but now a days every browser can run Javascript.

## My Progressive Enhancement

### Drag & Drop
In my application I have a list. in the list you have an automatic order. But the user doesn't always want to keep that order. That's why I built a solution for this: Buttons that allow you to move an item up/down. This works for any browser. But of course I want to give the user a better experience than clicking a button every time.

This were the sketches I made before building my application:

**Desktop**

|Overview 	|Deatil 	|
|---	|---	|
|  ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/low-fi/desktop-overview.jpg) 	|  ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/low-fi/desktop-detail.jpg) 	|

**Mobile**

|Overview  	|Detail  	|
|---	|---	|
|  ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/low-fi/mobile-overview.jpg) 	|  ![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/low-fi/mobile-detail.jpg) 	|


And this is the outcome:
![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/movelist.PNG)

I have added a drag & drop feature. Allows the user to drag the wanted item to the position where he/she wants it.
![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/API/drag-drop.PNG)

### Register Validation

Instead of a normal registration I added a validation. With this, the system checks if the input fields have been filled in and if they have been filled in correctly. I'm applying an event preventdefault to pause the original action and letting the validation run.
![](https://github.com/davidsd29/Anime-list/blob/main/assets/img/wiki/enhancement/valid.PNG)

