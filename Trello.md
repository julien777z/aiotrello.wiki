# aiotrello.Trello
Top-level structure which runs our application

## Quick Set-up
``trello = Trello(key="123", token="abc123")``

## Notes
* If trello.synced is False, most, if not all, attributes will be empty/None
  * If this is the case, either call sync(), or use any other await method
* All constructor parameters are optional; however, TrelloUnauthorized may be raised if you use a method when not authorized

## Constructor
Note: all constructor arguments must be passed as kwargs.

| Name | Description | Required |
| ------ | ------ | ------ |
| key | Key for the Trello application | False |
| token | Token for the Trello application | False |
| loop | asyncio loop for Http requests | False |
| session | aiohttp.ClientSession used for requests | False |

## Properties
| Name | Description | Type |
| ------ | ------ | ------ |
| synced | Whether the client is considered "up-to-date" | Boolean |
| boards | All boards the client is in | List<Board> |

## Methods
| Name | Description | Return |
| ------ | ------ | ------ |
| _coroutine_ sync() | Sync the client with boards and lists | None |
| _coroutine_ get_board(lambda or board) | Get a Board by lambda function, board URL, or board ID | Board |
| _coroutine_ get_boards() | Gets all boards | List<Board> |
| _coroutine_ create_board(name, **kwargs) | Creates a board with kwargs from the trello API docs | Board |

