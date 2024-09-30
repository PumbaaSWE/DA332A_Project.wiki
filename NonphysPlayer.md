# NonphysPlayer prefab
The `NonphysPlayer` prefab contains a camera in itself. Make sure no other cameras are active in the scene where you're using the prefab.

## Nonphys Controller
The controller has a `mouseSensitivity` value, which is private at the moment. This can be changed later when it's needed.

This controller is, contrary to `FPSController` not physics based. It is using a simplified model of physics for easier customization and control over the movement. The Movement variables are fairly straight-forward. The `slopeAngle` value determines how many degrees steep a slope is in order to not be considered ground anymore.

Keep `height` and `crouchHeight` 2x the value of `radius`.

`collideWith` determines what the player can't walk through. The collision checks ignore triggers.

The `radiusDiff` and `distDiff` variables changes the spherecast that performs the ground check. Experiment with it, but I found that you probably want `radiusDiff` to be negative and `distDiff` positive.

## Weapon Handler
## Interactor
## Hidden Inventory
## Flare Thrower
## Detectable Target
## Player
## Health
## Player Hitbox