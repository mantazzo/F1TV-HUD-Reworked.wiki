# Frequently Asked Questions (FAQ)

These are some of the questions that people might have about this project.

## What is this project?

This project is an attempt to recreate the F1TV HUD Overlays pack (that you can still find on Overtake.gg) for more recent Codemasters F1 games, with additional improvements and useful changes. Current target is the Codemasters F1 25 game.

## What version of SimHub do I need for this? What plugin does this require?

No, this "version" of the overlays does not rely on SimHub at all. It's a completely independent system.

## Wait, what do you mean it does not require SimHub?

This may come as a surprise to some of you, but you do NOT need to depend only on SimHub to have various overlays. There's always an alternative choice that can work out in one way or another.  
SimHub is a convenient piece of software because of various useful features being put into one place, and I respect the developer for making such a fine tool. However, even that application has certain limits - plus, if you wanted to get the maximum from Codemasters F1 games on SimHub, you usually need to rely on other plugins, and that can cause additional lag, among other things...

### Hold on, does this mean I can ditch SimHub??

Not really. As I basically said, SimHub is a powerful tool, and it has an easy setup for "port redirection", in case you want to run multiple applications using the UDP data that the game provides. This project is only a bunch of Overlays you can use, it does not provide other features.

## So what's the goal of this project?

The goal is pretty simple - provide an Overlays system that's somewhat easy to use and doesn't require SimHub, and offer the old F1TV HUD overlays for Codemasters F1 players to use in streams and recordings (and maybe to some extent be able to use them for yourself while in-game).

### Only streams and recordings? Why can't I use them while I'm in the game?

The scope is primarily to use them to enhance your recordings or streams with these overlays.  
These overlays are purely remade into webpages, with the aim of adding them as sources for your streams or recordings. With my current capabilities and knowledge, I don't think I am capable of offering an option to use them while you are in the game (at least at the moment).

## So... What exactly does this project use?

Pretty simple answer - it is a Node.js project, currently using [f1-udp-parser module by deltazeroproduction](https://github.com/deltazeroproduction/f1-udp-parser) with support for F1 22, F1 23, F1 24 and F1 25. There isn't much more to that, to be honest. (Sidenote: I have tried using Bun Runtime instead of Node.js Runtime, however, Bun Runtime seems to have some critical issues with certain packets after some time, so I reverted back to the Node.js setup.)

## What Codemasters F1 games are supported?

The aim for now is to provide full support for F1 25 game. Since the UDP parser module supports older games (starting from F1 22), some of the overlays might already work properly with less recent games, but the current setup is to set the overlays up for the current latest F1 game (F1 25 for the time being).

## What systems does this project support?

The primary target is Windows systems - as the recent games mainly support Windows-only, I am working with Windows systems in mind. While my own system is a Windows 11 system, it should work on Windows 10 as well.  
Other OS variants (like Linux or Mac) might work as well, but your mileage may vary (YMMV).

## What's the performance of these overlays? I heard that some of these overlays performed really badly back in SimHub.

Unfortunately, I cannot say much. I am a single developer of this project at the moment, and my own Laptop is what I could consider "powerful enough" (Core i9-13900HX, 32GB RAM, RTX 4070 8GB), so at least on my system things have been running well so far. Plenty of further testing is required and feedback is always appreciated.

## Okay, we got so far already - now, how do I set this all up?

Excellent question - the installation and setup may look scary, but they really aren't. You just need to understand how to use your computer and how to use the Command Line (or Terminal, whatever name you prefer). Check the Installation pages in the Wiki (currently WIP, come back soon).

## Right, and how do I use them?

That's actually pretty simple - add the links as sources, place them around, and enjoy your "immersive" footage. Check the Usage pages in the Wiki (currently also WIP, come back soon to check them out).

## What's the project's stance on AI use?

Let me put this in a simple way:  
* No assets have been AI generated, and will never be used officially (unless stated otherwise with a specific note on "Why" and "When will it be changed").
* Using AI to assist in coding is fine - if I'm honest, a lot of the project so far has been done with the help of AI, as I wouldn't have made it on my own. 

## I have even more questions!

I hope to expand this FAQ with more questions and more answers over time. But as usual, if you have any questions about this project, feel free to reach out to me and I'll answer whenever I can.

---
Once again, thanks for checking this project out!