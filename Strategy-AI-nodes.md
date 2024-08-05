# Strategy AI nodes
The strategy AI nodes selects the "long term" goal of the actor; the most important concept you should consider, is that the **behavior** of the actors is _independent_ from the **state** or **state label** of the actors. These AI nodes don't actually involve chasing or fighting monsters, despite their names.

## TCyberBasic_AINode_TimeFreeze
This node is used to stop execution if the actor is under the time freeze effect. 
* Condition: time freeze
* Action: invalidate route if active
* Return: SUCCESS if not time freeze, FAILURE otherwise

## TCyberBasic_AINode_BasicLife
This node is used to perform basic world exhamination and then stop execution if the actor has died, managing also a resuscitation timer for medical staff.
* Condition: health > 0
* Action: update priority queue of actors, check movement space, check for hazards, resuscitation timer
* Return: SUCCESS if alive, FAILURE otherwise

## TCyberBasic_AINode_SearchHelp
This node searchs for medical staff, if the health drops below a parameterized threshold.
* Condition: health < threshold
* Action: search for medical staff, set **destination** to the chosen medic or nurse
* Return: SUCCESS if helper found, FAILURE otherwise

## TCyberBasic_AINode_GiveAid
Search for hurt actors, that need medical aid; this node is used only by medical staff.
* Condition: check for actors to help
* Action: set actor’s position to **destination**
* Return: SUCCESS if actor found, FAILURE otherwise

## TCyberBasic_AINode_RepairVehicle
Search for damaged vehicles, that need urgent repair measures; this node is used only by mechanical engineers.
* Condition: check for vehicles to repair
* Action: set vehicle’s position to **destination**
* Return: SUCCESS if vehicle found, FAILURE otherwise

## TCyberBasic_AINode_Goal
Listen for radio communication from the [Radio](https://github.com/inkoalawetrust/Military-Vehicles-Pack/wiki/Radio) of Inkoalawetrust: not implemented yet.
* Condition: radio communication received
* Action: set goal position to **destination**
* Return: SUCCESS if goal found, FAILURE otherwise

## TCyberBasic_AINode_Fight
This node simply clears the **destination** variable, effectively clearing the "long term" goal.
* Condition: priority queue not empty
* Action: clear the **destination**
* Return: SUCCESS if target found, FAILURE otherwise

## TCyberBasic_AINode_Gesture
This node is executed after the previous one, so in absence of targets, it checks for humiliating animations to perform, to mock killed enemies.
The Super... actors have their own AI nodes, that inherits from this one.
* Condition: target killed
* Action: choose gesture animation
* Return: SUCCESS if gesture found, FAILURE otherwise

## TCyberBasic_AINode_Rest
This node is executed if no monsters are present and no animations should be performed, so the actors simply rest. The Super... actors have their own AI nodes, that inherits from this one, because they have different idle animations, depending if they are carrying weapons.
* Condition: always true
* Action: choose idle animation, weapon cooldown
* Return: SUCCESS