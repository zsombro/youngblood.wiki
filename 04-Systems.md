# Systems

Since I've been telling you to avoid game logic for the past three chapters, you probably have a burning question at this point: if neither `Components` nor `Scenes` are a good place for logic, then where the hell is it supposed to go? In the last chapter, I've been trying to emphasize that our data-driven philosophy doesn't mean that we want to eradicate game logic, it means we want to separate it, and that's were `Systems` come into play.

## The basic idea

`Systems` are basically the forces which will act upon all your `Entities` in a given `Scene`. A `System` is basically a list of `Components` it requires and a function that will process every `Entity` in the scene which meets the set requirements. That means that within this function, you can rest assured that the `Components` you want to manipulate are present on the given `Entity`. This might be a bit hard to follow, so let's just dive into an example. It's a lot simpler than it sounds!

## Example

Let's go with the movement example from the previous chapter, since I've already mentioned it's a portrays a very common situation.

```typescript
import { System } from 'youngblood';

const movementSystem: System = {
 systemId: 'movementSystem',
 requiredComponents: ['Position', 'Velocity'],
 update: (entity, services) => {
  const pos = entity.get('Position');
  const vel = entity.get('Velocity');

  pos.x += vel.x;
  pos.y += vel.y;
 }
};
```

Let's break this `System` object down piece by piece:
* First we name it using a unique ID
* Only entites with the `requiredComponents` are going to be fed into this `System`
* What are we actually going to do with our entities? This callback will get every `Entity` one-by-one and also access a bunch of services that will give access to APIs, such as input and sound

_A note about syntax: you don't need to use `.get` everytime, that's just a convenience function for built-in components. You can also access everything using indexes and casting, for eg. `entity['MyCustomComponent'] as MyCustomComponent`. If you use JavaScript, just use plain old dot notation: `entity.Position.x`_

## Registering systems

So we've build our first system, but now we need to wire it into the game. Thankfully, this isn't particularly complicated! All you have to do is navigate to the `Scene` where you want to use it and register your system in the `Scene`'s initialization function:
```typescript
const ingame: SceneOptions = {
 sceneId: 'ingame',
 alwaysInitialize: false,
 init: (context, services) => {
  context.registerSystem(movementSystem);
 }
}
```

Awesome! With this, we've familiarized ourselves with the core concepts of `youngblood`, but an important ingredient is still missing: In order to let our player interact with the game, there has to be some interface that let's us hook our game into the environment that hosts it and access what it offers, such as input or audio devices. In our case, this environment is the browser and understanding `Services` will give us just the tools we need.