
== ''' Frontend documentation '''== 
The frontend framework is React. https://reactjs.org/docs/getting-started.html

=== ''' React Components '''=== 
----
==== 1. App.js ==== 
===== 1.1 Home.js Component =====  
*create_game(''board'':dict) 
** Returns:  ''game_id'': str
Where ''game_id'' is of the same form as in [[Database#12_Update_A_Game |1.2 Update A Game]],

and ''board'' is of the form:
```python

  
```

===== 1.2 GameBoard.js Component =====  
* update_game(''game_id'' : str, board:dict)
** Returns ''success'': Boolean
Where ''board'' is of the same form as in [[Database#11_Create_A_Game |1.1 Create A Game]], 

and ''game_id'' is of the form:
```python
"60afce36-085a-11eb-b6ab-acde48001122"
```
===== 1.3 Modal Components =====  
* GameInfo.js
