# Anything Goes

In "Anything goes", I will implement whatever control algorithm I randomly came up with. Here, I can try to mimic established theories or try something new.

## "blind" walking gait
Implemented a gait that looks appropriate. Obviously, it doesn't walk. (IMG_5351.MOV without rubber at feet, IMG_5354.MOV with rubber at feet, both cycle=0.7) Slipped a a lot at the feet -> bound rubber bands to feet
![](img/blind_walk.JPG)
![](img/first.png)

## updated "blind walking"
Looking at the first walks, found some issues (and came up with possible solutions)
### foot kick turns entire robot
the placed foot propels entire robot with friction force, but force doesn't go through center of CoM; therefore it acts to rotate the robot. This is sometimes not an issue(dunno why)

If foot is rotated through its roll axis (waist_thingy_joint) inwards, the friction force can go through CoM. The other leg in the air must roll same way to get out of the way. They could be coupled to roll the same amount?

### foot slips
get more grippy soles

### next step position does not compensate for when it loses balance
even if

### foot contacts ground when it is still "unbending"
Foot contacts ground before normalized_time=1.0, so the "cos(0) ~ cos(pi)" movement is still going on. This motion is the opposite of what the feet should be doing, and s

## point contact robot
rotates on its feet when raising the unsupported leg. Must compensate with "arm swing" that cancels out the momentum caused by swinging the leg forward.

Should probably study more about the topic and implement a feasible method for walking...
