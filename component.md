# Client-side Component

The client side component actually goes along with progressive enhancement. It’s a bunch of small pieces of code, like HTML, CSS or JS, that renders in the browser. The more client side components, the faster the site load because the server doesn’t have to work hard with communicating data back and forth. 

This can help Radiance with some progressive enhancement at the client side to enhance the user experience in the app.

## Client side components in HTML/CSS
I’ve added components for the client:
* Filtering + different states when selecting
* Adding a profile
* Templating: default header

## But there’s no client-side Javascript…

You’re right. I do not have a client side Javascript file. I could had have one, if I went with different API instead for my quotes.

The thing is, API Ninja requires a API key for them to use their services. This key is personal, and has to be stored somewhere far faaaaar away from other nosy people, so I did that in my .env file.

This means that I turned one of my client side component to a server-side component instead, and that’s why I have no client side Javascript file.

Because of this, no fallback is needed, since my web application can run Javascript, but also without, without breaking the front end of the app.


