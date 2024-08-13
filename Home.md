Welcome to the Custom-ZDoom-BehaviorTree wiki!
[GZDoom](https://github.com/ZDoom/gzdoom) is a powerful game engine, that allows sophisticated behavior of their actors; I used it, to create some sophisticated actors, that are not only smarter, thanks to [KAI](https://github.com/inkoalawetrust/KAI) library of Inkoalawetrust and my navigation mesh system, but also tougher and less predictable.
Some actors have no assets, and I share only the source code, as an example of their capabilities: they can use multiple weapons for instance.
The following topics describes the elements of this mod.

## Features of this implementation

Priority queue of target, using threat assessment.

Projectile projectile dodging by strafing and jumping.

Tactical movement in space, considering obstacles (including players) and multiple threats, managing the preferred distance from them.

![Moving pattern](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/blob/main/WikiMedia/Moving.gif)

Actors can choose amongst multiple weapons and different attacks.

![Weaponry](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/blob/main/WikiMedia/Weaponry.gif)

[Event handler TCyberEventHandler](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Basic-concepts#event-handler-tcybereventhandler)

[Priority queue of targets](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Basic-concepts#priority-queue-of-targets)

[Behavior tree](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Basic-concepts#behavior-tree)

[Strategy AI nodes](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Strategy-AI-nodes)

[Tactical AI nodes](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Tactical-movement-AI-nodes)

[Combat AI nodes](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/wiki/Combat-AI-nodes)

