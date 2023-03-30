# Client-side Component

The client side component actually goes along with progressive enhancement. It’s a bunch of small pieces of code, like HTML, CSS or JS, that renders in the browser. The more client side components, the faster the site load because the server doesn’t have to work hard with communicating data back and forth. 

This can help Radiance with some progressive enhancement at the client side to enhance the user experience in the app.

## Client side components in HTML/CSS
I’ve added components for the client:
* Filtering + different states when selecting
* Adding a profile
* Templating: default header

## Client-side Javascript

### v1 - No client-side JS

API Ninja requires a API key for them to use their services. This key is personal, and has to be stored somewhere far faaaaar away from other nosy people, so I did that in my .env file.

This means that I turned one of my client side component to a server-side component instead.


Because of this, I needed to create a fallback. 

### v2 - Form validation with client side

My feature also comes with an 'add a profile' functionality, where you can create your profile using a form and add this profile to the database, where you can also filter this with the filter button.

I used form validation for my progressive enhancement. Form validation is important because it allows you to secure your form, prevent misuse of forms and ensure that users submit forms correctly, through warning or error messages, or by already placing the input value in the appropriate category.

To create a profile, you need to enter your:
* name, 
* your age, 
* and the filters I created for my filter function:
  * gender
  * skin type
  * favorite skincare

I used form validation on the name and age input. 

### How the validation works


This is how I did it in Javascript:

<img width="792" alt="Screenshot 2023-03-30 at 13 31 59" src="https://user-images.githubusercontent.com/65594330/228823015-8fc330ec-3171-4e16-8705-3566fc10f090.png">

I've made a variable const that is a function, and named it validateForm. Along with adding the name value input from the user, i've also added a regex (regular expression) where I specify what values I want sent into the box. In this case, I only want lowercase and uppercase letters, and spaces, not numbers.

This function checks if the value contains lowercase/uppercase letters and/or spaces. If this isn't the case (ex. only numbers), you will get an error with the message: Your name should only contain letters and spaces!

If the value is blank or only has a single space, you will get an error with the message: You have to fill in your name!


<img src="https://user-images.githubusercontent.com/65594330/228825748-23c8b297-8d96-4e01-a0f2-311e252f1da1.png" width="414">
<img src="https://user-images.githubusercontent.com/65594330/228825789-eedae10f-2ab5-4361-8c4f-5702b858e6e6.png" width="414">


With validation in the name, users submit their name correctly without any numbers or blank values (spaces). The name key value in JSON is also a string and not a number, so this prevents it from being submitted as a number.


### If the script.js file fails


This is how I did it in HTML as a fallback on the script.js file:

<img width="670" alt="Screenshot 2023-03-30 at 13 25 21" src="https://user-images.githubusercontent.com/65594330/228821615-033a3bac-3914-42ad-bd0d-9ea632663e0a.png">

With the `required` field, users have to put a name and age in the value box so that no blank info is submitted. This required attribute has a built in alert system that gives you a error (if you haven't put in your name or age yet ) or guides you into submitting the right values (age contains only numbers, etc).

<img width="414" alt="Screenshot 2023-03-30 at 12 57 14" src="https://user-images.githubusercontent.com/65594330/228825383-35e32345-0bb0-4411-9064-cf58145024c2.png">
<img width="414" alt="Screenshot 2023-03-30 at 12 57 27" src="https://user-images.githubusercontent.com/65594330/228825397-ff6eabec-3d0e-4acf-94f3-d33a117466ca.png">


## Radiance only using HTML
When I render the view with only HTML, the form and headings render... but far from each other. I went to figure out why, and somehow when I turn off the CSS, the icon images suddenly grow big, which means I have to scroll all the way down to find the form, which is weird.

So:
The form is still usable, with the condition that you scroll past the big invisible image that grew big. Maybe this can be fixed by exporting the image a bit smaller, but I will need to look at it further. But the fallback form validation still works good.

<img src="https://user-images.githubusercontent.com/65594330/225466382-d0f54a01-c8e3-417d-ad5b-a4600b6285c2.png" width="300">

<img src="https://user-images.githubusercontent.com/65594330/225467194-0d904890-ad53-4441-add6-d83c403d0b09.png" width="300">





