# aiotrello.structures.Board
Structure for a Trello board

## Uses
Either import it and use the static methods:
```py
from aiotrello.structures import Board
board = await Board.from_board("https://trello.com/b/abc123/boardname")
``` 
..or use it from aiotrello.Trello:
```py
board = await trello.get_board(lambda b: b.name == "My Board")
```

## Notes
* If board.synced is False, most, if not all, attributes will be empty/None
  * If this is the case, either call sync(), or use any other await method


## Properties
Note: you should consult the Trello API docs to get more information on these fields

| Name | Notes |
| ------ | ------ | 
| id | See API docs |
| name | See API docs |
| closed | See API docs |
| id_organization | See API docs |
| url | See API docs |
| short_url | See API docs |
| prefs | See API docs |
| label_names | See API docs |
| starred | See API docs |
| limits | See API docs |
| lists | list<List> |
| synced | Whether the board is considered "up-to-date" |

## Methods
| Name | Description | Return |
| ------ | ------ | ------ |
| _coroutine_ sync() | Sync the board with lists and attributes | None |
| _coroutine_ get_list(lambda) | Get a List by lambda function| List |
| _coroutine_ get_lists() | Gets all Lists | List<List> |
| _coroutine_ create_list(name, **kwargs) | Creates a List with kwargs from the trello API docs | List |
| _coroutine_ load_lists() | Loads Lists from Trello | None |
| _coroutine_ delete() | Deletes the Board | None |
| _coroutine_ get_field(field) | Gets a field from the Board | field? |
| _coroutine_ edit(**kwargs) | Edits the board with kwargs that Trello expects | None |

## Static methods
| Name | Description | Return |
| ------ | ------ | ------ |
| _coroutine_ from_board(Board resolvable, key=None, token=None, loop=None, trello_instance=None) | Returns a new Board from Trello with the Board URL, Board ID, or a Board object | Board |
| resolve_id(Board resolvable) | Returns the Board ID from a Board URL, Board ID, or Board object | str |