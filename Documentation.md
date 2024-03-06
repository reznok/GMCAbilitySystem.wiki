# General Concepts

GMAS is built to make the process of adding Abilities to your game as easy and extendable as possible. It's a framework to allow developers to build anything they can imagine without having to worry about too much of the multiplayer tech. With its tight dependence on GMC, it is only intended to be used for multiplayer games. If you're making a single player game, use GAS.

Some examples of abilities that are possible to add with GMAS:
* [Sprinting with a stamina bar](https://forums.unrealengine.com/search?q=multiplayer%20sprint%20stamina)
* Damage Over Time Effects (Burn baby, burn!)
* Teleporting
* Grappling Hook

# GAS Comparison

GMAS functions very similarly to GAS. The following apply to both systems:

* Everything is client predicted by default
* Abilities are typically implemented via Blueprint
* Attributes, Abilities, and Effects concepts are used very similarly
* Attribute changes are handled via Effects
* GameplayTags are used extensively (Though


There are some differences that mostly surface at a deep technical level, mostly around how data is passed through GMC. However, here are some surface level differences:

* **No C++ needed** to get started! Everything functions through BP, but can be extended via C++.
* Effect removal can be predicted
* Periodic Effects can be predicted
* Activating abilities is done purely through GameplayTags
* GameplayEffects can be made dynamically at runtime. You can define an Effect spec on the fly.
* Attributes can be defined in the editor via DataAssets

# Ability System Component

The Ability System Component (GMC_AbilitySystemComponent) is required on any actor using GMAS. It is responsible for handling all communication between GMC and the GMAS. See the QuickStart guide for instructions on how to hook it into GMC.

## Properties

**Attributes:**  Attributes that are defined via a Data Asset based on `GMCAttributesData`.  
  
**Starting Abilities:** Abilities that the component will have Granted to it at the start.  
  
**Starting Effects:** Effects that the component will have applied to it at the start. These are applied on the server and replicated down to the client.  
  
**Ability Map:** A TMap of gameplay tags to Ability objects. This handles the association between the two; it's what lets the component know what ability to actually activate when you pass a tag to ActivateAbility. This allows for reusing the same tag for different abilities across different components. Ex: You may want `Ability.Jump` to use a different Ability for a Human than a Monster.


# Abilities

Abilities are actions taken by the Actor. 

# Ability Effects

# Attributes

Attributes consist of an identifying tag (ie. Attribute.Health), a Value, and whether or not they are bound by GMC. Non bound Attributes **cannot** be used for prediction. Bound attributes can be used during GMC's MovementUpdate.

At runtime, Attributes should only be altered via Effects. For example, if you wanted to remove 10 health, apply an Instant effect that modifies health. See Ability Effects for more details. 

# Future Development

GMAS is very early in its development, and is missing a lot of features that GAS has. There is plenty of room for growth, and the plan is to keep adding features over time. If there's a feature you absolutely must have, feel free to reach out to @reznok on Discord. 

