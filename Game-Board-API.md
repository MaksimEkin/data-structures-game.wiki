Game Board API allows creation and interaction with boards for The Data Structures Game. The game board in The Data Structures Game defines the state of a game. 

- See code [here](https://github.com/MaksimEkin/data-structures-game/tree/master/game_board/api). **Can be tested with ```python manage.py test game_board.api.tests_api``` from the root directory of the project**
- Base Link: https://data-structures-game.herokuapp.com
- Game Board API Link: https://data-structures-game.herokuapp.com/game_board/api

Use **Base Link** for the api calls. For example, append ```https://data-structures-game.herokuapp.com``` with  ```/game_board/api```. Parameters are enclosed with ```<type:name>``` in this documentation. For example ```player_ids``` parameter is represented as ```<str:player_ids>```. 


**API Call Limits:**
| Type         |  Start Game      |
|--------------|------------------|
| User         | 10,000 per minute     |
| Anonymous    | 1,000 per hour  |


**Supplementary Gameplay Information:**
- See [game config](https://github.com/MaksimEkin/data-structures-game/blob/c8368f07f73bef322ef507c4bfbc039c2954712a/game_board/config.py#L50) for the actions (cards) that give points.  
- Game ends when ```board['graph']['gold_node'] == board['graph']['root_node']```, i.e. when the golden node is at the root (for tree). For other data structures, it will be different (if the ```board``` is the variable obtained from the API call for the game board state). **Board is deleted when the game ends** but the final sate of the game board is returned before it gets deleted. 


## API Overview
List the available API calls.
```python
GET /game_board/api
```

#### Response
```html
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

{
    "Start Game": "/start_game/<str:difficulty>/<str:player_ids>/<str:data_structures>",
    "Game Board": "/board/<str:id>",
    "Re-balance Tree": "/rebalance/<str:game_id>/<str:user_id>/<str:token>",
    "Action": "/action/<str:card>/<str:game_id>/<str:user_id>/<str:token>"
}
```

## Start a Game
Create a new data structure game.

```python
GET /game_board/api/start_game/<str:difficulty>/<str:player_ids>/<str:data_structures>
```

#### Parameters

|          Name         	|  Type  	|                                                Description                                               	|
|:---------------------:	|:------:	|:--------------------------------------------------------------------------------------------------------:	|
| ```difficulty```      	| string 	| Difficulty level of the game. See [game config](https://github.com/MaksimEkin/data-structures-game/blob/develop/game_board/config.py) for options.                                         	|
| ```player_ids```      	| string 	| Player IDs that will be playing the game. Use comma (,) to separate each player if more than one player. 	|
| ```data_structures``` 	| string 	| What data structure should the game use. Use comma (,) to separate each data structure if more than one. See [game config](https://github.com/MaksimEkin/data-structures-game/blob/develop/game_board/config.py) for options. 	|


#### Response
Returns string ```game_id```, ID of the game that is a **unique identifier**. ```game_id``` in the below response is an example ID. It will be different for each game. 
```html
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

{
    "game_id": "f3ec8628-0b6e-11eb-a40f-fa794f32c380"
}
```

#### Example Call
Start an ```Easy``` game with two player IDS ```Maksim,Nick``` that will use an ```AVL``` data structure. 
```
https://data-structures-game.herokuapp.com/game_board/api/start_game/Easy/Maksim,Nick/AVL
```

## View the Game Board
Get the state of the game.

```python
GET /game_board/api/board/<str:game_id>
```

#### Parameters
|      Name     	|  Type  	|      Description      	|
|:-------------:	|:------:	|:---------------------:	|
| ```game_id``` 	| string 	| ID of the game board. 	|

#### Response
Returns a JSON game board. It will only be present if the game is active.

```json
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

{
    "game_id": "f3ec8628-0b6e-11eb-a40f-fa794f32c380",
    "graph": {
        "adjacency_list": {
            "node2": [
                "node1",
                "node0"
            ],
            "node1": [
                "node4"
            ],
            "node4": [],
            "node0": []
        },
        "node_points": {
            "node4": 17,
            "node1": 3,
            "node0": 23,
            "node2": 21
        },
        "gold_node": "node0",
        "root_node": "node2",
        "balanced": true
    },
    "player_ids": [
        "Maksim",
        "Nick"
    ],
    "player_names": [
        ""
    ],
    "player_points": {
        "Maksim": 0,
        "Nick": 0
    },
    "turn": "Nick",
    "cards": {
        "Maksim": [
            "Insert 18",
            "Insert 23",
            "Insert 17"
        ],
        "Nick": [
            "Insert 1",
            "Delete node4",
            "Insert 7"
        ]
    },
    "difficulty": "Easy",
    "num_players": 2,
    "online": false,
    "curr_data_structure": "AVL",
    "time_created": "11/10/2020 03:07:53",
    "end_game": false,
    "profile_load": false
}
```

| Name                       |  Type  | Description                                                                                                       |
|----------------------------|:------:|-------------------------------------------------------------------------------------------------------------------|
| ```game_id```              | string | Unique identifier of the board                                                                                |
| ```graph```                |  dict  | Current state of the data structure                                                                               |
| ```graph.adjacency_list``` |  dict  | Adjacency list defining the nodes and edges of the data structure                                                 |
| ```graph.node_points```    |  dict  | Each node is a key and each value is the node's point value                                                       |
| ```graph.gold_node```      | string | Defines which node is the golden node                                                                             |
| ```graph.root_node```      | string | Defines which node is root node currently                                                                         |
| ```graph.balanced```       |  bool  | Flag to indicate if the data structure is balanced                                                                |
| ```player_ids```           |  list  | List of unique player IDs that are in the board                                                                   |
| ```player_names```         |  list  | List of user names corresponding to each player ID **to be implemented**                                          |
| ```player_points```        |  dict  | Each key is a player ID, and each value is the player's current total gained point                                    |
| ```turn```                 | string | Defines whose turn is it to play the game                                                                         |
| ```cards```                |  dict  | Each key is a player ID, and its value is a list of cards that the player currently have                              |
| ```difficulty```           | string | Difficulty level of the game                                                                                      |
| ```num_players```          |   int  | Number of players in the game                                                                                     |
| ```online```               |  bool  | Flag to indicate if it is an online multiplayer game or offline game                                              |
| ```curr_data_structure```  | string | What data structure is being played currently                                                                     |
| ```time_created```         | string | Time the game board was created                                                                                   |
| ```end_game```             |  bool  | Flag to indicate if the game ended. If the game ended, it will not be able to retrieve from the database anymore |
| ```profile_load```             |  bool  | Flag to indicate if the gameboard is being loaded from the profile. If it is, then the point scores will not be added to career points when the user is authenticated. |

#### Example Call
Get the game board for the game ```f3ec8628-0b6e-11eb-a40f-fa794f32c380```.
```
https://data-structures-game.herokuapp.com/game_board/api/board/f3ec8628-0b6e-11eb-a40f-fa794f32c380
```

## Balance the Tree
If the board is currently using the AVL tree as the data structure, and the tree is not balanced this API call can be used to balance it. This call accepts a ```POST``` request for ```adjacency_list``` of balance attempt. If the balance attempt is not correct points are deducted from the player. The resulting game board will increment ```turn``` to the next player.  

**!!New:** If the user is logged in, if logged in user has positive points, and if the game ends user's career points are incremented by the log of the earned points. If the authenticated user wins, these points are doubled. If the user is not authenticated for ```user_id``` and ```token``` parameters pass one of the following: ```-1```, ```'-1'```, or ```''```.

```python
POST /game_board/api/rebalance/<str:game_id>/<str:user_id>/<str:token>
```

#### Parameters
|      Name     	|  Type  	|      Description      	|
|:-------------:	|:------:	|:---------------------:	|
| ```game_id``` 	| string 	| ID of the game board. 	|
| ```user_id ``` 	| string 	| Username if user is authenticated, pass '-1' otherwise. 	|
| ```token ``` 	| string 	| Authentication token if the user is authenticated, pass '-1' otherwise. 	|

#### Response
Returns a game board. See [Response for Start Game](https://github.com/MaksimEkin/data-structures-game/wiki/Game-Board-API#response-2). The returned JSON board will have a balanced tree. Points are deducted from the player if the player whose turn is defined by the ```turn``` field in-game board JSON balances the tree incorrectly. 

#### POST Adjacency List
POST the resulting adjacency list of the player's attempted balance tree. **This POST request expects ```content-type``` to be ```application/json```.**

- **Example Post Data:** 
```python
{'adjacency_list':{'node2':['node0'],'node0':['node5','node3'],'node5':[],'node3':[]}}
```

- **Example Python Code:**
```python
import requests
import json

game_id = 'f3ec8628-0b6e-11eb-a40f-fa794f32c380'
url = 'https://data-structures-game.herokuapp.com/game_board/api/rebalance/' + game_id + '/-1/-1'
balance_attempt = {'adjacency_list':{'node2':['node0'],'node0':['node5','node3'],'node5':[],'node3':[]}}

headers = {'content-type': 'application/json'}
game_board = requests.post(url, data=json.dumps(balance_attempt), headers=headers)
```
## Let AI Choose a Card
Let an AI choose a valid card to perform on the data structure. The card will be picked on the part of the player whose turn to play is defined by ```turn``` field in the game board JSON.

**!!New:** If the user is logged in, if logged in user has positive points, and if the game ends user's career points are incremented by the log of the earned points. If the authenticated user wins, these points are doubled. If the user is not authenticated for ```user_id``` and ```token``` parameters pass one of the following: ```-1```, ```'-1'```, or ```''```.

```python
GET /game_board/api/ai_pick/<str:game_id>/<str:user_id>/<str:token>
```

#### Parameters


|      Name     |  Type  |                                                                                      Description                                                                                      |
|:-------------:|:------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| ```game_id``` | string | ID of the game board.         
| ```user_id ``` 	| string 	| Username if user is authenticated, pass '-1' otherwise. 	|
| ```token ``` 	| string 	| Authentication token if the user is authenticated, pass '-1' otherwise. 	|                             

#### Response
Returns a string that contains a valid move for the current data structure. The AI does not play the card on the behalf of the user, it simply chooses a card to play. 

#### Example Call
The player identified by the ```turn``` field on the game board ```f3ec8628-0b6e-11eb-a40f-fa794f32c380``` is a BOT and we want them to choose the card.
```
https://data-structures-game.herokuapp.com/game_board/api/ai_pick/f3ec8628-0b6e-11eb-a40f-fa794f32c380/-1/-1
```

## Play a Card
Perform an action on the current data structure. Action is performed by the player whose turn is to play defined by ```turn``` field in the game board JSON.

**!!New:** If the user is logged in, if logged in user has positive points, and if the game ends user's career points are incremented by the log of the earned points. If the authenticated user wins, these points are doubled. If the user is not authenticated for ```user_id``` and ```token``` parameters pass one of the following: ```-1```, ```'-1'```, or ```''```.

```python
GET /game_board/api/action/<str:card>/<str:game_id>/<str:user_id>/<str:token>
```

#### Parameters


|      Name     |  Type  |                                                                                      Description                                                                                      |
|:-------------:|:------:|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|   ```card```  | string | Card (action) that is being played. The player who is playing now (```turn```) must have this card that is being played. In addition, if the data structure is AVL it has to be balanced. |
| ```game_id``` | string | ID of the game board.  
| ```user_id ``` 	| string 	| Username if user is authenticated, pass '-1' otherwise. 	|
| ```token ``` 	| string 	| Authentication token if the user is authenticated, pass '-1' otherwise. 	|                                    

#### Response
Returns a game board. See [Response for Start Game](https://github.com/MaksimEkin/data-structures-game/wiki/Game-Board-API#response-2). The returned board will have a new card as a replacement to the played card for the player who performed the action. The game board will have the updated tree with the action that is performed by ```card```. ```turn``` will be updated to the next player. If AVL is being played, the tree might become unbalanced after the action. 

#### Example Call
Note that ```%20``` added for URL encoding of the space character. The card being played is ```Insert 1``` by the player identified by the ```turn``` field on the game board ```f3ec8628-0b6e-11eb-a40f-fa794f32c380```.
```
https://data-structures-game.herokuapp.com/game_board/api/action/Insert%201/f3ec8628-0b6e-11eb-a40f-fa794f32c380/-1/-1
```