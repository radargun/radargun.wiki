## Short recap of RG 2.x:
* Isolation
** Class-loader separation: requires service to stop all threads (that does not work well for default fork-join pool)
* Configuration:
** Different plugins/services/configurations for each slave
** Stages, plugins, reporters - all use schema
* API
** Implementation hidden through Traits
** Each plugin can provide several services (library/client/server)

## New stuff in RG 3.0
* Isolation
** Slaves restart after each scenario 
** + No thread/memory leaks
** - Complicates debugging
* Configuration
** Can specify VM arguments (incl. helpers for memory, JFR, compilation control...)
** Introduced namespaces (core/cache/query/jpa/legacy...)
* Reporting
** Percentiles + accumulated percentiles charts
* Tests
** New stress-tests don't apply backpressure from the app
** Old stress-tests moved to legacy namespace

## How did old stress-tests work
* Set fixed number of threads
* Issue requests as soon as the previous has ended
* Issue i-th request on time _(start_time + i * period)_
* Use one warmup stage and then reported stage
** or more reported stages with increasing load
* Check if we issued _(total_threads * (end_time - start_time) / period))_ requests
** No hiccup detection

## New stress-tests
* Scheduler of operations adds X operations every Y ms
** Operation not executed are ignored