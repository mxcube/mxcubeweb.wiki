# Webpack and frontend development stack

## Why webpack ?

Webpack is a module bundler: it takes modules + dependencies and generates static assets representing those modules (aka *bundles*), to be used within the final web application pages. 

One of the best ways to handle the organization of JavaScript it to break code into modules. When working with
a large codebase or just researching, it is critical to keep the code organized. Utilizing a module system enhances not only the development, but also the user experience since static assets are highly optimized to load as fast as possible. 

When it comes to module systems there are a few popular ones which you might of either used or heard about like [Browserify](http://www.browserify.org) or [RequireJS](http://www.requirejs.org). Both of these are extremely helpful and do a great job but webpack has some extra features:
- Webpack can easily **split an application into multiple files**: codebase can be split into multiple chunks and those chunks can be loaded on demand reducing the initial loading time of your application.
- Webpack can build and bundle CSS, preprocessed CSS, compile-to-JS languages (like CoffeeScript), images and more by utilising **webpack loaders**. It is similar to [grunt](http://gruntjs.com) or [gulp](http://gulpjs.com) tasks.
- **plugins** have the ability to inject themselves into the build process to do all sorts of crazy stuff.
- **webpack-dev-server** can be used during the development process, to serve produced bundles - it offers **hot reloading** and can **proxy requests** (AJAX or WebSockets) to another server transparently for testing or trying UI effectively while working on it 

All those features can be achieved differently using other tools, but webpack bring them all in one tool.

## Frontend development stack

Base elements of MXCuBE 3 frontend development stack are:
- [ReactJS](https://facebook.github.io/react/)
- [classnames](https://github.com/JedWatson/classnames)
- [Bootstrap](http://getbootstrap.com), and/or [react-bootstrap](https://react-bootstrap.github.io)
- optional libraries, like [jQuery](http://jquery.com)
- additional UI components/libraries, like [x-editable](https://vitalets.github.io/x-editable/)

In addition, some extra libraries and tools can be useful for the best development experience:
- [Babel](https://babeljs.io/)
- [react-hot-loader](https://gaearon.github.io/react-hot-loader/)

### Babel

Babel transpiles (a new word to mix 'compile' and 'transform') Javascript code written with latest coding standard (ES6 or even ES2015) to classic Javascript (ES5) that all browsers can run. This allows to use new features like the module system in today's code, without worrying about web browsers compatibility.

Babel ships with built-in support for JSX. It replaces completely the need for former jsx-transform.

### React hot loader

React Hot Loader works with webpack-dev-server with hot reloading enabled. It keeps React components mounted, preserving the state, when JSX file is changed. It is very comfortable while developing, since edits are immediately in effect.