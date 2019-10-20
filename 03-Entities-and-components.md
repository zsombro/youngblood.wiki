So far we've looked at general outline of what a `youngblood` game looks like, but we haven't really built anything that actually works. In this chapter, we are going to go through some basic theory and look at the fundamental building blocks of `youngblood`.

## Why not just use OOP?

Generally, developing games using an object-oriented mindset seems to make a lot of sense. I mean, every object you render on screen is going to have some common properties, like their position or orientation. However, as your game grows more complicated, this approach becomes very problematic: imagine you have a class for controllable objects (like your player) and static objects, like a tree. What if your desiner came up with the idea of a controllable tree and wanted to quickly prototype it before including it in the final game design? This brings up several problems:

* You would either have to use multiple inheritance (which is either not available in your language or just not recommended) or you would have to reorganize your inheritance tree to make this work
* This means your game designer needs your help to try their idea, and has to spend development time on a simple game mechanic prototype which might not even make it into the game
* The above problem is caused by the fact that it's costly to develop an editor for such a rigid engine and even if we did provide one, it would need to be updated every time we tweaked the architecture of our game

The last two points are especially problematic, since real, commerical games change a lot during their development, which means that it's easy to waste precious time you cannot afford, since you're under serious market pressure. Is it possible to resolve these problems in a maintainable way? Well, I'm GLAD you asked!

_(I sidenote before you jump at me: it is perfectly possible to develop a game using OOP when you're pretty sure about your final design, but please trust me when I say that you probably aren't.)_

## The Entity-Component architecture

It's important to note before we start that Entity-Component-System architectures are an incredibly large and complicated topic with numerous nuances and implications. `youngblood` is not a serious, "by the book" implementation of this approach, but was heavily inspired by it.

### Entities and components

The basic idea is that instead of uniting data and operations, we strictly separate them and turn towards a data-driven design. The fundamental building blocks of our game are _entities_, which are basically nothing more than an identifier and a collection of _components_. Components will be used to give certain traits to our entities: position, velocity, collider, graphics to render, etc.

Let's create a bunch of entities and components using `youngblood`!

```typescript
import { Entity, Position, Velocity } from 'youngblood';

const e = new Entity();
e.addComponent(new Position(100, 100));
e.addComponent(new Velocity(10, 10));
```
In this simple code example, we create a new Entity and add two components two it: `Position` and `Velocity`. These two components are generally intended for entities that are supposed to move and as such, this is probably the most common pattern you'll see while using `youngblood`.

It is crucial to understand that just like the entities that contain them, components contain absolutely no logic either! They only describe our game's objects and keep track of their state. At this point you may rightfully ask the question: if our objects cannot contain logic, how do we actually do anything? GREAT question!

