---
name: Hyakkiyako Station
summary: "Southeastern Line station with a temple-gate roof: D.U. every 15 minutes, the Loop Line to Wild Hunt and Millennium every 20, the hourly tunnel train north."
known:
  hyakkiyako_school: knows
parent: hyakkiyako_district
backdrop: train-station
place_id: hyakkiyako_station
entry_minutes: 5
connections:
  - to: wildhunt_station
    ways:
      - by: train
        minutes: 28
    note: "Loop Line, every 20 minutes. Times include the average wait."
  - to: millennium_station
    ways:
      - by: train
        minutes: 29
    note: "Loop Line, every 20 minutes. Times include the average wait."
  - to: ebisu_station
    ways:
      - by: train
        minutes: 45
    note: Hyakkiyako North Line, through the long tunnel, hourly. Times include the average wait.
  - to: hyakkiyako_temple_square
    ways:
      - by: walk
        minutes: 2
  - to: hyakkiyako_torii_beach
    ways:
      - by: walk
        minutes: 10
  - to: kadenokouji_estate
    ways:
      - by: walk
        minutes: 10
map:
  x: 3.5439
  y: 3.2477
---

# Hyakkiyako Station

A station dressed as a temple gate, with lanterns hung over the platforms and
tour guides waving flags at the exit, which leads out into
[[hyakkiyako_district|Hyakkiyako]]'s streets. Southeastern Line trains run to
D.U. Central every 15 minutes, and the [[loop_line|Loop Line]] runs west to
[[wildhunt_station|Wild Hunt]] and north to
[[millennium_station|Millennium]] every 20; once an hour the North
Line train leaves through the long tunnel for [[ebisu_station|Ebisu]].
