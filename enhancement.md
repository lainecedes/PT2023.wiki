# Progressive Enhancement

Progressive enhancement means to provide the basis of essential content and functionality to as many users as possible , while also delivering the best  experience to user clients that already have modern browsers that run the code.

It’s creating a form of design where you have a simple website, but still usable so that users with outdated or older browsers or devices, don’t get limited in their user experience.

Technology is constantly innovating and a lot of users and many people go with it. But there are groups that are behind, like older people that are less likely to update their browsers or buy a new phone, for example. By using progressive enhancement, you help make their user experience with browsing websites better, so that they won’t be limited.

# Examples
An example of progressive enhancement, is web fonts and using Javascript.

## Web fonts
When you use custom fonts to style your page, they might not be supported by all of the browsers available, or it will take time to load. If it doesn’t load at all, then the user will see nothing, and so it’s important to use a fallback font that always loads when there’s a issue with the custom font.

## Javascript
Also a good example is Javascript. Javascript can be used to make the website more dynamic, but sometimes scripts go wrong and the entire website might break.


### Albert Heijn
<img width="300" alt="Screenshot 2023-03-15 at 19 57 01" src="https://user-images.githubusercontent.com/65594330/225414765-e8e6d3ba-43c4-4f12-bb54-3181ebe208d6.png">
<img width="300" alt="Screenshot 2023-03-15 at 19 57 32" src="https://user-images.githubusercontent.com/65594330/225414800-9fb84be6-b57c-4770-8f77-e7f789771883.png">

***

The website Albert Heijn with running Javascript and without. It's not the best, but it still shows some content, and it's better than the Twitter example below:


### Twitter
<img width="300" alt="Screenshot 2023-03-15 at 19 57 52" src="https://user-images.githubusercontent.com/65594330/225414814-cfa4892a-0f18-4792-b144-3b5eb4056372.png">
<img width="300" alt="Screenshot 2023-03-15 at 19 58 00" src="https://user-images.githubusercontent.com/65594330/225414821-d2f13e00-8d49-4f68-9b04-b42aad5b5208.png">

***

When you turn off Javascript, it just gives you a message saying that you can't use the app unless you turn on Javascript or use a supporting browser. Pretty lazy coding to be honest...


You can solve this by coding your website with pure HTML and CSS, and making sure that your HTML is semantically correct. With this, you’re sure that your website works without any scripts, and people with old browsers that miss that functionality can still view your website correctly. It might not be as dynamic ad with Javascript, but it’s the simple content that counts!

## Radiance using HTML, CSS and Javascript
<img src="https://user-images.githubusercontent.com/65594330/225466157-17906544-592d-4d12-8fa8-f1664df8c056.png" width="300">


## Radiance using HTML/CSS
Because I have no client-side javascript, there's no difference from the one above, so the page renders correctly.

<img src="https://user-images.githubusercontent.com/65594330/225466167-7cf7dda6-4d04-4756-86d3-b26576290981.png" width="300">


## Radiance only using HTML
When I render the view with only HTML, the form and headings render... but far from each other. I went to figure out why, and somehow when I turn off the CSS, the icon images suddenly grow big, which means I have to scroll all the way down to find the form, which is weird.

So:
The form is still usable, with the condition that you scroll past the big invisible image that grew big. Maybe this can be fixed by exporting the image a bit smaller, but I will need to look at it further. 

<img src="https://user-images.githubusercontent.com/65594330/225466382-d0f54a01-c8e3-417d-ad5b-a4600b6285c2.png" width="300">

<img src="https://user-images.githubusercontent.com/65594330/225467194-0d904890-ad53-4441-add6-d83c403d0b09.png" width="300">


