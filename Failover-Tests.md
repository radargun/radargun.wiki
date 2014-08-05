This page should describe the operations executed using BackgroundOperationsManager, started|stopped using BackgroundStressors(Start|Stop)Stage, and checked using BackgroundStressorsCheckStage. Other stages used during failover testing such as Service(Start|Stop) stage or WaitForTopologyTopology(Event|Settle)Stage won't be described, these are more or less trivial, refer to their documentation.

## Legacy and LogValues

Initially we have used tactics known now as Legacy: we spawn several threads issuing a put/get operation every 100 ms (check property delayBetweenRequests scoped into GeneralConfiguration) - those threads are not terminated after the end of the stage but kept working on the background. There are another threads to retrieve and record statistics. In order to check whether the cache has all entries, we have used CheckCacheDataStage. 

This approach works for checking the lag of response times, see how the throughput drops when one node crashes etc. That makes use of this 'legacy logic ' valid for cases, where we want to check the performance during failover.

However, it's not a good functional test: the stressors mindlessly overwrite all the entries (not firing any alarm if the entry is lost) and by the time CheckCacheDataStage runs, the entry can be already loaded again. Even if those checks were in place, only really missing entries would be detected; but there's much more that can go wrong: not applied writes, double writes, inconsistencies and so on.

That's why 'log values logic' was devised. This is activated by setting property log-logic-enabled to true. It is similar to legacy logic in some ways: we start some threads and let them run on the background. Then we run another stages, restarting the nodes and whatever we like, but every while we insert the BackgroundStressorsCheckStage: this has very low overhead, it just checks whether some error was detected and fails the benchmark if it was.

It's important to note that the implementation of log checkers was developed and tested only on Infinispan. There can be subtle oddities for example in the transactions behaviour (ACID? LOL!) that were already fixed but there could be false positives for other caches/grids.

The principle of log logic is quite simple: we don't use opaque fixed-size values as in legacy mode (where performance is the top priority) but the values are append-only lists. There are two types of threads: stressor threads, which have deterministic sequence of accessing the entries, and during each operation append operationId to the value (reading the value first, appending operationId locally and writing the entry again). Then there are checker threads, which know the sequence of stressors and follow them, checking that each operation was correctly appended.

By default there are 10 stressor threads on each node. The checkers on one node have to check **all stressors from all nodes** in order to guarantee that each node has correct view of the data. However, we don't keep a checker for any stressor on each node: instead, just the expected state of those stressors are kept and we have a pool of checkers which check those stressors.

The checkers must know what was the last operation of any stressor (otherwise, if the checker was faster, it would report missing operations because the stressor did not managed to execute it so far). All communication happens through cache: the stressor regularly writes its last operationId and seed for the deterministic sequence under a special key. This entry is also read by the stressor after the node where the stressor resides is restarted, so that it know where to begin from. The checker store its state in the cache in similar way.

## Private log logic

## Shared log logic

## Transactions