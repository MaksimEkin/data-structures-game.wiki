# The Data Structures Game Wiki

The Data Structures Game is a competitive online game. The goal of this game is to help reinforce data structures concepts to students. Players will be able to take turns and test their data structures prowess as they try to free the golden node. Correctly maneuvering your way through the AVL tree will reward you with points. Test yourself against your friends, both in the lobby and on the leaderboards!


## General
- [Python version](https://github.com/MaksimEkin/data-structures-game/blob/develop/runtime.txt)
- [Heroku resources](https://github.com/MaksimEkin/data-structures-game/blob/develop/Procfile)
- [Python dependencies](https://github.com/MaksimEkin/data-structures-game/blob/develop/requirements.txt)
- [React dependencies](https://github.com/MaksimEkin/data-structures-game/blob/develop/package.json)


## Game Board
In The Data Structures Game a **game board** defines the state of a game. The game also provides a public [API](https://github.com/MaksimEkin/data-structures-game/wiki/Game-Board-API) for generating and manipulating game board instances.

#### Game Board Rules
- Game ends when the ```golden node``` is at the ```root``` or ```extracted```.
- [General Game Rules](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/rules.py#L4)
- [AVL Rules](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/rules.py#L17)

#### Game Board Settings
- [Difficulty levels](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L4)
- [Number of cards per player](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L5)
- [Cards given the data structure](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L11)
- [Possible card points given the game difficulty](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L20)
- [Height of the tree given the game difficulty](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L30)
- [Amount of points lost for invalid action given the game difficulty](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L40)
- [Actions (cards) types that gains point to the player](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L50)