# Application Structure

The web application is based on simple HTML, (S)CSS and JavaScript.
The `clickimage.js` is mainly used for the `Demo` tab and source code import. Additionally bootstrap mixins were used in the `generator.scss`.

## HTML

The HTML structure is really basic. All necessary blocks are commented. Additional HTML is appended from the JavaScript. Please check the [JavaScript structure](#JavaScript).

## CSS

The SCSS structure fits the HTML structure. Elements are mostly definied in the order they appear in the DOM. General definitions are at the top.

* scss imports
* color definitions
* font definitions
* general elements (`*`, `html`, `body`...)
* structure elements (`.wrap`, `.page`, `.heading`, `.footer`...)
* rest fitting the HTML structure (`.image_wrap`, `.general_buttons`, `.general_edit`, `.edit_con`, `.source_con`, `.demo_con`)

## JavaScript

## Setup

`clickimage-generator` was developed using
[Visual Studio Code](https://code.visualstudio.com/) with following extensions:

* [ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint) -
JavaScript linting
* [Live Sass Compiler](https://marketplace.visualstudio.com/items?itemName=ritwickdey.live-sass) -
Compiling Sass/Scss on the fly
* (optional) [Coverage Gutters](https://marketplace.visualstudio.com/items?itemName=ryanluker.vscode-coverage-gutters) -
display test coverage in VSCode

Also `node.js v10.5.0` or greater was set up with the following global packages:

* `eslint` JavaScript linting (used by VSCode ESLint)
