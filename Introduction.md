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

### Example X: Fallback handler
### Example X: Order matters
### Example X: Dynamic routing
### Example X: ``

## Why use `backbutton.js` instead of other routing libraries?

Several JavaScript frameworks for single page applications contain router functionality. The main advantage of `backbutton.js` is that it is a minimal standalone router with the widest browser coverage, making it work in all browsers in use today (including old Internet Explorer versions). Many modern frameworks and router libraries adopt the history API for routing, limiting support only to modern browsers and single page applications served over network. `backbutton.js` is a small addition to any project that wants to widen its browser support.

## Example of `backbutton.js` in use

Consider a single page application with three views, (1) a home page, `#home`, (2) an about page, `#about`, and (3) a search page, `#search`. Initially, the application is accessed from a file, `file:///spa.html`.

We would want both `file:///spa.html` and `file:///spa.html#home` to route to the home page.

We would want `file:///spa.html#about` to route to the about page.

We would want `file:///spa.html#search` to route to the search page, but also allow query strings to be included, such as `file:///spa.html#search/query for something of interest`.

We start with three functions to handle the routes:

```javascript
var routeHandlers = {
  home: function(){/* ... */}, //displays the home page
  about: function(){/* ... */}, //displays the about page
  search: function(queryString){/* ... */}, //displays the search page
}
```

Then, we need to provide the `backbutton.js` router with regular expressions that correspond to each route.

The regular expression `/^(?:home)?$/` will match the fragments of both `file:///spa.html` and `file:///spa.html#home`.

The regular expression `/^about$/` will match the fragment of `file:///spa.html#about`.

The regular expression `/^search(?:\/(*.))?$/` will match the fragments of both `file:///spa.html#search` and `file:///spa.html#search/query for something of interest`. The expression will also capture any provided query string, and the router will provide this as an argument to the route handler.

Setting it all up,
  
```javascript
backbutton.routes([
  /^(?:home)?$/, routeHandlers.home,
  /^about$/, routeHandlers.about,
  /^search(?:\/(*.))?$/, routeHandlers.search
]);
```

Now, clicking a link with `href="#about"` will trigger the about route, clicking a link with `href="#"` or `href="#home"` will trigger the home route, clicking a link with `href="#search"` will trigger the search route, and calling `backbutton.navigate('search\/some query')` will change `location.hash` and trigger the search route with the query `'some query'`.