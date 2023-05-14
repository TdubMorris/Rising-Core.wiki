# Multipools

Multipools (also called Vehicles) in Rising Core are large, moving things. A multipool could be anything from a covered wagon to a dragon to a city-sized cruiser. All multipools are defined by the presence of multiple health pools, each health pool part of a component that is critical to allowing part of the multipool to function. Such parts are called Components (or Subsystems).

## Passive and Active Components

Components on a multipool are divided into 2 groups: passive and active. A passive component only needs to have more than half its health in order to provide full functionality. Examples include the shell component. An active component requires a creature to operate it. Examples include piloting and weapons.

## Rules common to all Components

All components are governed by a set of common rules. First is its hit points and hit point maximum. These are vital to ensuring the component remains operational. If the component's hit points is less than half of the component's hit point maximum the component ceases to function, and whatever the component provided can no longer be used. If the component's hit points ever reach 0, the component is considered destroyed, and must be replaced by another component. A creature next to a component can spend their action to repair the component. The creature must make a Arcana/Technology check against the component's Complexity score, and on a success, adding the difference between the component's Complexity and the result to the number of hit points the component has.

Second is the component's Complexity score. This is used for repairing the Component, or trying to sabotage the Component. A creature trying to disable a Component must make a Arcana/Technology check against the Complexity, and on a success, disable the component, making it act as if it were under half its hit points. 

## Power Networks

Some components, like engines or some weapons, utilize an onboard power network to provide their functionality. Components that require power to function are called Powered Components, while those that do not are Unpowered Components. Any multipool that has Powered Components must have at least 1 Power Source component for each Power Network on it. At the beginning of each round, each Power Source provides a certain amount of power to its connected network, and the sum of that is the network's Power Gain. In addition, each Powered Component consumes a certain amount of power off the Power Network to continue functioning, and the sum of all power consumers on the network is the network's Power Loss. If a Power Network's Power Loss is greater than its Power Gain, the network experiences a brownout, where no components on the network can function until enough components are turned off to lower the Power Loss to equal or be below the Power Gain. To save brainpower and/or computing power, Power Gain and Power Loss only have to be recalculated when a component is turned on or off or disabled/repaired on the network.

## Powered Components

Powered Components have several special rules governing them. First is the component's Power Consumption, which is a static number. This number must be met in order for the component to be operational. Second is its Enabled status, which is either on or off. A creature can spend their bonus action to change this value if they're next to either the component or a place where the component can be remotely controlled. 