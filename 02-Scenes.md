In `youngblood`, Scenes are one of the basic building blocks of a game. Generally, they are meant to be units of the game that can function independently from one another. This means that menus, loading screens, and in-game levels are generally recommended to be separated this way.

Scenes have two important features:
- They each have their own render loops (which means they contain their own systems and entities)
- It's possible to instantly switch between them at any time.

## Creating a Scene

Creating scenes in `youngblood` is generally not very difficult. Let's see an example first and then break it down:

```typescript
import { Game, Scene } from 'youngblood'

var scene = {
	sceneId: 'main',
	init: function () {},
	alwaysInitialize: true
};

new Game()
 .addScene(scene)
 .startRendering(); // calling this without an argument assumes you have a single <canvas> element in your document

```
Okay. Scenes are objects described using 3 parameters:
- `sceneId` is the unique identifier you will use when you want to switch to this scene
- `init` takes a function that will setup your scene (this means registering systems and populating the scene with entities)
- when `alwaysInitialize` is `true`, the scene will be re-initialized every time you switch to it. This makes sense for a New Game option, but `false` probably works better for a pause screen

This scene won't do anything yet, since it's `init` function is empty, but it's a start!

## But how on earth do I switch between scenes???

This will probably make more sense as you progress, but each of your systems (basically the modules that will make your game do stuff) will have access to a certain number of services. You can also switch scenes anytime if you have a reference to your `Game` instance which also has the `switchToScene` method, but relying on global references is generally not a recommended way of developing software. If you don't know why, I urge you to try it and see for yourself!