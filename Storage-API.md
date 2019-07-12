The **Storage API** is currently only responsible for storing the list of rooms inside Blueboat. The Storage API stores data using a Key/Value so that more pieces of data can be stored in the future. Blueboat comes with a few Storage options.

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

### ClusterMemory
This is the storage option Gimkit uses in production. This option is similar to `MemoryStorage` but can be used across multiple NodeJS processes. To use this, you must use the steps to start a Blueboat server outlined in the [EventEmitterClusterPubsub](https://github.com/gimkit/blueboat/wiki/Pubsub-API#eventemitterclusterpubsub).