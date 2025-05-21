[`ClusterWinstonOptions`](https://github.com/do-/node-cluster-to-winston/blob/main/lib/ClusterWinstonOptions.js) is a helper object used internally by [`enableCluster`](https://github.com/do-/node-cluster-to-winston/wiki/enableCluster) for setting defaults and perform validation of options passed:

|Name|Type|Default|Description|
|-|-|-|-|
|<a name="key">`key`</a>|`string`|`'WorkerProcessLogMessage'`|each info object published by a [worker process](https://nodejs.org/docs/latest/api/cluster.html#clusterisworker) have this property set to the copy of the [`MESSAGE`](https://github.com/winstonjs/triple-beam/blob/6ce2be7e76149479695abaf5caf6c11e30cb21b8/index.js#L23) |
|`listenerName`|`string`|`'onWorkerProcessLogMessage'`|In the [primary process](https://nodejs.org/docs/latest/api/cluster.html#clusterisprimary), the Logger instance have this property set to the handler function logging each payload object with the [`key`] property set|
|`listen`|`boolean`|`true`|If `true`, `logger[listenerName]` is automatically set [on 'message'](https://nodejs.org/docs/latest/api/cluster.html#event-message_1) in the primary process|