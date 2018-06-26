`SetUpCalendarObjects()` must go through a number of passes that determines different thing about how CalendarObjects interact with everything

`FindTaskSet()` Find the set of relevant tasks by recursively selecting tasks that intersect the calendar view and tasks that intersect previously selected tasks. Intersect (no tangents): s2 < e1 && s1 < e2

`BuildPerZones()` If a task has a TimePerTime allocation, we need to find the "Per Zones". If there is no TPTA we just allocate once to the full task. We must find every per zone for the entire task.

`BuildTaskMaps()` TaskMap has a set of PerZones. PerZone has a set of InclusionZones and a set of CalendarObjects and a set of CheckIns.

`FindPerSet()` Find the set of relevant PerZones by recursively selecting PerZones that intersect the calendar view and PerZones that intersect previously selected PerZones.

`BuildInclusionZones()` Find the set of time blocks that meet the given filters and are within the given per zone set.

`BuildCheckIns()` For each Task, build a list of CheckIns made of event CIs and zone boundary Cis

`AllocateTimeFromCheckIns()` For each PerZone, for each CheckIn, create or modify the CalObj based on CheckIns tab rules.

`AllocateTimeFromFilters()` For each PerZone, create or modify CalObjs in the InclusionZones, determine the size of the CalObjs based on the Allocation.Amount and the AllocationMethod. If AutoCheckIn, set state appropriately, otherwise set state to Unconfirmed or CheckIn.

`CalculateCollisions()` For each dimension, go through all of the CalendarObjects detecting any intersections, resolved by priority. If a CalObj is completely inside another, either delete the insider, or split the outsider. When a CalObj takes precedent over another in a collision, subtract from TimeAllocation. In some cases where normally a split would happen, it might cause a small part of the split task to exist afterwards, in which case it would make more sense to not split, but instead push the insider to the outside.

`AllocateEmptySpace()` Recalculate remaining allocations. Identify empty spaces. For each empty space, check if there is any relevant task that can be allocated by priority of: Highest priority intersecting insufficient InclusionZone, highest priority intersecting InclusionZone with CanFill.

`CleanUpStates()` If a Per has remaining > 0, mark all of its CalObjs as Insufficient. If there are still collisions, mark them as Conflict. If there are any CalObjs that cross a zone boundary by more than MinDur, split it. Make sure states are correct: If a CalObj marked Unscheduled is within a proper InclusionZone, mark it correctly. If any CalObj not marked Unscheduled is outside of a proper InclusionZone, mark it Unscheduled. Delete cancels. Merge unnecessary splits.

