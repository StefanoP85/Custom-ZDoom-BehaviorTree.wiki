# Combat AI nodes
These nodes performs the target selection and decides the best weapon if there are choices. I tested some "randomness" in the target selection, but this ususally causes much confusion and difficulties, so these nodes select always the highest priority target.

## TCyberBasic_AINode_BasicCombat
Select the highest priority target.
* Condition: visible targets count > 0
* Action: set the target
* Return: SUCCESS if target has been set, FAILURE otherwise

## TCyberBasic_AINode_CombatMelee, TCyberBasic_AINode_CombatMissile, ...
These nodes are executed from an utility selector. Each node has an utility calculation function, please look at the Super... actors to inspects the details.
* Condition: the target has been set
* Action: choose target according to utility, setting state Melee, Missile ...
* Return: SUCCESS, RUNNING or FAILURE