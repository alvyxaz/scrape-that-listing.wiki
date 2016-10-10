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

## Master Server Structure

**Master Server** itself is actually a pretty simple script, which:
* Listens to a specific port for clients, so that clients can connect to master server
* Looks for modules in the scene and initializes them.

You can start the Master Server in **any scene** by creating a game object and adding `Master` component to it. Here's an example of the most simple Master Server you can have:

![](http://i.imgur.com/0eQIJPf.png)

To add modules, you simple add new game objects and attach module components to them. It doesn't matter where you place your modules in the scene, for example:

![](http://i.imgur.com/Cv05aoI.png)

⚠️ Some of the modules have dependencies (other modules they depend on). If you add such a module without adding it's dependency, its `.Initialize(IMaster master)` method **will not be called**.

## Modules Explained

As described above, master server merely initializes other modules. You can find modules in the `Barebones/MasterModules/` folder.

![](http://i.imgur.com/JxvmvFQ.png)

A few words on modules:
* Modules are intended to **add functionality to Master Server**.
* Modules are unity components, and can be extended by extending their virtual methods.

Let's say you've decided to add a shop to your game. Shop processes (buy/sell, etc.) should be handled in the central server (master server).

So, to add new functionality (shop) to the master server, we can create a **ShopModule**, which will handle buy / sell requests from clients.

When working on a game, your Master Server will be a combination of custom modules and modules from the framework

:link: [**More info about creating modules**](https://github.com/alvyxaz/barebones-masterserver/wiki/Creating-Modules)

## How To Structure Your Game And Servers

ℹ️ In this guide, I will refer to **Server** as an **application**/process (not the machine) which listens to a specific port.

This section should help you with one of the most difficult concept of the framework to grasp - servers within Unity.

