[`WorkerTransport`](https://github.com/do-/node-cluster-to-winston/blob/main/lib/WorkerTransport.js) is a [custom transport](https://github.com/winstonjs/winston-transport) used internally by [`enableCluster`](https://github.com/do-/node-cluster-to-winston/wiki/enableCluster).

In each [worker processes](https://nodejs.org/docs/latest/api/cluster.html#clusterisworker), `enableCluster` replaces all the transports configured with a new instance of `WorkerTransport`.

As a result, the modified `logger.log ()` only [sends](https://nodejs.org/docs/latest/api/cluster.html#workersendmessage-sendhandle-options-callback) info objects to the primary process.

As IPC uses JSON serialization and the fully formatted  [`MESSAGE`](https://github.com/winstonjs/triple-beam/blob/6ce2be7e76149479695abaf5caf6c11e30cb21b8/index.js#L23) is contained in a [Symbol](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol) named property, it cannot be passed through in a regular way, so `WorkerTransport` makes its copy under the [`[key]`](https://github.com/do-/node-cluster-to-winston/wiki/ClusterWinstonOptions#key) name. 

In the primary process, the corresponding [format object](https://github.com/do-/node-cluster-to-winston/wiki/PrimaryFormat) uses this magic field to distinguish local _info objects_ from those that came from workers.