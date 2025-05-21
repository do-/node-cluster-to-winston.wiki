[`enableCluster`](https://github.com/do-/node-cluster-to-winston/blob/main/index.js) is a function injected by `require ('cluster-to-winston')` into the 
 [`winson`'s 'Logger'](https://github.com/winstonjs/winston/blob/master/lib/winston/logger.js) prototype so it's available as `logger.enableCluster ()` method:

```js
const winston = require ('winston')
require ('cluster-to-winston') // no typo here

const logger = winston.createLogger ({
  transports:       //... for the primary process: e. g. DailyRotateFile
  format:           //... for both primary and workers
})
  .enableCluster ({ // all the necessary setup is done here
  //  key          : 'WorkerProcessLogMessage',   // change this in case of collision
  //  listenerName : 'onWorkerProcessLogMessage', // same, for a `Logger` property
  //  listen       : true,                        // set `false` to install listeners manually
  })
```
In a [worker process](https://nodejs.org/docs/latest/api/cluster.html#clusterisworker), it replaces all `transports` with a single newly created [WorkerTransport](https://github.com/do-/node-cluster-to-winston/wiki/WorkerTransport).

In the [primary process](https://nodejs.org/docs/latest/api/cluster.html#clusterisprimary), 
* it leaves `transports` intact, but wraps the existing `format` with a [`PrimaryFormat`](https://github.com/do-/node-cluster-to-winston/wiki/PrimaryFormat) instance;
* defines the `[listenerName]` property as the routing ['message'](https://nodejs.org/docs/latest/api/cluster.html#event-message_1) listener function;
* unless `listen` is explicitly set to `false`, installs the message handler.