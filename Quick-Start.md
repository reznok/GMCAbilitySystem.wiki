This Quick Start will step you through getting GMAS installed and building some basic abilities.

# Requirements

1. GMCv2
2. GMC Demo Project (Obtainable From Discord, Preferably Version 7b)
3. GMAS (Git clone it into the Plugins directory)
  
At the time of writing, you must compile GMAS from source along side GMC. This is because GMAS includes a custom SyncType that must be built into GMC. This requires a minor edit to the GMCCore.  
  
In `GMCCore.Build.cs`, inside the GMC Plugin, add the following two modules to the `PublicDependencyModuleNames`:  
```
StructUtils
GMCAbilitySystemTypesInclude
```

If everything compiles and the editor launches, you should be good to go!

# Hooking Up The Ability System Component (ASC)

For this guide, we will be using the `BP_TPCharacter` and `BP_TPMovement` blueprints located inside `GMCv2 BaseCharacters Content`. You can either use them directly, or make a copies. Make sure to update the BP_GameMode Default Pawn if you make a copy. These will be referred to as the CharacterBP and MovementComponentBP.  
  
Begin by adding a `GMC Ability System` component to the CharacterBP. 

<img src="https://i.imgur.com/7qJ1jyq.png"/>

Then, open up the MovementComponentBP. Quite a bit needs to be done here, as it's where we'll be wiring GMC into the ASC. The ASC has matching functions for the relevant GMC Events that need to be connected. 

Create a local variable of type `GMCAbilitySystem` component.  
<img src="https://i.imgur.com/r3urMI9.png"/>  

The only "complicated" one is `Event Bind Replication Data`:  
<img src="https://i.imgur.com/qCTRLwS.png"/>

The following Events just need to be hooked up to their matching ASC names:
```
Pre Local Move Execution
Gen Ancillary Tick
Gen Simulation Tick
Gen Prediction Tick
```

When it's done, it should look like:
<img src="https://i.imgur.com/nUoIvOY.png"/>

