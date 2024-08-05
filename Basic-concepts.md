# Basic concepts

## Event handler TCyberEventHandler
The event handler provides three kind of information to the actors:

1. A list of all monsters living in the level: useful to search for targets and threats.
2. A list of navmesh "enabled" actors: useful to search for medical staff.
3. The damage magnitude related to projectiles and monsters.

The last information is very useful in predicting damage: all standard monsters and projectiles are included in the event handler, and every time an actor receives damage, it updates the list. When an actor needs to know the potential damage of another one, it has two choices: a "reactive" solution and a "informative" one; whenever an actor suffers damage from a projectile, for instance, it knows the damage, but it's too late, so this function provides some useful data, to avoid incoming damage.
There's another use of the event handler, that comes very handy into play: it stores some variabiles, reducing the size of the effective actor objects in game, especially for transient data, that would otherwise get instantiated at "actor" level.

## Priority queue of targets
The priority queue replaces the standard "single target" mechanics of ZDoom, by enabling an actor to keep tracks of multiple targets.
The priority is based on the [Threat assessment](https://github.com/inkoalawetrust/KAI/wiki/Threat-assessment) provided by the KAI library, and additional information coming from the damage magnitude of the event handler, that can override the threat obtained from the KAI library: the "experienced threat level" is a kind of a priority tape, with four levels: RED, YELLOW, GREEN and WHITE. The default value is WHITE, but it can ramp up depending on the damage received.

## Behavior tree
The behavior tree is a concept in AI games, that's very useful: I'm using simple sequences, selectors and utility selectors, in order to create a sophisticated behavior. You may find useful information about behavior trees in github.