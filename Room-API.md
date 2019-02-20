## Defining New Room
To define a new Room, import Room from Blueboat and extend it

**Example**
```typescript
import {Room} from 'blueboat'

class GameRoom extends Room {
  public onCreate() {}
  public onJoin() {}
}
```

# Methods 

## onCreate

Called when a room is created and the first client is joined. The join options from the game owner (first client) are passed in. This is the place to set your initial state.

```typescript
public onCreate(options) {
  console.log('Room created!')
  this.setState({ players: {} })
}
```

## canClientJoin
Called when a client attempts to join a room. If returned true, the client will be allowed to join. If false, the client will not be allowed to join

**Example (only allow 15 total players)**
```typescript
public canClientJoin(client: SimpleClient, options?: any) {
  return this.clients.length <= 15
}
```

By default, all clients that request to join will be allowed to.