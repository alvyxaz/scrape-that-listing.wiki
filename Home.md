This guide is intended to give you a general introduction on how the framework works and how you can use it in your game.

## What is The Master Server Framework

In general, **Master Server** is a type of server to which everything connects (a central server). 

Master Server Framework is a framework designed to kick-start the development of such server.

#### Why And When Would You Want To Have A Master Server



#### A Few Points About The Framework

* **UI is decoupled from the functionality** - UI components are included in the asset mainly to demonstrate how you can use the API. For example, if you want to display Game Servers list in a special way, you don't have to use the example provided - you can make request to server, and display the data received however you want
* **Source code should not be edited** - you should 
* **You don't have to use everything** - framework can be useful for many games, but not many games need all the functionality. Sometimes, all you need is authorization and some custom code

#### When To Consider Including Framework Into Your Game

You can start using the framework at the same time you start your game, or you can integrate it into an existing game.

When I work on games, I like to concentrate on the gameplay first (for example, making a basic uNET prototype). After I have the prototype, I include the framework and start working on game-specific modules and import the ones that are already within the framework, to reduce the amount of work.

## Master Server Structure

