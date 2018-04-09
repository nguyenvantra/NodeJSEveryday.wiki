A modules encapsulates related code into a single unit of code. When creating a module, this can exist independently, do not affect other source code, reuse code. NodeJS implements [CommonJS modules standard](http://requirejs.org/docs/commonjs.html). CommonJS is a group of volunteers who define JavaScript standards for web server, desktop, and console application.

NodeJS include three types of modules:
* Core Modules
* Local Modules
* Third Party Modules

The following table lists some of the important [core modules in Node.js](https://nodejs.org/api/).

| Core Module | Description |
| ------------- | ------------- |
| [http](https://nodejs.org/api/http.html)  | http module includes classes, methods and events to create Node.js http server. |
| [url](https://nodejs.org/api/url.html) | url module includes methods for URL resolution and parsing. |
| [path](https://nodejs.org/api/path.html) | path module includes methods to deal with file paths. |
| [fs](https://nodejs.org/api/fs.html) | fs module includes classes, methods, and events to work with file I/O. |
| [util](https://nodejs.org/api/util.html) | util module includes utility functions useful for programmers. |

#### Exporting a Module

I have a example, i create a file with name is ```greetings.js``` and it contains the following two functions:
```javascript
// greetings.js
sayHelloInEnglish = function() {
  return "Hello";
};

sayHelloInSpanish = function() {
  return "Hola";
};
```
#### Importing a Module