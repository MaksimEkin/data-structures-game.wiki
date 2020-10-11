The Game Board API works hand in hand with data structures in the backend. The first of these to be implemented is the AVL tree.  See code [here](https://github.com/MaksimEkin/data-structures-game/tree/develop/game_board/avl).

## AVL Overview

The implementation of the AVL feature-set for the Data Structures Game is split between two classes in the backend -- the AVL class and a Handler class. The AVL class simply contains the structure expected from an AVL tree. Inserting, deleting, and rebalancing nodes is all done by AVL. The Handler class takes care of higher level house keeping tasks like tree generation (both from scratch and from deserializing an adjacency list). The Game Board API communicates with the data structure using the following functions. 

### Create a new AVL tree
```python
def avlNew(height, point_cap, debug=False):
	""" create new avl tree of height with max point value of point_cap """
```