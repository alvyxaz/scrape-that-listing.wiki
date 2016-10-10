# Guide to Framework

This guide is intended to give you a general introduction on how the framework works and how you can use it in your game.

## What is The Master Server Framework

In general, **Master Server** is a type of server to which everything connects (a central server). 

Master Server Framework is a framework designed to kick-start the development of such server.

#### Why And When Would You Want To Have A Master Server

TODO

#### A Few Points About The Framework

* **UI is decoupled from the functionality** - UI components are included in the asset mainly to demonstrate how you can use the API. For example, if you want to display Game Servers list in a special way, you don't have to use the example provided - you can make request to server, and display the data received however you want
* **Source code should not be edited** - asset will be updated regularly, and your changes might get lost in the process of updating. To avoid this, modify functionality by extending classes and listening to events.
* **You don't have to use everything** - framework can be useful for many games, but not many games will need all the functionality. Sometimes, all you need is authorization and some custom code for the game.

#### When To Consider Including Framework Into Your Game

You can start using the framework at the same time you start developing your game, or you can integrate it into an existing game.

When I work on games, I like to concentrate on the gameplay first (for example, making a basic uNET prototype). After I have the prototype, I include the framework and start working on game-specific modules. To reduce the amount of work, I would also include some of the pre-made modules from the framework.

For example, let's say you're making a game in which you can shoot other people and gain coins after killing them. You can make the whole game without a central server, and when it's ready, you can integrate the Master Server Framework to implement authentication, chat and other features.

## Workflow Example

This section should

Lets say you have made a single-scene FPS prototype. The game goes like this: 
1. You open the game, and you're instantly in the game scene
2. You click the "Host" button, your character spawns and starts playing the game.

You decided that this game is not yet ready for production, and it would be way better if there was authentication and games list, so you purchase the Master Server Framework.

## FAQ

#### Do I Need To Start Everything In One Build?
