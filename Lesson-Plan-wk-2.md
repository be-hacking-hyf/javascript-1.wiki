
### review
* look over these again: 
    * [JS fundamentals](https://github.com/HackYourFuture-CPH/JavaScript/tree/master/fundamentals)
    * [group quiz in class](https://github.com/HackYourFuture-CPH/JavaScript/blob/master/fundamentals/exercises.md)
* [slido](https://www.sli.do) for choosing what to review - code: ```#7492```

### Git & GitHub
* practice a little [pull requesting](https://github.com/janke-learning/pull-requesting)
* introduce [LearnGitBranching](http://learngitbranching.js.org/)

### project
* (pull to your fork for week 2 updates)
* complete week 1 together in a code-along
* global scope vs. parameters
    * [on pytut](http://www.pythontutor.com/live.html#code=//%20see%20this%20on%20glitch%3A%20https%3A//glitch.com/edit/%23!/global-scope-vs-parameters%0A%0Avar%20project%20%3D%20%7Bname%3A%20%22jee%22,%20link%3A%20%22http.com%22%7D%3B%0A%0Afunction%20uses_global%28_property%29%20%7B%0A%20%20if%20%28_property%20%3D%3D%3D%20%22name%22%29%20%7B%0A%20%20%20%20console.log%28project.name%29%3B%0A%20%20%7D%20else%20%7B%0A%20%20%20%20console.log%28project.link%29%3B%0A%20%20%7D%0A%7D%0Auses_global%28%22name%22%29%3B%0Auses_global%28%22link%22%29%3B%0A%0Afunction%20ignores_parameter%28_object,%20_property%29%20%7B%0A%20%20if%20%28_property%20%3D%3D%3D%20%22name%22%29%20%7B%0A%20%20%20%20console.log%28project.name%29%3B%0A%20%20%7D%20else%20%7B%0A%20%20%20%20console.log%28project.link%29%3B%0A%20%20%7D%0A%7D%0Aignores_parameter%28%22never%20used%22,%20%22name%22%29%3B%0Aignores_parameter%28%22never%20used%22,%20%22link%22%29%3B%0A%0A%0Afunction%20uses_parameter%28_object,%20_property%29%20%7B%0A%20%20if%20%28_property%20%3D%3D%3D%20%22name%22%29%20%7B%0A%20%20%20%20console.log%28_object.name%29%3B%0A%20%20%7D%20else%20%7B%0A%20%20%20%20console.log%28_object.link%29%3B%0A%20%20%7D%0A%7D%0Auses_parameter%28project,%20%22name%22%29%3B%0Auses_parameter%28project,%20%22link%22%29%3B&cumulative=false&curInstr=25&heapPrimitives=nevernest&mode=display&origin=opt-live.js&py=js&rawInputLstJSON=%5B%5D&textReferences=false)
    * [on glitch](https://glitch.com/edit/#!/global-scope-vs-parameters) - (click on :loop: __Show__ to run the example)

### JS
* (pull fresh changes to your homework fork)
* programming is strategically planning data over time: 
    * [sentences](https://github.com/janke-learning/variable-exercises/blob/master/sentences-without-temps.md) - homework launch (:dash:)
* truthiness & conditions
    * [truthiness](https://github.com/janke-learning/truthiness)
    * (you'll study this in depth next week)
* [conditional statements](https://javascript.info/ifelse)
    * [tracing paths](https://github.com/colevanderswands/conditional-exercises) - homework launch (:dash:)
* [incrementing and decrementing (++, --)](https://github.com/janke-learning/expanding/blob/master/worked-in-place-operators.md)
* loops, light introduction
    * [while loops](https://javascript.info/while-for#the-while-loop)
    * [do while loops](https://javascript.info/while-for#the-do-while-loop) - they exist, don't worry so much about them
    * [for loops](https://javascript.info/while-for#the-for-loop)
    * [js.info loop tasks](https://javascript.info/while-for#tasks) - homework launch (:seedling:)
* [refactoring loops](https://github.com/colevandersWands/loop-refactors) - homework launch (:dash:)
    * code as text, not a program
    * separating form from meaning
    * comfort "getting down" with it
    * behavior vs. implementation
* arrays & objects: _reference types_
    * [Free Code Camp challenges](https://learn.freecodecamp.org/javascript-algorithms-and-data-structures/basic-data-structures) - homework launch (:seedling:)
    * arrays: [a simple first exercise](https://www.learn-js.org/en/Arrays)
    * objects: [a simple first exercise](https://www.learn-js.org/en/Objects)
* [reverence vs. value](https://github.com/janke-learning/reference-vs-value)
    * objects: [dots vs. brackets](https://github.com/janke-learning/dots-vs-brackets)
    * [reference-type exercises](https://github.com/colevandersWands/reference-type-exercises/blob/master/README.md) - homework launch (:dash:)
    * [passing reference-types to functions](https://github.com/janke-learning/function-exercises/blob/master/reference-type-arguments.md) - homework challenge (:fire:)
* ES6 looping syntax: 
    * [for of arrays](https://javascript.info/array#loops)
    * [for in objects](https://javascript.info/object#the-for-in-loop) 
    * it's simpler to read and write, but doesn't fundamentally change how loops work
    * you can always [refactor ```for in``` and ```for of``` loops to while loops](https://github.com/janke-learning/expanding/blob/master/worked-loops.md)

    

### final questions & sendoff
