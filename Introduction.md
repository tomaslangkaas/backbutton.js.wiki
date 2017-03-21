![backbutton.js](http://tomaslangkaas.github.io/backbutton.js/assets/backbutton.svg)

## What is `backbutton.js`?

`backbutton.js` is tiny JavaScript library for enabling navigation buttons&mdash;such as the back button&mdash;in single page applications. The library basically consists of

1. an observer pattern, observing changes to `location.hash`,
2. some behind-the-scenes magic that makes sure that changes to `location.hash` are observed and entered in browser history, even in browsers that do not support the `onhashchange` event, and
3. a regular expression-based router.

## Basics of hash-based routing in single page applications

In a single page application, a single `html` file contains all the application logic, and browser navigation would normally navigate the user away from the application. One way to circumvent this is to use within-document links to control view changes. Changing the view needs to follow these two steps:

1. `location.hash` is changed, either by a `#` link or by code that directly sets `location.hash`, making sure that the browser records the action
2. application code is notified about the change and changes the view accordingly
