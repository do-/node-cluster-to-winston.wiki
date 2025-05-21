[`ClusterWinstonOptions`](https://github.com/do-/node-cluster-to-winston/blob/main/lib/ClusterWinstonOptions.js) is a helper object used internally by `enableCluster` for setting defaults and perform validation of options passed:

|Name|Type|Default|Description|
|-|-|-|-|
|`key`|`string`|`'WorkerProcessLogMessage'`|...|
|`listen`|`boolean`|`true`|...|
|`listenerName`|`string`|`'onWorkerProcessLogMessage'`|...|