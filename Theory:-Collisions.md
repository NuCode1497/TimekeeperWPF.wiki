The following is an archive of the issues and theory I worked though to design the process of positioning CalendarTaskObjects based on CheckIns based on past user reports, PerZones, and InclusionZones, and when CalendarTaskObjects inevitably occupy the same space on the calendar. They need to be repositioned according to their designated zones, whether they fulfill their allocations, and respecting priorities. This ends up doing a lot of shrinking, pushing, and redistributing into new objects.

This isn't necessarily in chronological order or anything, it's kind of a mess and some of it is irrelevant or contradictory to what I actually decided to do in the final code. It will most definitely make no sense to anybody.


### Collision Theory

A CalObj C can be pushed if it has start/end unlocked from the respective direction.
If C has both start and end unlocked and it has room within its Z in the direction of the push, then both start and end are pushed.
If C has start unlocked but end is locked and it is being pushed from the left, only start will be pushed and C will shrink. Likewise in the opposite direction.
~~If C shrinks, try to add the lost time to sibling CalObjs.~~
If C is pushed but does not have room in its Z, it’s the same as if the side with no room is locked and C will either shrink or cant be pushed.
If C1 is inside C2, decide to either delete C1 or split C2.
Decide on if C1 or C2 is pushed/split/deleted/shrunk based on a combination of priority, if either has room to be pushed, if either has insufficient resources

In an intersection between C1 and C2…
C1 ∩ C2: C1.Start < C2.Start, C1.End > C2.Start, C1.End < C2.End
C1 Inside C2: C1.Start > C2.Start, C1.End < C2.End

A collision between two CO's is simple, but 3 or more becomes non-trivial and could cause Ping-Ponging and we need to come up with a better solution.
When calculating collisions, we will incorporate knowledge of previous collisions.
After a collision between two objects where they become tangent, both remember each other from the direction it was placed. An object can remember two tangents, one for each side.
After a push, the two objects become tangent where start == End or Start == end. So long as they remain tangent, they will be remembered and used in subsequent collisions until they are not.
When calculating a collision between two CO's where one is pushed, we check if we can push in that direction by checking if each tangent in that direction can be pushed.
In a collision between C1 and C2, where C2 is pushed right, each CO, in a chain to the right where each is tangent to the next, is compared to C1 to see if its context beats C1's context. We will look for the first case in the chain where we can decide to shrink a CO, push the chain, or if we can push C1.
We also need to consider that a push may not completely handle the collision. Push as much as possible, then run another collision test. Only set tangents when it is confirmed that the collision was entirely successful.

In a collision where C1 is inside C2, C1 © C2, decide to delete C1 or split C2
C1 locked or higher priority?
~~Does C2 have room to be split and pushed left or right?~~
_Does it make sense to split and will the split parts be large enough?_
After deciding to split or delete, we are trying to change the collection, which is not allowed inside a loop. We need to immediately break the loop by returning from CalculateCollision(), add the changes to the collection, and call CalculateCollision() again.
We can't delete an insider if it has a lock.

**"In a collision C1 © C2:**
**We will return the new CO or the CO to delete called RC.**
**If C1 > C2 or C1.S🔒 or C1.E🔒, Split C2 in the middle of C1: Find Middle of C1 called MDT. RC is new CO where RC.S is C2.S, RC.E is MDT. Set C2.S to MDT. Return Tuple(RC, NEW)**
**Else RC = C1. Return Tuple(RC, DELETE)**
**Stop the CalculateCollision() loop to modify the collection. Run CalculateCollision() again.**
**Results of a split will be handled again in terms of intersection collisions."**

There's a few ways we can do splits: middle split, where the outsider is split at the middle of the insider. Left split, where the outsider is split at insider.start. Right split, outsider split at insider.end.

In a collision where C1 intersects C2 from left to right, C1 ∩ C2, decide to push or shrink C1 to the left or C2 to the right
Is C1.E🔒? Is C2.S🔒?
Does C1 have room? Does C2 have room? 
**C1 has room to the left if C1.S is unlocked and C1.Z.S < C1.S and ((C1.LT == null) Or (C1.LT.E is unlocked and C1.LT has room to the left)).**
**LT.HasRoom = T when LT has no locks and LT.Z.S < LT.S and (LT.LT == null or LT.LT.HasRoom == T)**
**LT.HasRoom = F when LT.E🔒 or LT.S🔒 or LT.Z.S >= LT.S or LT.LT.HasRoom=F**
**"In a Collision C1 ∩ C2: **
**Find the left side data: Determine C1HasRoom.**
**If C1.HasRoom == T, LC is the LT where LT.LT == null. LP = LC.P.**
**Else If C1.HasRoom == F, LC is the nearest LT where LT.S🔒 or LT.Z.S >=LT.S or LT.LT.E🔒. LP = WL.P where WL is the LT with the lowest priority from C1 to LC.**
**Find the right side data: Determine C2HasRoom. Find RC. Find RP. **
**Determine collision result based on comparing C1HasRoom=T|F, C2HasRoom=T|F, and LP >=|< RP.**
**If C1 is pushed, C1 can be pushed by MIN(C1.E - C2.S, C1.S - C1.Z.S, IF C1.HasRoom=T then LC.S - LC.Z.S, IF C1.HasRoom=F then WL.Duration)**
**If C1 is shrunk, C1 can be shrunk by MIN(C1.E - C2.S, C1.Duration)**
**Set Tangents."**
See Collisions2

