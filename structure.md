# Application Structure


## Routes
This entire structure exists out of  different routes. Every route has a url address, where templating views and other functions are added, and has HTTP request methods:

* GET - get data
* POST - post a form
* DELETE - delete data
* PUT - create/update data

With my filter feature, I use the path /filter-page with a get request to set up a form (the filters). At the /filter-results page, I added a post request because I need the data from the filters to give the user results.

The same happens with /add-profile and /add-profile success.

I also have a error 404, with a use request.

<img width="717" alt="Screenshot 2023-03-15 at 23 01 28" src="https://user-images.githubusercontent.com/65594330/225454092-35e1b5e0-b6b6-4b4a-80b1-1ac266cea916.png">

Write about how you structured your server and the client / server flow.

