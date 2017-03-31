![backbutton.js](http://tomaslangkaas.github.io/backbutton.js/assets/backbutton.svg)

`backbutton.js` is a tiny JavaScript library that enables navigation buttons and bookmarking in single page applications. The library basically consists of

1. an observer pattern, observing changes to `location.hash`,
2. some behind-the-scenes magic that makes sure that changes to `location.hash` are observed and entered in browser history, even in browsers that do not support the `onhashchange` event, and
3. a regular expression-based router.

`backbutton.js` was built to work basically everywhere, including old ECMAScript 3 (ES3) browsers. Thus, all code examples below are ES3 compliant&mdash;they even work in Internet Explorer 6. 

## Basics of hash-based routing in single page applications

In a single page application, a single `html` file contains all the application logic. Since browser navigation normally would navigate the user away from the application, within-document links (`<a href="#gotosomewhere">`) can be used to trigger navigation within the application. In order to trigger navigation in a way that enables browser navigation buttons, hash-based routing follows these two steps when designing application navigation:

1. Trigger application navigation by setting `location.hash`, either by a `#` link or by code that directly sets `location.hash`, making sure that the browser records the action, then
2. make sure that application code is notified about the change and invokes code that handles the corresponding navigation change.

## Routing with `backbutton.js`

### Example 1: Hello world!

To demonstrate `backbutton.js` routing, let us start with a simple "Hello world!" example. Create an `html` file and insert the following code in the `<body>` element:

```html
<div id="view"></div>
<script src="backbutton.js"></script>
<script>
  function display(message) {
    document.getElementById('view').innerHTML = message;
  }

  backbutton.routes([
    /^$/,
    function() {
      display('Hello world!');
    }
  ]);
</script>
```

View the file in a browser (no need to fire up a local server, `backbutton.js` also works for local files), or go to <a href="http://codepen.io/tomaslangkaas/pen/EWpaRe">this codepen</a> to see the code in action.

In this code, we provide `backbutton.routes` with an array of a regular expression and a corresponding route handler. The provided regular expression, `/^$/`, matches empty fragments, which trigger the provided route handler.

### Example 2: More routes

In this example, we set up two routes, one for the root page, `#`, and one for an about page, `#about`.

```html
<div>
  <a href="#">Home</a>
  <a href="#about">About</a>
</div>
<div id="view"></div>
<script src="backbutton.js"></script>
<script>
  function display (message) {
    document.getElementById('view').innerHTML = message;
  }

  backbutton.routes([
    /^$/,
    function() {
      display('This is the home page.');
    },

    /^about$/,
    function() {
      display('This is the about page.');
    }
  ]);
</script>
```

After navigating between these two routes, click the back button, or try to bookmark one of them, to see how `backbutton.js` makes browser navigation work. <a href="http://codepen.io/tomaslangkaas/pen/PpBPWd">This codepen</a> demonstrates the code in action.

### Example 3: Parameters

Regular expressions may include capturing groups. This allows for capturing parameters, as illustrated in the example below. Each captured group is provided as an argument to the route handler function.

```html
<div>
  <a href="#page1">Page 1</a>
  <a href="#page2">Page 2</a>
</div>
<div id="view"></div>
<script src="backbutton.js"></script>
<script>
  function display (message) {
    document.getElementById('view').innerHTML = message;
  }

  backbutton.routes([
    /^page(\d)$/,
    function(pageNumber) {
      display('This is page number ' + pageNumber);
    }
  ]);
</script>
```

### Example 4: Fallback handler

The first argument to `backbutton.routes` is an array of regular expressions and route handlers. The routing algorithm follows a simple logic, it loops through the array until the first regular expression that match, then invokes the corresponding route handler. If there is no match, nothing happens, unless a fallback handler is provided. `backbutton.routes` accepts a second argument, an options object. A fallback handler can be assigned to `options['404']` as illustrated below.

```html
<div>
  <a href="#">Home page</a>
  <a href="#about">About page</a>
  <a href="#underConstruction">To be constructed page</a>
</div>
<div id="view"></div>
<script src="backbutton.js"></script>
<script>
  function display(message) {
    document.getElementById('view').innerHTML = message;
  }

  function sanitize(html) {
    return html.replace(/[\"\/\\<>&\']/g, function(m) {
      return '&#' + m.charCodeAt(0) + ';'
    });
  }

  backbutton.routes([
    /^$/,
    function() {
      display('This is the home page.');
    },

    /^about$/,
    function() {
      display('This is the about page.');
    }
  ],
  {
    404: function(fragment){
      display('The page <em>' + sanitize(fragment) + '</em> could not be found.');
    }
  });
</script>
```
 
### Example X: Order matters
### Example X: Dynamic routing
### Example X: ``

## Why use `backbutton.js` instead of other routing libraries?

Several JavaScript frameworks for single page applications contain router functionality. The main advantage of `backbutton.js` is that it is a minimal standalone router with the widest browser coverage, making it work in all browsers in use today (including old Internet Explorer versions). Many modern frameworks and router libraries adopt the history API for routing, limiting support only to modern browsers and single page applications served over network. `backbutton.js` is a small addition to any project that wants to widen its browser support.