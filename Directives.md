A directive replaces the attributes inside the HTML elements.

When calling a function you can simply pass arguments by putting them in () brackets. To access the event variable use $event or pass the event via a function.

Here are some special ones:
* v-once: protects the DOM element from being rerendered
* v-html: renders the html syntax
* v-on: acts like an event listener. i.e. v-on:click
    * you can even use .stop and .preventDefault to use an event modifier (Exp: v-on:mousemove.stop)
    * you can also use v-on:keyup.enter to use special keys. Just look up Vue.js modifiers to get a list
    * modifiers are chainable, so you can use .enter.space to trigger at both keys