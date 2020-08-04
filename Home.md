# Mob Griefing Effects
## Mob Specific
Effects which are coded directly in to the mob.

| Name              | Effect                                 | Version |
| ----------------- | -------------------------------------- | ------- |
| Creeper           | Can destroy blocks when exploding.     | 1.7+    |
| Ender Dragon      | Can destroy blocks on touch.           | 1.7+    |
| Enderman          | Can pickup and place blocks.           | 1.7+    |
| Evoker            | Can Wololo sheep.                      | 1.11+   |
| Rabbit            | Can eat carrots.                       | 1.8+    |
| Fox               | Can eat berries.                       | 1.14+   |
| Ravager           | Can destroy crops and leaves.          | 1.14+   |
| Silverfish        | Can hide in and destroy stone blocks.  | 1.9+    |
| Snow Golem        | Can leave snow trails.                 | 1.9+    |
| Wither            | Can destroy blocks on spawn and touch. | 1.7+    |
| Zombie variants   | Can attack turtle eggs.                | 1.13+   |

## Shared
Effects which are coded as reusable behaviours, but may only be used by a single mob by default.

### Passive Actions
Effects which occur passively during roaming.

| Effect                   | Used By                                                                     | Version |
| ------------------------ | --------------------------------------------------------------------------- | ------- |
| Can trample farmland.    | All mobs over half a block in size.                                         | 1.7+    |
| Can pick up loot.        | Dolphin, Fox, Panda, Pillager, Skeleton variants, Villager, Zombie variants | 1.7+    |
| Can trample Turtle eggs. | All non-Turtle mobs.                                                        | 1.13+   |


### Active Actions
Effects which occur due to an action actively taken by a mob.

| Effect                                        | Used By                                         | Version |
| --------------------------------------------- | ----------------------------------------------- | ------- |
| Can eat grass.                                | Sheep                                           | 1.7+    |
| Can break doors.                              | Husk, Zombie, Zombie Villager, Zombified Piglin | 1.7+    |
| Can plant and harvest crops.                  | Villager (Farmer)                               | 1.8+    |
| Can create Wither Rose when killed by Wither. | All mobs and players.                           | 1.14+   |

### Projectiles
Effects attached to a projectile.

| Name           | Effect                                               | Used By | Version |
| -------------- | ---------------------------------------------------- | ------- | ------- |
| Fireball       | Impact explosion can destroy blocks and start fires. | Ghast   | 1.7+*   |
| Small Fireball | Impact can start fires.                              | Blaze   | 1.8+    |
| Wither Skull   | Impact explosion can destroy blocks.                 | Wither  | 1.8+    |

\* Starting fires added in version 1.8.

## Variants
Variants refer to a group of mobs that inherit behaviour, if an effect refers to a variant then all of the listed variants inherit that effect.

### Skeleton Variants
 - Skeleton
 - Stray
 - Wither Skeleton

### Zombie Variants
 - Drowned
 - Husk
 - Zombie
 - Zombie Villager
 - Zombified Piglin
