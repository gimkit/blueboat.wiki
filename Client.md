A client only has a few properties. You can access a client within `this.clients` in a room.

### id
Unique client ID. Can remain the same between sessions if using the same browser and device.

---

### sessionId
Unique session ID. Changes with every new game session.

---

### send
Sends the client a direct message

**Example**
```typescript
client.send("MESSAGE", "Hi there!")
```

---

### removeFromRoom
Kicks a player from the room

**Example**
```typescript
client.removeFromRoom()
```
