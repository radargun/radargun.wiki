## 0. What is RadarGun?
Radargun 1.x was a tool for comparing the performance of different clustering products (e.g. Infinispan, EHCache, Coherence). Since version 2.0 (not released yet) it has become a general distributed system testing tool, although the primary focus on implementation is still on clustered caches.

RadarGun is based on the master-slave pattern and the concept of **stages**. The execution is controlled from the master node, which sequentially signalizes the slave nodes that a stage should be ran, all slaves run this stage in parallel and send results to the master to processes them. After that, another stage can be executed.

![Diagram](http://sourceforge.net/apps/trac/radargun/raw-attachment/wiki/FiveMinutesTutorial/benchmark_steps.png)

## 1. Install
Radargun 1.1.0 has been released [here](https://github.com/radargun/radargun/releases/download/RadarGun-1.1.0.Final/RadarGun-1.1.0.Final.zip) - just unzip it.
Radargun 2.0 is still under development, but you can check out sources from git and build, using:

    $ unzip radargun-*.zip
    $ cd radargun
    $ mvn clean install -DskipTests

## 2. Edit your configuration.
The installation will create ``distribution`` folder in ``target``. Configurations reside in the ``conf/benchmark-dist.xml`` config file for distributed benchmarks, ``conf/benchmark-local.xml`` for non-distributed, single-node tests etc.  Please see these files for more details on how to configure RadarGun.

Some notes about the configuration file:

* the ``master`` element defines where the master process listens for connections from slaves. The master process is the one that coordinates multiple slaves for running a distributed benchmark.
* the ``scenario`` element configure what stages made out the benchmark. The master coordinates all the slaves, so that each stage starts on all slaves at the same time.   
* element ``configurations`` specify which product/configs are benchmarked. For each such (product,config) combo, the benchmark (described by ``scenario`` element) is run.
* last section ``reports`` configures what reports are generated. More on this later, after we run the benchmark.

## 3. Start the master node

    ./bin/master.sh 
    === Cache Benchmark Framework: master.sh ===
    This script is used to launch the master process, which coordinates tests run 
    on slaves.
    Master's PID is 37133 running on spark.local

You can also specify which benchmark configuration file will be used by running ``./bin/master.sh -c /path/to/benchmark``. If ``-c`` option is not provided, default value is ``./conf/benchmark-dist.xml``. 

Check that master is successfully started:

    ./bin/master.sh -status
    Master is running, pid is 37037.    

See all available options by showing help with ``./bin/master.sh -h``.

## 4. Start the slaves
The number of slaves that need to be started is defined by settings in ``clusters`` element (or if ``local`` element is present than it is necessary to start only 1 slave). In our example it is 4.

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

*Note* in this example we use ``slave.sh`` that starts a process on the same machine.  In real-world, you would most likely have multiple nodes running on multiple machines. For easily starting remote slave processes on remote machines, refer to ``dist.sh``: this knows how to ssh on remote nodes and run ``slave.sh`` there.

See all available options by showing help with ``./bin/slave.sh -h``.

## 5. Check on progress

At this point the benchmark is running, and it will take a while until all the benchmarks are run on all the nodes. To monitor progress run the following:

    $ tail -f radargun.log

When the benchmark is finished you should see something line this: 


    2010-02-17 06:37:30,149 [main] INFO  [org.radargun.state.MasterState] Successfully executed all benchmarks in 4 mins 35 secs, exiting.
    2010-02-17 06:37:30,153 [Thread-1] INFO  [org.radargun.ShutDownHook] Master process is being shutdown

## 6. See reports
All the reports are generated in the ``results`` directory. Depending on the settings in ``reports`` element in configuration, it will contain directories with results in desired format, e.g. ``csv`` directory, ``html`` directory etc.

For example, below is a graph as it was generated on my machine for this run.

[[https://github.com/downloads/radargun/radargun/Replicated_PUT_for_5minsstartup.png]]

The graphic contain a performance comparison between JBossCache and Infinispan, both configured for total replication. It shows performance PUT operation performance based on the number of nodes in the cluster.

*Note* this benchmark was run on laptop and on a small data set. A real-world benchmark would distribute the nodes on several machines over a network. Such a benchmark will be added/can be found on the [infinispan blog](http://infinispan.blogspot.com/search/label/benchmarks).

## 7. Where do we go from here
For more details on how to configure and run the benchmarks go to [[Distributed Benchmarks]] and [[Stress Test]].

RadarGun supports by default a number of products (including JBossCache, Infinispan, Oracle's Coherence) but if you want to benchmark against a new product refer to [[Writing Custom Plugins]].

For more details on how the scripts should be used refer to [[Using The Scripts]].
 
 

  