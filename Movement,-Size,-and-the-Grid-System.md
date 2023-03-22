# The Grid System

Unlike most other TTRPGs, Rising Core has the luxury of providing a cubic Grid System. The system is very simple: creatures and objects occupy cubic sections of the grid. Another luxury is that since Rising Core uses the metric system, the grid unit can be changed easily, though by default it's meters.

## Relative Movement

Movement is relative, what this means is a creature standing on a moving object (like a plane) has no velocity relative to the plane, but they have several hundred km/h relative to the ground they're flying over. Whenever you need to determine whether or not something's moving, compare the object to the largest nearby object (vehicles, planets, and buildings make for good comparisons), and if it's moving relative to that then its probably moving.

## Gravity

Any given Grid system also has gravity associated with it, which moves and accelerates creatures in a given direction. In Rising Core, this value is represented as a velocity added per round. The default velocity/round is 348 m/r/r (equivalent to 9.66m/s/s), so each round a falling object adds 348m/r to its downward velocity, and at the end of the falling object's turn (initiative 0 for objects), it falls its downward velocity. In standard atmosphere, an object stops accelerating once it reaches 500 m/r.

# Creatures interacting with the Grid System

Every creature occupies some cubic volume (most often determined by its size category and whether or not its crouching/prone) within the local Grid.

## Range

Creatures determine whether or not something is within range in a spherical fashion; if any cube of the target is more than halfway inside the sphere with radius equal to the range projected from any point within the creature's own volume, then the attack can be made. With range 5, this means any creature next to or diagonally adjacent to can be attacked. If a medium-sized creature wants to attack, they can attack a creature's feet who is standing atop an adjacent 2-meter ledge, or a creature who is 2 meters below them.

## Creatures Moving

A creature moves through the Grid by expending its movement speed. A creature expends 1 meter to move 1 meter on one axis. A creeature expends the square root of 2 meters traveling diagonally in 2 axes, and the square root of 3 meters moving diagonally in all 3 axes. A creature can't expend more than its movement speed, and must finish having traveled a whole number of meters in each axis.

### Jumping

Creatures can jump. In standard gravity, a creature can jump vertically their Strength score (to a minimum of 1 meter), and jump twice their Strength score horizontally (to a minimum of 1). These jump values change according to the local gravity, so in half gravity, a creature can jump twice as high and twice as far, and in 2 times gravity they jump half as high and half as far. Jumps also expend movement speed. Whenever a jumping creature expends its movement speed but hasn't finished its jump, it finishes at the start of its next turn, expending more movement speed to do so.

## Movement while weightless

Movement while weightless implies a whole different set of rules than normal movement. Creatures cannot jump. Instead, they can change their velocity whenever they are near an object by pushing off of it. They then add their movement speed to their velocity in the direction they pushed off from, and can't change their velocity until they reach another object to push off from. While weightless, a creature doesn't expend its movement speed every turn just drifting, instead they can only expend it while touching an object to push off from. Creatures can't push off objects of a smaller size category, and get only half their velocity when they push off an object of the same size category (the other half is imparted to the object, which drifts away from you).

Flying creatures who are flying via wings can change their velocity up to their flying speed at any time, so long as there's something they're flying through. Flying creatures flying via reactions (like a rocket) can change their velocity at any time, up to teir flying speed.