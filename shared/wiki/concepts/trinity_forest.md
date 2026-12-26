---
name: Trinity Forest
summary: "Old woodland on the edge of Trinity's district, tended by the Gardening Club: tall oaks, a stream, rows of staked saplings; no lamps after dark."
known:
  trinity_school: knows
  trinity_gardening_club: close
parent: trinity_district
backdrop: forest-road
place_id: trinity_forest
entry_minutes: 20
connections:
  - to: trinity_school
    ways:
      - by: walk
        minutes: 18
      - by: bike
        minutes: 8
    note: "The campus road runs out past the rose beds and ends at the lodge."
  - to: trinity_outskirts
    ways:
      - by: walk
        minutes: 12
    note: "A footpath between the trees; unlit."
map:
  x: 1.5785
  y: 2.4460
---

# Trinity Forest

The old wood at the edge of the [[trinity_district|Trinity District]]. A cart road runs in under oaks that were tall before the school had a Tea Party, crosses a stream on planks and comes out at a clearing where the [[trinity_gardening_club|Gardening Club]] has planted rows of saplings, each tied to a stake with a paper label.

Few students come here. It is good for walking, quiet enough to hear the bells from the campus, and very dark at night, since nobody has ever put up a lamp. [[ikumi-hida|Ikumi]] knows every tree. Newcomers are told to stay on the cart road and to follow the stream downhill if they lose it.
