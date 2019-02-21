## state
Current state in the room.

## roomId
The rooms unique ID generated when created

## clients
List of clients connected and in the room. Read more on the client object [here.](https://github.com/gimkit/blueboat/wiki/Client-API)

## options
Custom options registered in `server.register()`

## metadata
Room metadata available to the client before it joins

## clock
Used for timing events since Node's setInterval and setTimeout are not accurate

**Example**
```typescript
this.clock.setInterval(() => console.log('Hi every 5 seconds!'), 5000)
```
```typescript
console.log('Hi! Wait 2 more seconds')
this.clock.setTimeout(() => console.log('Good job! Those 2 seconds are over!'), 2000)
```