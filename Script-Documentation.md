# General Script Documentation
This page aims to document all the various scripts, their functions, purpose, as well as how they work on a bigger overview level.

# Player Oriented Scripts

## PlayerController.cs
This is the script that handles general player movement. It has variables that control acceleration, max speed, as well as how speed is added whilst jumping, falling, etc. It also handles ground friction while not inputting directional buttons `A` or `D`.

```
 public void PlayerMove(Vector2 vec, int dir)
    {
        if (maxHorizontalSpeed > rb.linearVelocityX * dir)
        {
            rb.AddForce(vec * dir * movementIntensity * Time.deltaTime);
        }

        ControlFriction(vec, -dir);
    }
```

In order to accelerate the player, while pressing `A` or `D`, while the player's X velocity is lower than the maximum horizontal speed, a force is added in the direction of the button they are inputting, multiplied by the `movementIntensity` variable, as well as by the time spent generating the frame. This ensures that the acceleration is consistent across varying framerates, as well as gives us a variable to tune the acceleration speed of the player. This all accounts for the direction that is attempted to be input.

For jumping, if the player is allowed to jump (controlled by `PlayerGroundJump.cs`), we set the player's velocity to equal their current velocity, but with an upward vector the size of the `jumpVelocity` variable. Assuming the player is falling, we treat their current Y velocity as 0, which gives us that jumping in the air feeling.

If the `S` key is held, it applies a downward force based on `downIntensity`, allowing more in air control. `slowSpeed` controls how quickly the player decelerates towards 0 while not inputting a horizontal direction.

## PlayerGroundJump.cs
This script houses the main functions of ruling over when the player is allowed to jump, how many jumps they have, as well as the "feel" of the jump. This ensures the player does not retain a jump upon leaving the ground into the air and attempts to protect against some exploits of a system of being allowed to maintain jumps into the air.

The script uses many T/F states in order to understand what the player is doing and how they are interacting with the environment or enemies. The `GetGround()` function primarily just checks the area below the center and sides of the player to see if they are touching any ground objects. This computes out whether or not to set the `onGround` variable to true or false. This is also where the debug raycasts are located.

`LeaveGroundCheck()` checks for when the player is leaving the ground, this ensures that jumps are not stored into the air via some other variables with some timing values given to them. The player either needs to leave the ground entirely first (all their raycasts do not touch the floor at the same time at some point) or some "pity" time needs to have passed (by default ~0.6s) before the game allows them another jump via contact with the ground or scene. These two checks should cover all edge cases. If another jump is not being granted, the likely culprit is the ground detection or the pity timer not functioning properly.

Another variable handled here is the jump timer, which checks for how long the player holds the space bar. Upon letting go, the game applies downward force until a certain threshold is met. This ensures that pressing the button for shorter gives a shorter jump, pressing for longer makes the player do the full height of the jump.

The remaining functions are for handling the pity timers, jump timers, as well as returning the current and total jump counts back to the `PlayerController.cs`.

## PlayerHealth.cs
This script stores the maximum HP value of the player as well as setting it to a new value and updating the UI for it.

`TakeDamage(float)` updates the current HP with the amount of damage taken by the source; this can be imported into other scripts for enemy AI as well as collision to ensure that the player health is properly being interacted with. Following this, it calls `UpdateHealthUI()`, which updates it to the current amount so the player can see how much they have left via the red bar in the top left.

## PlayerAttack.cs
This script handles the spawning of attack hitboxes as well as ensuring player attack inputs go through.

## PlayerDash.cs
This script looks to handle and store the variables responsible for the limits on dashing. The actual dashing speed and movement is handled by `PlayerController.cs`, but this script is utilized to ensure there is a global cooldown (GCD) on using the dash action, no top of updating the stamina.

## PlayerInvul.cs
When the player dashes, they become invulnerable for a short period of time. That specific part is handled by this script.

## PlayerStamina.cs
Anything to do with removing, adding, and/or updating the stamina variable will pass through this script. Stamina regeneration is also handled within this file.

## ThrowShuri.cs
Handles the process of spawning and throwing shurikens from the player, as well as updating the UI.

# Enemies / NPCs
## EnemyDefault.cs
## FlyBoss.cs
## TutRat.cs
## Vult.cs
## bearboss.cs
## bee.cs
## scorpian.cs

# Objects
## BossDoor.cs
## CheesePickup.cs
## Environment_Hazard.cs
## GarbagePile.cs
## HPPickup.cs
## JumpPad.cs
## Key.cs
## ShieldPickup.cs
## Teleporter.cs
## Weapons.cs

# Systems & Interactions
## BoxTrigger.cs
## CameraController.cs
## CameraShake.cs
## DamageFlash.cs
## CameraSpeedZoom.cs
## Fall.cs
## HitScript.cs
## HublevelMenu.cs
## ItemHover.cs
## LogicScript.cs
## Parallax.cs
## Player_Teleport.cs
## Scene_exit.cs
## ShuriMove.cs
This script specifically handles velocity inheritance and hitbox detection for shurikens.

## TitleButton.cs
## TutManager.cs
## Tutscript.cs
## UIMenuFocus.cs
## Walkthrough.cs
## movingplat.cs
## goal_block_S.cs
## projectile.cs
