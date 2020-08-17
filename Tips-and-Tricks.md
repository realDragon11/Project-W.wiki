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