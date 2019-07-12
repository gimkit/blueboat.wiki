Blueboat allows you to use a variety of PubSub options to transfer messages between processes or machines. For Gimkit, we found that none of Blueboat's PubSub options that require an internet connection worked well with anything more than 2,000 concurrent players. Because of this, we use the `EventEmitterClusterPubsub` and route clients to the correct server by using the first two digits of the game codes in Gimkit.

## EventEmitterPubSub
This PubSub option can only be used on a single machine, on a single NodeJS process. This is what you will want to use to quickly get started with Blueboat. It isn't recommended for production unless you are only running your game server on a single computer & process.

**Example**
```typescript
import { Server, EventEmitterPubSub } from 'blueboat'

const server = new Server({
  ...otherOptions
  pubsub: EventEmiiterPubSub(),
})
```
