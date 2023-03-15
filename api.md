# API's
Application programming interfaces or an API, is a software intermediary that allows two applications to talk to each other. It’s a software interface that offers a service to other pieces of software.

API’s work in terms of client and server. The application request is called the client, and the application sending response is called the server. 

# API Research and Ideas

# Fetch API
The [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) provides an interface for fetching resources with  request and response objects. I use this to fetch the category url, to then parse the quote data in JSON. I use fetch together with node-fetch to fetch data in Node.js.
To use Fetch, you simply use `fetch(url, options)`, where url is defined as the JSON data url and options as the request method and an optional API key if needed.

## API Ninja Quotes
The [API Ninja Quotes](https://api-ninjas.com/api/quotes) is a third party, but free API to generate and show multiple quotes in different categories. I've chosen this API mainly because there is a beauty categorie in it with motivational, inspirational but also 'real' quotes, which can inspire and give Radiance users a confidence boost for those struggling with their self image because of their skin issues, for example.

<img width="448" alt="Screenshot 2023-03-15 at 21 44 52" src="https://user-images.githubusercontent.com/65594330/225437849-e8f9ef68-e25b-4e50-bea9-050a309300b3.png">

## Unsplash API
Another one that I found was the [Unsplash API](https://unsplash.com/developers). Unsplash is a website dedicated to stock photography, and I use their stock photos to give my database users a face. This API could be combined with progressive enhancement, as I wanted to generate random, but suitable photos to show every time profiles get filtered, and if the API suddenly stopped working, that I could fall back on the stock images that are in my static/images folder.

# Using API Ninja Quotes
* Make an account on https://api-ninjas.com/ and generate your API key
* Browse this [link](https://api-ninjas.com/api/quotes) and search for your specific category that you want. I went for category Beauty;
* Use the sample request url with your category and copy the code to your server. This code is the default, but I wrote it together with the Fetch API + node-fetch above.
* API Key: You can post your key directly in the code, but I wanted to keep mine private, so I put it in my .env file instead

<img width="570" alt="Screenshot 2023-03-15 at 21 40 10" src="https://user-images.githubusercontent.com/65594330/225436763-b584b7be-91b5-4473-8e05-9b411a7855e9.png">

