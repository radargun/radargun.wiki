## 0. What is RadarGun?
Radargun is a framework that allows you to compare the performance of different clustering products (e.g. Infinispan, EHCache, Coherence), in different scenarios (benchmarks). It is primarily intended to stress multiple nodes of a datagrid using a homogeneous data access pattern (in other words, the framework executes the same code to access data on every node at the same time). A sequence of steps (which RadarGun calls stages) are being executed at the same time on all the nodes of the datagrid. The diagram below depicts such a benchmark:

![Diagram](http://sourceforge.net/apps/trac/radargun/raw-attachment/wiki/FiveMinutesTutorial/benchmark_steps.png)

## 1. Install
There are no downloadable binaries at this stage.  Build RadarGun by checking out sources from git, or downloading the sources as a zip file from [here](https://github.com/radargun/radargun/zipball/master).  Then unzip and build, using:

    $ unzip radargun-*.zip
    $ cd radargun
    $ mvn clean install -DskipTests

## 2. Edit your configuration.
The installation will create ``distribution`` folder in ``target``. Configurations reside in the ``conf/benchmark-dist.xml`` config file for distributed benchmarks, ``conf/benchmark-local.xml`` for non-distributed, single-node tests etc.  Please see these files for more details on how to configure RadarGun.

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
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === CRadargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

    $ ./bin/slave.sh 
    === Radargun: slave.sh ===
    This script is used to launch the local slave process.
    ... done! Slave process started on host spark.local!

*Note* in this example we use ``slave.sh`` that starts a process on the same machine.  In real-world, you would most likely have multiple nodes running on multiple machines. For easily starting remote slave processes on remote machines, refer to ``benchmark.sh``: this knows how to ssh on remote nodes and run ``slave.sh`` there.

## 5. Check on progress

At this point the benchmark is running, and it will take a while until all the benchmarks are run on all the nodes. To monitor progress run the following:

    $ tail -f radargun.log

When the benchmark is finished you should see something line this: 


    2010-02-17 06:37:30,149 [main] INFO  [org.radargun.state.MasterState] Successfully executed all benchmarks in 4 mins 35 secs, exiting.
    2010-02-17 06:37:30,153 [Thread-1] INFO  [org.radargun.ShutDownHook] Master process is being shutdown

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
For more details on how to configure and run the benchmarks go to [[Distributed Benchmarks]] and [[Stress Test]].

RadarGun supports by default a number of products (including JBossCache, Infinispan, Oracle's Coherence) but if you want to benchmark against a new product refer to [[Writing Custom Plugins]].

For more details on how the scripts should be used refer to [[Using The Scripts]].
 
 

  