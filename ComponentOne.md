**COMPONENT ONE - HEALTH & DAMAGE SYSTEM**

Creator: Toby Edney

**Overview**

This player health and damage component allows you to move around a player object and interact with an enemy and multiple one time use medkits, it's simple to implement and easy to 
customize.

## How It Works

The component uses three separate scripts: `HealthAndDamage, Movement and Medkit`.

``HealthAndDamage`` - This script is responsible for calculating the distance between the player and the enemy for player damage. In addition, it handles the ui text that conveys your current health
and if your health is zero, kill the player.

``Movement`` - This script uses Unity's input system for creating very simple X,Z movement. 

``Medkit`` - This script uses OnTriggerEnter to check if the player has collided with the object, resulting in an addition of health, and the deletion of the medkit for its one time use.

## Setup & Usage

**The HEALTH AND DAMAGE script includes public variables that allow customization of the code:**
``Character`` - Your character object
``Enemy`` - Your enemy object
``Distance`` - Characters distance to the Enemy
``Distance`` How close to the enemy you need to be to start taking damage
``Damage`` - How much damage you take
``Health`` - Your current health.
``Max health`` - Makes sure your health cannot go above this ceiling
``Medkit health`` - How much health your medkit adds
``Current health`` - Attach a TextMeshPro Text.

- Attach both **HealthAndDamage**, **Movement** scripts into your character. Your character must have a collider with IsTrigger turned on, and a Rigidbody.
Your medkit and enemy objects must have colliders and IsTrigger set to **false**.

- Attach **MedKit** to your medkit object, also make sure it has a collider.

The package contains a PlayerInputs object that is required for this component to run, you are able to use another but make sure its action type is **Value** and Control Type is **Vector 2** OR Vector 3
if you wanted to add a jump mechanic.

Before testing, make sure you follow this checklist:

``Have the PlayerInputs map untouched if you arent sure how to use it``
``Have the UI in the hierarchy with a TMPro text object``
``Make sure every object has a collider, with the character ONLY having IsTrigger on.``
``Adjust the values within the character as you please``

**IMPORTANT**

--if: damage is too high, distance to check is too low, and your character is too close to the enemies, you will instantly die--

Walk around using WASD, walking near the enemy (depending on what distance your checking for - set this within the character) will damage you, walk into a medkit and you will be healed depending on
how much you set.

## Design Decisions & Reflection

I wanted to build this component to be simple and easy to use and integrate to your game. Primarily, I made sure the health and damage script contains variables that you can easily change and tailor to
your game. Reflecting on the development of this component, I agree it came out well and works as it should, where there is room for easier methods to use and also, refinement.

## Extending the component

This component could be extended by making the enemy follow the character, potentially firing a gun. Also, it could be made so the enemy shoots a ray and detect if you are infront, only then could
it damage you.

## Example of what this code achieves

This component achieves a simple collection of game mechanics that allow the player to be damaged by the enemies, get healed by medkits, and make sure to avoid being too close to the enemies.
A good example of which this could be used is an FPS game, where the enemies hold guns and walk around searching for you, with medkits placed randomly around the map to aid your survival.
