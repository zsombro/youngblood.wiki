There are three ways to use Youngblood:

## 1. Importing it through a <script> tag

The simplest method (and probably the best for prototyping) is to simply use a CDN service for npm, such as `unpkg` or `jsdelivr` and use the script by referring to it in your HTML like this:

`<script src="https://cdn.jsdelivr.net/npm/youngblood@0.1.1/bundle/youngblood.min.js"></script>`

Make sure that this tag is before your actual code and not after it, since `<script>` tags are evaluated in order upon page load.

It's important to note that using this method, every built in class of `youngblood` will be accessible through a global object called `yb`. For example, instantiating a new game will be `var game = new yb.Game(ctx);`

## 2. Installing it through NPM to be used in JavaScript

This is probably the method you know from most JavaScript packages around the internet. You just hop into the folder where you want to keep your game code, open a command line and type

`npm install youngblood`

When that's done (it shouldn't take long as `youngblood` has no dependencies of it's own!), all you have to do is create a new js file and import `youngblood` like this:

`const yb = require('youngblood');`

This way, you can access every class through the `yb` object. Have fun!

## 3. Using TypeScript

Assuming you have TypeScript installed, all you have to do is install `youngblood` as in the previous step. The package includes every type declaration right out of the box, so you don't have to install anything else. The important difference is that you'll be creating `*.ts` files and it's preferred that you use the ES6 import syntax to grab stuff from the library, for example:

`import { Game, Scene, Entity } from 'youngblood'`

Since `youngblood` was written in TypeScript, this option allows you to maximize it's potential, but it's not necessary to build stuff. I highly recommend using VS Code if you pick this option, since it's a neat, lightweight editor that has great support for writing TypeScript.