# Templating engine/language
A templating language or templating simplifies the creation of (HTML) documents. It uses a template and input object to generate HTML or other text formats. Templates look like regular HTML text with embedded expressions related to the language.

There are a lot of templating view languages. The most popular  are:

* `express-handlebars`
* `Handlebars`
* `EJS`
* `PUG`

## Research

One of the requirements in the project was to use a templating engine to further build your app. I’ve researched these 3 languages, and chose for express-handlebars. It’s a better variation of Handlebars, with good documentation, and it uses the same language guide as Handlebars, so there’s no need to learn anything more complex with it. It also works good with Express, and since I use Express, I thought, why not use a templating engine that compliments the web application framework that i'm also using.

EJS and PUG work similar with server side setup but are slightly different with the language in some way.


<img width="414" alt="Screenshot 2023-03-15 at 19 33 28" src="https://user-images.githubusercontent.com/65594330/225408834-f072c44b-5f1a-4757-92ef-37f2e1cd7461.png">





## Handlebars and their variations
It's important to know that Handlebars has 3 variations that you can download as a npm package. It's still Handlebars, but they all have their unique differences:

* `npm install hbs`
* `npm install handlebars`
* `npm install express-handlebars`

I've found out about this while having errors with definitions and extension file name (.handlebars vs .hbs) while setting up my server file, so i've decided to go only with express-handlebars for the reasons above.

