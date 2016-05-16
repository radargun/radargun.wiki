## Short recap of RG 2.x:
* Isolation
 * Class-loader separation: requires service to stop all threads (that does not work well for default fork-join pool)
* Configuration:
 * Different plugins/services/configurations for each slave
 * Stages, plugins, reporters - all use schema
* API
 * Implementation hidden through Traits
 * Each plugin can provide several services (library/client/server)

## New stuff in RG 3.0
* Isolation
 * Slaves restart after each scenario 
 * + No thread/memory leaks
 * - Complicates debugging
* Configuration
 * Can specify VM arguments (incl. helpers for memory, JFR, compilation control...) and env vars
 * Introduced namespaces (core/cache/query/jpa/legacy...)
* Reporting
 * Percentiles + accumulated percentiles charts
 * Latencies and throughput over time (improved periodic stats)
* Tests
 * New stress-tests don't apply backpressure from the app
 * Old stress-tests moved to legacy namespace
 * many other tests (streams, continuous queries, listeners...)

```xml
<setup plugin="infinispan82">
   <vm-args unlock-diagnostic-vm-options="true">
      <class-loading trace-class-loading="true"/>
      <custom-arguments>
         <custom arg="-Xfoo=bar"/>
      </custom-arguments>
      <flight-recorder enabled="true" filename="foo.jfr" settings="profile" />
      <gc print-gc="true" print-gc-details="true" print-gc-timestamps="false"/>
      <jit preserve-frame-pointer="true" print-compilation="true" freq-inline-size="450" />
      <memory min="1G" max="4G" />
      <properties>
         <property name="foo" value="bar"/>
      </properties>
   </vm-args>
   <embedded xmlns="urn:radargun:plugins:infinispan82:3.0" file="dist-sync.xml"/>
</setup>
```

![Percentiles chart example](https://raw.githubusercontent.com/wiki/radargun/radargun/images/percentiles_example.png)
## How did old stress-tests work
* Set fixed number of threads
* Issue requests as soon as the previous has ended
* Issue i-th request if _current_time >= (start_time + i * period)_
* Use one warmup stage and then reported stage
 * or more reported stages with increasing load
* Check if we issued _(total_threads * (end_time - start_time) / period))_ requests
 * No hiccup detection

## New stress-tests
* Scheduler of operations adds X operations every Y ms
 * Operations not executed are ignored
* Setup (ramp-up) phase and test (steady-state) phase
* Set number of waiting threads - buffer
 * All threads wait in scheduler for next operation
 * When there are not at least X waiting threads, add another thred
* During test phase threads are not added
 * When there is no waiting thread, the benchmark fails

```xml
<rg:scenario xmlns:rg="urn:radargun:benchmark:3.0"
                xmlns="urn:radargun:stages:core:3.0"
                xmlns:cache="urn:radargun:stages:cache:3.0">
   <cache:basic-operations-test-setup test-name="stress-test" num-entries="10000">
      <cache:get interval="2" invocations="3"/>
      <cache:put interval="10" invocations="3"/>
   </cache:basic-operations-test-setup>
   <test test-name="stress-test" duration="${test.duration:1m}" />
</rg:scenario>
```

### In practice
* Works quite well when request latency ~ jitter
 * Infinispan can execute thousands of reqs/s while pauses can be in seconds
 * For each ongoing request we need its own thread => we need too many threads
 * Infinispan must be able to handle ~unlimited concurrent requests => there should be a test for that
* Async API would be more suitable for this
 * but not just push the load over to async pool
* There are ~ 2 - 3% requests not executed
 * no test thread scheduled in given quantum?
 * pushing non-scheduled operations for later is not correct either

ATM, we can't use new stress tests for Infinispan.