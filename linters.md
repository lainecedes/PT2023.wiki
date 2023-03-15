# Linters and formatters

A linter is a tool to help improve your code.
The advantages of linting are 
* Fewer errors while developing,
* Readable, maintainable and more consistent code
* Fewer discussions about code style and aesthetic choices during code reviews
and more.


## ESLint
ESlint is an open source project that helps you find and fix problems with your javascript code.  It looks up faults and errors inside and makes your code more consistent. It also has extra plugins and other configurations, so developers can “mix and combine” them and make their own rules to check their code for faults and error efficiently.

I've tried out ESLint via the command line(npm run script), and it worked, but it saw everything as faulty because I haven't configured my own rules yet.

## Stylelint
Stylelint works just as ESlint, but with configurations for CSS. This is handy for if you want to check your CSS stylesheet on faulty code. It also supports plugins, so you can create your own custom rules.

## Visual Studio Code Linter
Visual Studio Code has a built in linter that works just as the 2 above. It has a live feature, that checks your code every time you make changes. This is handy for if you don’t want to check code manually and want to see results right away

## Prettier
Prettier is a code formatter. 
It enforces a consistent style by pasring your code, and reprinting is with its own rules that take the maximum line length into account, wrapping code when necessary. It works with Javascript, but also CSS, SCSS, JSON and more.

I use Prettier for formatting my code, to make it cleaner and more concise, and for hierarchy and structure.


