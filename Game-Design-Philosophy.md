# Game Design Philosophy

* [Home](.)

#### Related:
* [Coding Standards And Practices](Coding-Standards-And-Practices)

--------------------------------------------

## RimWorld

### Current Meta

#### Killboxes

Killboxes are the most common way players defend their colony. This is because they are extremely effective.    
Killboxes make combat not interesting, so there needs to be a way to re-balance combat to make them obsolete.     
Simply making killboxes not work without making non-killbox defense viable is also not an option.

#### Wealth management

Because threats such as raids get harder based on colony wealth; the best / meta strategy is to intentionally limit / manage the total accumulated wealth.     
I find this to not be a fun element of gameplay.

--------------------------------------------

## General

This section will provide my general thoughts on game design, not limited to RimWorld or any other specific game.

### Rules Of Game Design

Here i will attempt to create a list of universal-ish rules that should be followed to make a game enjoyable.

#### 1. No Hidden Mechanics

A game should not have mechanics that are hidden from the player.    
If the player never sees it and it doesn't improve the experience, it's probably bad.    
examples where games break this rule and suffer for it: [Project Zomboid Nutrition System](#Project-Zomboid-Nutrition-System), [Project Zomboid Zombie Memory](#Project-Zomboid-Zombie-Memory)

#### 2. No Unfair AI

If a game has AI enemies, they should not be unfair, or at least they must not feel unfair.    
examples where games break this rule and suffer for it: [Project Zomboid Zombie Memory](#Project-Zomboid-Zombie-Memory)

## Examples

This section will provide examples of game design decisions that i have found to be either notably bad or good from the player's perspective.

### Un-Fun / Bad

#### Project Zomboid Nutrition System

In [project zomboid](https://store.steampowered.com/app/108600/Project_Zomboid/) the player character has *hidden* nutrition values that affect *something?*. Eating different foods provides different nutritional values, such as proteins or carbs.   

This system is almost entirely hidden from the player, as there is no way to know what your current nutrition levels are, and there is nothing telling you if your current levels are causing a buff/debuff.   

The reason i think this is bad is that it is mostly hidden. It adds hidden complexity that doesn't add much in terms of fun.

#### Project Zomboid Zombie Memory

In [project zomboid](https://store.steampowered.com/app/108600/Project_Zomboid/) a very bad design choice was made in regards to how zombies track the player. The issue is that the zombie can still effectively 'see' the player a couple of seconds after breaking line of sight. The reason that this is bad, is that players who know of this are almost forced to exploit it to survive in the game. The way this is exploited is by waiting in place for a couple of seconds after breaking line of sight of a zombie to make sure that they are no longer seeing the player trough walls. This is not intuative either, as you would never intentionally stop moving away from a threat to escape it, but due to this 'memory' (x-ray) players are bound to exploit it and cause un-fun metagaming.

### Fun / Good

--------------------------

## Maps And Waypoints

### Ideas

* In addition to a waypoint/marker system, a map should also allow designating areas in addition to the usual point based waypoints.
  * Would be good for many games, like minecraft, zomboid and others.
* Drawing lines on a map would also be useful, including lines with arrows to indicate directionality.
* Moving existing waypoints via dragging may be a nice QoL feature, would need to hold some modifier key and then click and drag. Modifier key is to prevent accidental movement of waypoints
* Waypoints should have some way of tagging/categorizing them, so with a lot of waypoints, the player could hide certain categories/tags
  * Tags or categories could be stuff like 'Ore Deposits' or similar
* Having a description field for waypoints could be nice
* Waypoints should ideally have 2 name fields, one short and one long, the short one can be used for map markers and in game rendering, where the long name and description is displayed on hover on the map, or when looking at the waypoint in game

--------------------------------------------