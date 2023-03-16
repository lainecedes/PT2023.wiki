# Version Control

Version control, also known as source control, its the practice of managing and tracking changes to software code. There are a lot of version control systems as tools that help teams manage changes to source code over time.

This software or tool keeps track of every modification to the code in a special kind of database. This is handy, because if something in your code breaks for some reason, you can always revert back to earlier versions and compare them to see what went wrong and easily fix them.


# Git
Git is one of these tools. It’s a free and open source version control system used to handle small to large projects efficiently. Not only can it track changes in source code, but it also gives the opportunity for developers to work together on the source code.

Git is used in the command line interface (CLI) or what I call terminal. With the commands provided, I can clone repositories locally on my pc so I can work from there in my IDE. After I’m done with making some changes, I can then add files, write a commit message, and push them to Github.


# Git strategy
A git strategy is a way of writing and uploading your code.

There are different strategies, you can make one yourself if you want to, or you can look more globally, like etiquette, where most developers show the best way to write your code properly and efficiently.

## Commits and push
I commit and puch regularly when I work on my project now. Why do I do this?

I used to write a whole piece of code in 1 go, and I committed and pushed it directly to Github (at that time I didn’t know what Git was so I did it this way). Then I did it again, and again, until suddenly I got errors in my code and so I used version control to see what was going on. This was not very smart, because I made so many big changes that I didn't know what I was doing, even when I made a lot of comments in the code and lost sight of the bigger picture.

So, now I commit as soon as I make small changes in my code, for better version control and to not confuse myself.

I write my commit messages as short as possible, with important keywords about the changes.

## Branches
Currently I use just the main branch.

# Using Git and the CLI
WHen I use Git and the command line interface in my project, I: 
* Navigate to my repository using `cd` , `ls`
* Work on my code
* Look at my `git status` to see what files have been modified and if other files are in line to be pushed or not
* Once I’m done with my code, I add singular files with `git add (file)` or if I have multiple, I use the command `git add .`
* Once I’m done adding, I write a commit message using `git commit -m ‘message’`
* Then I `git push`

At the first setup,  I tried to push my code to Github, but it failed numerous times. Apparently they don’t accept passwords anymore but only SSH or fine grained tokens, so I made a fine grained token for myself to be able to push.



