Clients sends information to server, and server also sends information back to clients. Here it's described how this interaction looks like and what kind of information can be exchanged between server and the different clients, using JSON as format.

# Input (Client --> Server)
These are the keys that server expects to receive, and the additional information that needs to be provided with it.

| Message type (`"type"`) | Description | Fields |
|:--------------|:-------------|:--------|
| `register` | Client wants to join the server | `clientName: String` |
| `registerRPi` | RaspberryPi joins the server | — |
| `moveDSK` | Player from Desktop moves his paddle | `direction: "up" \| "down"` |
| `moveAPP` | Player from Mobile App sends his paddle position | `y: float` |
| `exit` | Client exits the application and server | — |
| `requestConfiguration` | Client asks to receive the configuration stored in server | — |

**Example JSON:**

```json
{
    "type": "clientRegistry",
    "clientName": "Albert"
}
```

# Input (Server --> Client)
These are the keys that server will send to clients, with the additional information that needs to be provided.

| Message type (`"type"`) | Description | Fields |
|:--------------|:-------------|:--------|
| `acceptRegister` | Server confirms to client that has been correctly registered | — |
| `denyRegister` | Server doesn't allow client to register for a certain reason | `reason: String` |
| `startGame` | Server has created a game with 2 players and will start sending game info | `player1: String`, `player2: String` |
| `startCountdown` | Server notifies players that it will start a countdown before starting the match | — |
| `remainingCountdown` | Server sends the remaining ticks of the coundown | `remainingCountdown: int` |
| `endCountdown` | Game will start | — |
| `gameState` (*)| Server sends the current game situation to players (positions, score, etc.) | See details below |
| `gameOutcome` | Who won and lost the game | `winner: String`, `loser: String` |
| `cancelledGame` | Some player disconnected and game is cancelled | — |
| `configuration` | Server sends the asked configuration to the player | `configMessage: String` |

### gameState (*)

**Fields:**

| Field | Type | Description |
|:------|:-----|:-------------|
| `ball` | `{ "x": float, "y": float }` | Current position of the ball in ratio |
| `paddles` | `{ "player1": { "y": float }, "player2": { "y": float } }` | Current paddle positions in ratio |
| `score` | `{ "player1": int, "player2": int }` | Current score |
| `timestamp` | `String` | Timestamp of message|

**Example JSON:**
```json
{
  "type": "gameState",
  "ball": { "x": 0.50, "y": 0.82 },
  "paddles": {
    "p1": { "y": 0.30 },
    "p2": { "y": 0.66 }
  },
  "score": { "p1": 3, "p2": 1 },
  "timestamp": "2025-11-07T21:23:02.123Z"
}
