## 1. Install
[Download](https://github.com/radargun/radargun/archives/master) RadarGun-1.0.0-FINAL.zip and then install it as follows:

    $ unzip RadarGun-1.0.0-FINAL.zip
    $ cd RadarGun-1.0.0-FINAL

## 2. Edit your configuration.
This is in the ``conf/benchmark.xml`` config file.
```xml
    <bench-config>
      <master bindAddress="${127.0.0.1:master.address}" port="${2103:master.port}"/>
      <benchmark initSize="2" maxSize="${4:slaves}" increment="1">
        <DestroyWrapper runOnAllSlaves="true"/>
        <StartCluster staggerSlaveStartup="true" delayAfterFirstSlaveStarts="5000" delayBetweenStartingSlaves = "500"/>
        <ClusterValidation partialReplication="false"/>
        <Warmup operationCount="1000"/>
        <!--
            This will average to 10000 requests per thread, although a work-stealing pattern is used so some threads may
            do more work than others.
          -->
        <WebSessionBenchmark numberOfRequests="2500" opsCountStatusLog="500" numOfThreads="2"/>
        <CsvReportGeneration/>
     </benchmark>
     <products>
        <jbosscache3>
          <config name="mvcc/mvcc-repl-sync.xml"/>
        </jbosscache3>
        <infinispan4>
          <config name="repl-sync.xml"/>
          <config name="dist-sync.xml"/>
          <config name="dist-sync-l1.xml"/>
        </infinispan4>
     </products>
     <reports>
       <report name="Replicated">
         <item product="infinispan4" config="repl-sync.xml"/>
         <item product="jbosscache3" config="*"/>
       </report>
       <report name="Distributed">
         <item product="infinispan4" config="dist-*"/>
       </report>
       <report name="All" includeAll="true"/>
     </reports>
    </bench-config>
```

Some notes about the configuration file:

* the ``master`` element defines where the master process listens for connections from slaves. The master process is the one that coordinates multiple slaves for running a distributed benchmark.
* the ``benchmark`` element configure what stages made out the benchmark. The master coordinates all the slaves, so that each stage starts on all slaves at the same time. The attributes ``initSize``, ``maxSize`` and ``increment`` defines the rage of slaves the benchmark will be run on.   
* next element, ``products`` specify which product/configs are benchmarked. For each such (product,config) combo, the benchmark (described by ``benchmark`` element) is run.
* last section configures what reports are generated. More on this later, after we run the benchmark.

## 3. start the master node

    ./bin/master.sh 
    === Cache Benchmark Framework: master.sh ===
    This script is used to launch the master process, which coordinates tests run 
    on slaves.
    Master's PID is 37133 running on spark.local

Check that master is successfully started:

    ./bin/master.sh -status
    Master is running, pid is 37037.    

## 4. start the slaves
The number of slaves that need to be started is defined by ``maxSize`` attribute of ``benchmark`` element. In our example it is 4.

    $ ./bin/slave.sh 
    === Cache Benchmark Framework: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Cache Benchmark Framework: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Cache Benchmark Framework: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Cache Benchmark Framework: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

*Note* in this example we use ``slave.sh`` that starts a process on the same machine.  In real-world, you would most likely have multiple nodes running on multiple machines. For easily starting remote slave processes on remote machines, refer to ``benchmark.sh``: this knows how to ssh on remote nodes and run ``slave.sh`` there.

## 5. Check on progress

At this point the benchmark is running, and it will take a while until all the benchmarks are run on all the nodes. To monitor progress run the following:

    $ tail -f cachebench.log

When the benchmark is finished you should see something line this: 


    2010-02-17 06:37:30,149 [main] INFO  [org.cachebench.state.MasterState] Successfully executed all benchmarks in 4 mins 35 secs, exiting.
    2010-02-17 06:37:30,153 [Thread-1] INFO  [org.cachebench.ShutDownHook] Master process is being shutdown

## 6. See reports
 All the reports are generated in the ``reports`` directory. We are interested in ``./reports/*.png`` files: they correspond to the reports defined in the xml configuration: 

    $ ls reports/*.png
      reports/All_GET.png		reports/All_PUT.png		reports/Distributed_GET.png	
      reports/Distributed_PUT.png reports/Replicated_GET.png	reports/Replicated_PUT.png 

A pair of files has been generated for each ``report`` element defined within the xml configuration. Below is Replicated_PUT.png as it was generated on my machine for this run.

[[https://github.com/downloads/radargun/radargun/Replicated_PUT_for_5minsstartup.png]]

The graphic contain a performance comparison between JBossCache and Infinispan, both configured for total replication. It shows performance PUT operation performance based on the number of nodes in the cluster.

*Note* this benchmark was run on laptop and on a small data set. A real-world benchmark would distribute the nodes on several machines over a network. Such a benchmark will be added/can be found on the [infinispan blog](http://infinispan.blogspot.com/search/label/benchmarks).

## 7. Where do we go from here
For more details on how to configure and run the benchmarks go to [[Distributed Benchmarks]] and [[Web Session Benchmark]].

RadarGun supports by default a number of products (including JBossCache, Infinispan, Oracle's Coherence) but if you want to benchmark against a new product refer to [[Writing Custom Plugins]].

For more details on how the scripts should be used refer to [[Using The Scripts]].
 
 

  
