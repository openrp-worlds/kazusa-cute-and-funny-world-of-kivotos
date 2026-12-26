---
name: Border Bridge, Trinity Checkpoint
aliases:
  - the border bridge
  - Trinity checkpoint
summary: "Trinity's end of the great bridge over the border river: a barrier, a guard post and the stop where the cross-border bus waits to be checked."
known:
  trinity_school: knows
  gehenna_school: knows
parent: trinity_district
backdrop: long-bridge
place_id: border_bridge_trinity
entry_minutes: 13
connections:
  - to: border_bridge_gehenna
    ways:
      - by: walk
        minutes: 4
    note: Across the great bridge, checked at both ends.
  - to: trinity_riverside
    ways:
      - by: walk
        minutes: 8
  - to: borderland_amusement_park
    ways:
      - by: walk
        minutes: 6
    note: Along the river.
map:
  x: 1.578
  y: 2.75
---

# Border Bridge, Trinity Checkpoint

The north end of the great bridge over the river that divides
[[trinity_district|Trinity]] from [[gehenna_district|Gehenna]]: a barrier, a
guard post and a bus stop. The cross-border bus halts here every half hour while
it is checked, then again at the
[[border_bridge_gehenna|other end]], four minutes' walk away.

The border itself is the middle of the bridge. Neither school's forces may use
force across it ([[gehenna_trinity_rivalry]]), so both sides mostly watch each
other.
