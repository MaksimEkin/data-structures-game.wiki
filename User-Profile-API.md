User Profile API allows authentication of users and interaction with their accounts such as game board saving, sharing, and loading.

- See code [here](https://github.com/MaksimEkin/data-structures-game/tree/master/profile_page/api). **Can be tested with ```python manage.py test profile_page.api.tests_api``` from the root directory of the project.**
- Base Link: https://data-structures-game.herokuapp.com
- User Profile API Link: https://data-structures-game.herokuapp.com/profile_page/api
- **All of the ```POST``` API calls are in ```form-data``` format.**

Use **Base Link** for the api calls. For example, append https://data-structures-game.herokuapp.com with /profile_page/api. Parameters are enclosed with <type:name> in this documentation. For example ```user_id``` parameter is represented as ```<str: user_id>```.

<br>

- **API Call Limits:** No API call limits are present in the User Profile API.

- **If User Profile API calls fail for a reason, the response will be in the following format:**
```python
{'error': 'reason for error'}
```

<br>

## API Overview
List the available API calls.
```python
GET /profile_page/api
```

#### Response
```html
HTTP 200 OK
Allow: OPTIONS, GET
Content-Type: application/json
Vary: Accept

{
    "Create a new user": "/register",
    "Log-in": "/login",
    "Log-out": "/logout",
    "Get all profile": "/profile",
    "Save Game Board": "/save_board",
    "Delete Game Board": "/delete_board",
    "Share": "/share",
    "Saved Game Boards": "/saved_boards/<str:user_id>/<str:token>",
    "Load Game Board": "/load_board"
}
```
<br>
<br>

## Profile
Returns user's all the profile information.
```python
POST /profile_page/api/profile
```

#### ```POST``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```token```   | string | User's session authentication token.               |

#### Response
Upon successful API call user's profile information is provided.

```json
{
    "user_profile": {
        "user_name": "sample_user",
        "badges": [],
        "current_story_level": 1,
        "friends": [],
        "points": 0,
        "rank": "Baby Panda",
        "saved_games": [
            {
                "game_id": "7742a1cc-1fe9-11eb-b8a7-acde48001122",
                "difficulty": "Hard",
                "curr_data_structure": "AVL"
            }
        ]
    }
}
```
| Name                      	| Type   	| Description                                                 	|
|---------------------------	|--------	|-------------------------------------------------------------	|
| ```user_name```           	| string 	| User's profile name.                                        	|
| ```badges```              	| list   	| List of badges earned by the user.                          	|
| ```current_story_level``` 	| string 	| User's story gameplay level.                               	|
| ```friends```             	| list   	| List of user_id's that are added as a friend.                 |
| ```points```              	| int    	| User's total career points.                                 	|
| ```rank```                	| int    	| User's ranking among all players based on its ```points```. 	|
| ```saved_games```         	| list   	| List of saved games.                                        	|


#### Status Code
| Code      | Reason                                        |
|-----------|-----------------------------------------------|
| ```200``` | Profile information request was successful.   |
| ```400``` | Missing POST request fields.                  |
| ```401``` | Unauthorized. Wrong username and/or password. |

<br>
<br>

## Register
Create a new user account. Both passwords must match. Username should not start with ```bot```, and it should be greater than 3 characters.
```python
POST /profile_page/api/register
```

#### ```POST``` Parameters
| Name            | Type   | Description                                                                       |
|-----------------|--------|-----------------------------------------------------------------------------------|
| ```user_name``` | string | User's unique identifier. Same as ```user_id```. Usernames must not already exist. |
| ```password1``` | string | User's password.                                                                  |
| ```password2``` | string | Verifies user's password. Must match ```password1```.                             |
| ```email```     | string | User's e-mail. E-mail must not already exist.                                     |

#### Response
Upon successful registration, the response will include the authentication ```token``` of the user for the current session.

```json
{
    "status": "success",
    "token": "d7fc6f3a-1a2f-11eb-a4ed-acde48001122"
}
```

#### Status Code
| Code      | Reason                                                   |
|-----------|----------------------------------------------------------|
| ```200``` | Registration was successful.                             |
| ```400``` | Missing POST request fields, passwords do not match, password shorter than 5 characters, username shorter than 3 characters, or username starts with bot. |
| ```500``` | Existing e-mail or existing username.                    |

<br>
<br>

## Log-in
Creates a new session cookie for the user.
```python
POST /profile_page/api/login
```

#### ```POST``` Parameters
| Name           | Type   | Description                                        |
|----------------|--------|----------------------------------------------------|
| ```user_id```  | string | User's unique identifier. Same as ```user_name```. |
| ```password``` | string | User's password.                                   |


#### Response
Upon successful login, the response will include the authentication ```token``` of the user for the current session.

```json
{
    "status": "success",
    "token": "d7fc6f3a-1a2f-11eb-a4ed-acde48001122"
}
```

#### Status Code

| Code      | Reason                                        |
|-----------|-----------------------------------------------|
| ```200``` | Log-in was successful.                        |
| ```400``` | Missing POST request fields.                  |
| ```401``` | Unauthorized. Wrong username and/or password. |
| ```500``` | Failed to authenticate.                       |

<br>
<br>

## Log-out
Removes the session cookie of the user.
```python
POST /profile_page/api/logout
```

#### ```POST``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```token```   | string | User's session authentication token.               |


#### Response
Upon successful log-out user's token will be removed.

```json
{
    "status": "success"
}
```

#### Status Code

| Code      | Reason                                        |
|-----------|-----------------------------------------------|
| ```200``` | Log-out was successful.                        |
| ```400``` | Missing POST request fields.                  |
| ```401``` | Unauthorized. Wrong username and/or token. |
| ```500``` | Failed to log-out.                       |

<br>
<br>


## Delete
Removes the user account.
```python
POST /profile_page/api/delete
```

#### ```POST``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```token```   | string | User's session authentication token.               |


#### Response
Upon a successful delete request, the user's account will be removed from the database.

```json
{
    "status": "success"
}
```

#### Status Code

| Code      | Reason                                        |
|-----------|-----------------------------------------------|
| ```200``` | Account removal was successful.               |
| ```400``` | Missing POST request fields.                  |
| ```401``` | Unauthorized. Wrong username and/or token.    |
| ```500``` | Failed to remove user.                       |

<br>
<br>



## Save Board
Saves the active game board to the user's profile.
```python
POST /profile_page/api/save_board
```

#### ```POST``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```game_id``` | string | Unique identifier of the active game board.        |
| ```token```   | string | User's session authentication token.               |

#### Response
Upon successful save requests, a copy of the active game board will be saved to user's profile.

```json
{
    "status": "success"
}
```

#### Status Code

| Code      | Reason                                                                                            |
|-----------|---------------------------------------------------------------------------------------------------|
| ```200``` | Game board saved succesfully.                                                                     |
| ```400``` | Missing POST request fields.                                                                      |
| ```401``` | Unauthorized. Wrong username and/or token.                                                        |
| ```500``` | Failed to save the game. The game does not exist in the active game boards, or was already saved. |

<br>
<br>

## Delete Board
Saves the active game board to the user's profile.
```python
POST /profile_page/api/delete_board
```

#### ```POST``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```game_id``` | string | Unique identifier of the saved game board.         |
| ```token```   | string | User's session authentication token.               |


#### Response
Upon successful delete requests, the saved game board will be removed from the user's profile.

```json
{
    "status": "success"
}
```


#### Status Code
| Code      | Reason                                                          |
|-----------|-----------------------------------------------------------------|
| ```200``` | Game board deleted successfully.                                   |
| ```400``` | Missing POST request fields.                                    |
| ```401``` | Unauthorized. Wrong username and/or token.                      |
| ```500``` | Failed to delete the game. The game does not exist in the user's profile. |

<br>
<br>

## Share Board
Shares the saved game board with another user.
```python
POST /profile_page/api/share
```

#### ```POST``` Parameters
| Name                 | Type   | Description                                                                                      |
|----------------------|--------|--------------------------------------------------------------------------------------------------|
| ```source_user_id``` | string | User's unique identifier. Same as ```user_name```. This is the user who is initiating the share. |
| ```dest_user_id```   | string | User who is receiving the game.                                                                  |
| ```game_id```        | string | Unique identifier of the saved game board.                                                       |
| ```token```          | string | Source user's session authentication token.                                                      |

#### Response
Upon successful share requests, the saved game board of the source users will be copied to the destination user's profile.

```json
{
    "status": "success"
}
```

#### Status Code
| Code      | Reason                                                                                                                        |
|-----------|-------------------------------------------------------------------------------------------------------------------------------|
| ```200``` | Game board shared succesfully.                                                                                                |
| ```400``` | Missing POST request fields.                                                                                                  |
| ```401``` | Unauthorized. Wrong username and/or token of source user.                                                                     |
| ```500``` | Failed to share the game. Game does not exist in source user's profile or the destination user is not accepting game sharing. |

<br>
<br>

## Saved Boards
Returns information for the user's saved boards.
```python
GET /profile_page/api/saved_boards/<str:user_id>/<str:token>
```

#### ```GET``` Parameters
| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```token```   | string | User's session authentication token.               |


#### Response
```json
{
    "saved_games": [
        {
            "game_id": "49647664-1a34-11eb-a4ed-acde48001122",
            "difficulty": "Hard",
            "curr_data_structure": "AVL"
        },
        {
            "game_id": "74ba586a-1a34-11eb-a4ed-acde48001122",
            "difficulty": "Easy",
            "curr_data_structure": "AVL"
        }
    ]
}
```

#### Status Code

| Code      	| Reason                                             	|
|-----------	|----------------------------------------------------	|
| ```200``` 	| Saved game board list returned successfully.        	|
| ```400``` 	| Missing POST request fields.                       	|
| ```401``` 	| Unauthorized. Wrong username and/or token of the user. 	|

<br>
<br>

## Load Board
Loads the saved game back into the active games. After the game board loaded back into the active games, the front-end can continue interacting with the board using the [Game Board API](https://github.com/MaksimEkin/data-structures-game/wiki/Game-Board-API). Note that active game boards won't accept duplicate games; therefore, the saved game it is being loaded should not already be active.
```python
POST /profile_page/api/load_board
```

#### ```POST``` Parameters

| Name          | Type   | Description                                        |
|---------------|--------|----------------------------------------------------|
| ```user_id``` | string | User's unique identifier. Same as ```user_name```. |
| ```game_id``` | string | Unique identifier of the saved game board.         |
| ```token```   | string | User's session authentication token.               |

#### Response
Returns a game board. See [Response for Start Game](https://github.com/MaksimEkin/data-structures-game/wiki/Game-Board-API#response-2).


#### Status Code
| Code      	| Reason                                             	|
|-----------	|----------------------------------------------------	|
| ```200``` 	| Loaded the game board succesfully.                 	|
| ```400``` 	| Missing POST request fields.                       	|
| ```401``` 	| Unauthorized. Wrong username and/or token of user. 	|
| ```500``` 	| Game board already exist in active games.          	|