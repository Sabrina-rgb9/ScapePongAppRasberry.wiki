Clients sends information to server, and server also sends information back to clients. Here it's described how this interaction looks like and what kind of information can be exchanged between server and the different clients, using JSON as format.

# Input (Client --> Server)
These are the keys that server expects to receive, and the additional information that needs to be provided with it.

| Message type (`"type"`) | Description | Fields |
|:--------------|:-------------|:--------|
| `register` | Client wants to join the server | `clientName: String` |
| `move` | Player moves his paddle | `direction: "up" \| "down"` |
| `exit` | Client exits the application and server | — |

### JSON example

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
| `register` | Client wants to join the server | `clientName: String` |
| `move` | Player moves his paddle | `direction: "up" \| "down"` |
| `exit` | Client exits the application and server | — |

### JSON example

```json
{
    "type": "clientRegistry",
    "clientName": "Albert"
}
```
