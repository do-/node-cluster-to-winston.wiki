`cluster-to-winston` is an extension to [`winston`](https://www.npmjs.com/package/winston) for sharing primary `Logger` instances among multiple worker processes in a [`cluster`](https://nodejs.org/docs/latest/api/cluster.html).

It can be considered as complete rewrite of the [`winston-cluster`](https://www.npmjs.com/package/winston-cluster) module with another API.

# Usage
```js
const winston = require ('winston')
require ('cluster-to-winston') // no typo here

const logger = winston.createLogger ({
  transports:       //... for primary process: e. g. DailyRotateFile
  format:           //... for both primary and workers
})
  .enableCluster ({ // all the necessary setup is done here
  //  key          : 'WorkerProcessLogMessage',   // change this in case of collision
  //  listenerName : 'onWorkerProcessLogMessage', // same, for a `Logger` property
  //  listen       : true,                        // set `false` to install listeners manually
  })
```
# Description

Calling `require ('cluster-to-winston')` augments the previously loaded [`Logger`](https://github.com/winstonjs/winston/blob/master/lib/winston/logger.js) class with a new method: `.enableCluster ()`.