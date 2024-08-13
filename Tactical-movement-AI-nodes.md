# Tactical movement AI nodes
These nodes perform the movements of the actors, depending on the "long term" goal defined by the Strategy AI nodes; the actors are allowed to take different directions and "disobey" the **destination** variable, if needed. These nodes defines the "short term" goal and performs the actual movements.
Every time the actor moves, it evaluates the spaces in the 8 directions from its current position, with the current angle; the function `UpdateDirSpace` checks for up to 3 steps in these directions, with each steps corresponding to the current "Speed", and the 8 resulting variables are compressed into the `PackedDirSpace` variable (this is more efficient than using 8 integer variables). This is combined with the **time to collision** with the projectiles and other threats in the neighbours, and then the actor chooses the direction with the highest utility and lowest predicted incoming damage.

![Tactics explained](https://github.com/StefanoP85/Custom-ZDoom-BehaviorTree/blob/main/WikiMedia/Tactics.png)

The actor has a preferred direction, which can be reversed if the available space is not enough to perform a step; this result in circular motions around the targets.

## TCyberBasic_AINode_ChaseMode
This node exhamines the highest priority target if present, and decides which speed to use; most actors have two speed, "Walk" and "Run", but the Super... actors have three modes without weapons and one mode with weapons.
* Condition: not in jumping sequence
* Action: check for surrounding space; check for projectiles; calculate incoming damage estimates for 8 directions
* Return: SUCCESS if not in jumping sequence, RUNNING otherwise

## TCyberBasic_AINode_Jump
This node peforms a jump, to avoid incoming damage. I wrote a simple "time to collision" function, that is used in the current position of the actor and in the steps at 8 directions.
* Condition: all 8 directions have incoming damage estimates higher than a threshold
* Action: check for surrounding space; check for projectiles; calculate incoming damage estimates for 8 directions; select the direction according to the available space and perform a jump, set next step to current position
* Return: SUCCESS if jump is being performed, FAILURE otherwise

## TCyberBasic_AINode_CoverZone
Uses the navmesh, to obtain a cover zone if needed; not implemented yet.
* Condition: cover zone found from the navmesh and highest priority target is unstoppable or above a parameterized threat threshold
* Action: set **next step** according to incoming damage and the cover zone location
* Return: SUCCESS if cover zone found, FAILURE otherwise

## TCyberBasic_AINode_NextMove
Exhamines the steps in the 8 directions from the current location and chooses the best one.
* Condition: always
* Action: set **next step** according to incoming damage, **destination** point and utility distance to visible targets
* Return: SUCCESS if next step differs from current position, FAILURE if no movement is necessary

## TCyberBasic_AINode_Move
This node moves the actor.
* Condition: always
* Action: move towards the next step; if movecount = 0 then use `TryMove` else `KAI_MoveTowards`; if `TryMove` fails then use `KAI_MoveTowards`
* Return: SUCCESS