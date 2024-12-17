# ClimbPlayerNoGun prefab
(Successor to ClimbPlayer, NonphysPlayer)

The `ClimbPlayerNoGun` prefab is the most recent player prefab, so that's the one you should put in your scenes. The prefab contains a camera in itself. Make sure no other cameras are active in the scene where you're using the prefab.

## Nonphys Controller
The controller has a `mouseSensitivity` value, which is private at the moment. This can be changed later when it's needed.

#### Movement
This controller is, contrary to `FPSController` not physics based. It is using a simplified model of physics for easier customization and control over the movement. The Movement variables are fairly straight-forward. The `slopeAngle` value determines how many degrees steep a slope is in order to not be considered ground anymore.

#### Collision
Keep `height` and `crouchHeight` 2x the value of `radius`.

`collideWith` determines what the player can't walk through. The collision checks ignore triggers.

#### IsGrounded
The `radiusDiff` and `distDiff` variables changes the spherecast that performs the ground check. Experiment with it, but I found that you probably want `radiusDiff` to be negative and `distDiff` positive.

#### Stamina
Running will deplete stamina with `sprintCost` per second and jumping will instantly deplete stamina with `jumpCost`. Note that the stamina will only be depleted if the player has enough stamina to perform the action. After performing an action that consumes stamina, the stamina will start to recharge after `rechargeCooldown` seconds, by `rechargeRate` per second.

## Cheats
Cheats can be toggled by pressing 'F12'. Note that disabling cheats doesn't actually remove actives like night vision and noclip. It only toggles the ability to toggle xd

- Clear the console by pressing `§` (above the tab key on swedish keyboard)
- Toggle night vision by pressing `C`
- Toggle noclip (to fly and go through walls) by pressing `V`.
- Toggle god mode (invincibility) by pressing `B`
- Teleport to the start elevator by pressing `Home`
- Teleport to the end elevator by pressing `End`
- Set marker by pressing `Return` (Enter)
- Teleport to marker by pressing `Backspace`

## Weapon Handler
## Interactor
## Hidden Inventory
## Flare Thrower
## Detectable Target
## Player
## Health
## Player Hitbox