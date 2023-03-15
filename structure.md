# Application Structure
In every application structure is the client  and the server flow. The client flow is what happens at the front end, and the server flow is what happens at the back end.

My feature is mainly filtering for requesting data and making a profile to add data, and this is how it goes at the client side and server side:

## Client side
* User opens the app
* User has the choice to **make a new profile** or **look for different profiles with skincare filters**, this all with a form
* If the user goes to a path that doesn’t exist, a custom 404 page is shown

<img width="300" alt="Screenshot 2023-03-15 at 23 40 16" src="https://user-images.githubusercontent.com/65594330/225459848-8254fc8c-9c51-498c-b5ce-433bc82dd8d2.png">

<img width="300" alt="Screenshot 2023-03-15 at 23 40 28" src="https://user-images.githubusercontent.com/65594330/225459834-92402027-212b-4367-aed2-b017a72d57d7.png">

Server side: 
* The server renders the view with the data needed from the database, for the user to filter from
* Depending on the filter choices, the database sends all data that matches the choices
* If making a profile, the server renders the view with a form to collect data from the user.
* The server processes the submitted data of the user to the database

<img width="432" alt="Screenshot 2023-03-15 at 20 33 05" src="https://user-images.githubusercontent.com/65594330/225459954-ef77fb4e-8d91-4b79-8d96-1cfddfcf6c8d.png">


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

