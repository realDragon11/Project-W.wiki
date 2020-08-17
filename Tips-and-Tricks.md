# Loops and Control
## While Loops
Create a new node:
```
title: WhileLoop
tags: 
---
<<if $condition>>
//insert function here
[[WhileLoop]]
<<endif>>
[[BackToWhereYouWere]]
===
```
As an example, perhaps you wanted to remove all the players past the first slot:
```
title: WhileLoop
tags: 
---
<<if getPlayerSize() > 1>>
<<removePlayer(getPlayerID(1))>>
[[WhileLoop]]
<<endif>>
[[ContinueNode]]
===
```
## Brains
Brains contain little to no text, simply serving to route you to the correct node.
Here is an example:
```
title: DayBrain
tags:
---
<<if chance(1)>>
[[LoneCow]]
<<endif>>
<<if chance(30)>>
[[NativeToll]]
<<endif>>
<<if chance(10)>>
[[Stream]]
<<endif>>
<<if chance(30)>>
[[Shop]]
<<endif>>
<<if chance(30)>>
[[Wolves]]
<<endif>>
<<if chance(20)>>
[[Outlaw]]
<<endif>>
<<if chance(30)>>
[[Shaman]]
<<endif>>
<<if chance(70)>>
Nothing interesting happens.
[[IncrementTime]]
<<endif>>
[[DayBrain]]
===
```