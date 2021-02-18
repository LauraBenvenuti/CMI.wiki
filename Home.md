# Code Monkey Island (CMI) Codeplan (Progressive Enhancement)

CMI is a goose-board game, developed by David, Joost and me in 2015. Its purpose was educational: we wanted to use it in our JavaScript classes, to challenge the more experienced programmers. That turned out to be too ambitious.

I coded the first engine, according to the Model/View/Controller architecture where Model and Controller were written in Object Oriented JavaScript. David designed the View, and Joost reviewed the project. 

At that time, we were coding in JS5; Progressive Enhancement was not the standard yet. Today, I can say that I have missed both: JS6’s scoping and the development philosophy. The constraint, stating that applications should be functional in their HTML only version, was an eye-opener to me. It forces to append the monkeys (the pawns in the game) to the list items of the unordered list representing the board’s fields, instead of moving them across the screen by changing their position.  This development strategy really makes sense!

## HTML Only:
Coding a HTML-only version of CMI was hardly possible, as the application is a game: behavior can not be skipped. 
There already was a JS-only version with output in the console. For that reason, the first version is a HTML / JS version. CSS will be added later.



