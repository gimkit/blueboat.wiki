The **Storage API** is currently only responsible for storing the list of rooms inside Blueboat. The Storage API stores data using a Key/Value so that more pieces of data can be stored in the future. Blueboat comes with a few Storage options. As a default, all storage options delete data after 3 hours.

## MemoryStorage 
This is the easiest storage option to use and get started with for development. This, however, cannot scale beyond multiple machines or processes. 

**Example**

```typescript
import { Server, MemoryStorage } from 'blueboat'

const server = new Server({
  ...otherOptions
  storage: MemoryStorage(),
})
```

## ClusterMemoryStorage
This is the storage option Gimkit uses in production. This option is similar to `MemoryStorage` but can be used across multiple NodeJS processes. To use this, you must use the steps to start a Blueboat server outlined in the [EventEmitterClusterPubsub](https://github.com/gimkit/blueboat/wiki/Pubsub-API#eventemitterclusterpubsub).

**Example**
```typescript
import * as express from "express"
import { Server, EventEmitterClusterPubsub, ClusterMemoryStorage } from 'blueboat'


const start = () => {
  const app = express()
  const server = {
    ...otherOptions,
    storage: ClusterMemoryStorage()
  }
  server.listen(3000)
}

EventEmitterClusterPubsub.ProcessStarter(start, 3) // second argument is the number of workers

```

## RedisStorage
This is the storage option if you need to share a list of rooms between multiple machines. It requires you pass in a Redis config.

**Example**
```typescript
import { Server, RedisStorage } from 'blueboat'

const redisOptions {
  host: 'localhost',
  port: 6379,
}

const server = new Server({
  ...otherOptions,
  storage: RedisStorage(redisOptions),
})
```

## Create Your Own Storage!
If none of these options work for you, you can create you own storage option for Blueboat! Here's an example of making a storage that uses just local NodeJS memory.


```typescript
import Storage from './Storage'

const store = {} as { [key: string]: any }

const get = (key: string) => store[key]
const set = (key: string, value: string) => store[key] = value
const remove = (key: string) => store[key] = null
const fetchKeys = () => Object.keys(store)

const ExampleStorage = () => {
  return new Storage(get, set, remove, fetchKeys)
}
```

Note that in the `set` function, an optional object is passed in as a third parameter. All of Blueboat's current storage offerings check this for a `noExpiration` key/value. To follow the same API, try to compensate for this as well. If true, the data should never go away, if false or null, the data should automatically expire in a time you set.