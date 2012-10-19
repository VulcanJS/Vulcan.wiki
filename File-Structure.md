Here's a quick overview of the top-level file structure of Telescope. See individual sections for more details. 

## .meteor

The only thing that matters in there is `packages`. Add the official Meteor packages that you're using to it. 

## client

The files you put in a Meteor project's `client` directory are only accessible by the client. Mainly, we put client-side javascript and our templates in there. 

### css, sass

Self-explanatory. Note that SASS is not supported by Meteor, meaning you'll need a third-party app like [Codekit](http://incident57.com/codekit/) to compile them. 

### js

Client-side third-party Javascript libraries and plugins.

### lib

Client-side Javascript files that are part of the app but are not views. 

### views

Each view has one html template (that uses [Handlebars](http://handlebarsjs.com)) and one javascript "controller". 

[App.js](https://github.com/SachaG/Telescope/wiki/App.js) is the root controller that loads the data and the rest of the views. 

## Common

Files that are common to both the client and server. See common. 

## Public

Files that need to be served at the root of the domain, i.e. images and [EpicEditor](http://epiceditor.com) stuff. 

## Server

Files that are only accessible to the server. See server. 

## Smart.json

The [Meteorite](https://github.com/oortcloud/meteorite/) smart package file. 