### Collision Priority
What if there is a collision between C1 and C2 that causes C2 to be pushed very far to the right such that C2 shrunk and became insufficient. Then the next calculated collision between C1 and C3 where C3.P > C1.P. C2 was pushed far past the end of C3. C1 is then shrunk so that it is tangent with the start of C3. But now there is a huge gap between C3.End and C2.Start. 
Perhaps to attempt to avoid this problem, try to do collisions in order of priority. Pick the highest priority CO, find the CO's it has collisions with, then order the calcualtion of those collisions by each colliding CO's priority. This isn't going to solve the problem completely, but will lessen the necessity of the intensive solution in the next step.
The gap can be filled during AllocateInsufficient() that looks for tasks that are insufficient and tries to add time to identified gaps.
Perhaps for each gap, detect which tasks are at each end of the gap, detect if either of those tasks has InclusionZone in the gap, detect if either of those tasks has Insufficient time, then fill in some or all of the time with the insufficient task until either the gap is full, the InclusionZone is full, or the task has met resources and is no longer insufficient.

### Inside Collision
In a collision where C1 is inside C2, C1 © C2, decide to delete C1 or split C2

_### Redistribution_
_Redistribution problem: What if two CalObjs experience a collision where a lower priority task can only be done on a Monday, but the higher priority task can be done any day of the week?_
_Redistribution problem: What if there are three consecutive CalObjs on a Monday. The first is higher priority, but has free area on other week days. The second can only be on Monday. The third also can only be on Monday. We need to make room for the third by pushing the second back, which pushes the first into other days._
_Ping Pong effect: C1 early overlap C2 early overlap C3. C2 < C1. C2 < C3. When C2 collides with C1, it is pushed away from C1. When C2 collides with C3 it is pushed away from C3. C2 ping pongs back and forth between C1 and C3 forever. The triple collision is never resolved._
_CalObjs should be pushed until no room is left in any InclusionZone, then by priority._

_### Redistribution_
_is there a way to determine if an object can be redistributed and by how much?_
_The consequence of not calculating this is that in the case where a non-redistributable lower priority C1 collides with a redistributable higher priority C2, the lower priority C1 will be incorrectly overwritten by the higher priority C2 that could have been redistributed._
_If we do nothing about this, the user will have to confirm times that would otherwise be pushed out by something that could have been redistributed._
_What if we, instead of detecting if C2 can truly redistribute, we detect if it might be able to based on if there is room for its sibling CO's. Then we put C2 in a "redistributing" state, finish the Measure/Arrange pass, then do a second Measure/Arrange pass. In the second pass, any CO in a "redistributing" state that failed to redistrubute in the first pass (wherein the time lost from the collision was not redistributed fully), will gain back the leftover time and go through another collision but this time assume that it can't be redistributed. Therein only after giving redistribution a try will C2 overwrite C1._


### Multi-Pass Collision Tests: to solve redistribution problem
**First, for each collision, only push during an intersection collision and only split an inside collision when insider wins. Otherwise, ignore the collision.**
**Second, for each remaining inside collision, split.**
**"Third, for each remaining collision, find empty spaces. **
**Using the loser C, for each empty space, if the empty space S intersects an inZone Z of the C.Per, shrink C up to Min(size of empty space, size of collision overlap), then FillEmptyWithInsuffZ(S, Z).**
**Using the winner C, do the same."**
**Fourth, check if any collisions still exist. Assume that these collisions cannot be redistributed and will be handled with shrinks.**

### Improving Redistributions
"See Case 1
T2-T3 collision tries to redistribute, cant, T2 shrinks.
What SHOULD happen: T4 redistributes.
In a similar case (Case 2) where T4.P[90], T4 does redistribute."
Keep track of when an object tried to redistribute. CanReDist = T by default. CanReDist = F after it is attempted to redistribute.
Loop step1-step3 whenever a redistribution occurs.
We need to redesign the collisions table to account for whether or not an object can redistribute, however the object we care about is the WeakestC (WC) found in LData RData 

### Allocation.InstanceMinimum
Don't mess with AllocateTimeFromCheckIns.
In AllocateTimeFromFilters, before attempting to allocate, make sure there is enough room in the zone for the allocation.
In CalculateCollisions, before splitting, check if the split allows enough allocation for each side of the split.
In CalculateCollisions, before shrinking, check that the max amount that can shrink accounts for InstMin, and if not, then delete the object.
In CalcuateCollisions, before redistributing, check that it accounts for InstMin, and if not, then don’t redistribute.
In AllocateEmptySpace, don't allocate unless it can at least allocate InstanceMinimum

### Allocation.Limited
In allocations, when checking TimeConsumption.Remaining, if Limited, don't go under 0.
In CalculateCollisions, if Limited=T, always treat the object like it has lower priority.
In GetPushData, prefer a WC where Limited=T
In CleanUpStates, flag Limited tasks that have negative remaining allocation

### Redistribution Fix
There are problems that occasionally arise when trying to push to trigger a redistribution. This happens when LWC < C1 or C2 > RWC.
Instead of pushing and hoping that the redistribution will eventually happen in another collision loop iteration, we need to do it explicitly by pushing everything in the direction of the redistribution and doing the redistribution all in one go in the same iteration.
The redistribution should be done last, to be sure that the initial collision does not interfere if the redistribution is to overwrite the collision.winner.
_If the redistribution fails, we need to undo the sequence of pushes. Maybe not?_
This also means we need to cascade push for similar cases with shrinks in the same way.

### Collision redesign
Assigning LR by start doesn’t work because it causes hot potatoes.
Assigning LR by tangents doesn't work because it causes L or R to be on the wrong side.
We should always cascade push.



















