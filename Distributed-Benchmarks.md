# Context


One of the most important purposes of CBF is to support benchmarking of distributed caches/data grids.[[BR]]
Generally speaking, a benchmark on a distributed cache is performed as follows:[[BR]]
- a number of nodes is started, each living in it's own process. A node is instance of such a distributed cache.[[BR]] 
- CBF waits until all these nodes see each other and form a cluster[[BR]]
- once the cluster is formed, CBF will warm up the cluster: run a set of operations (read+write) against each node in the cluster. This is in order to allow the hotspot to kick in (reproduce production like environment)[[BR]]
- after the warm up is finished the actual benchmark is executed. Same benchmark code will be executed against each node within the cluster. Each benchmark stress the node and records performance information, e.g. average write/read duration[[BR]]
- optionally, same benchmark might be run again on greater number of nodes. This is useful for observing how performance is affected by the cluster size (i.e. how does the distributed cache scale)[[BR]]
- optionally, same benchmark might be run on a different cache product[[BR]]
- at the end, a report is generated comparing the performance of different products, on different cluster sizes. Bellow is an example of such a generated report, comparing write performance between [Infinispan](http://www.jboss.org/infinispan) and [JBossCache](http://www.jboss.org/jbosscache/)[[BR]][[BR]]
[[Image(http://ncu.dl.sourceforge.net/project/cachebenchfwk/WikiImages/sync-repl_PUT.png )]] 


# Architecture

In order to be able to benchmark distributed caches, CBF is using a client/server architecture, in which the server (*Master_') is coordinating multiple '_slave*s. Each slave runs as an independent process, that handles one of the nodes of the benchmarked cluster. [[BR]]
The Master has the following responsibilities: [[BR]]
- parse the configuration(see Configuration section bellow), and based on that give work to slaves[[BR]]
- the unit of work the master gives to slaves is named *stage*. E.g. here are the stages that might constitute an benchmark run:
            1. StartCluster - master broadcasts this stage to all slaves. Each slave will start an distributed cache node, and, after it it started acknowledge to the master. Once master has acknowledgment from all slaves it will move to the next stage.[[BR]]
            2. ClusterValidation. Now that all the nodes are started, the master will ask all the slaves to verify that they are part of the cluster. Each slave verifies and acknowledge to the master. . Once master has acknowledgment from all slaves it will move to the next stage.[[BR]]
            3. Warmup. When the slaves receive this stage, they will execute an set of read and write operations on each node of the cluster. The purpose of this is to to simulate a production environment by allowing the hot spot to kick in.
            4. BenchmarkStage. this is the actual test that will be monitored for performance. [[BR]]
- after broadcasting a stage to all slave, the master will block until all stages acknowledge the termination of it. Only after that the master will move to the next stage. If an error appears at any point (e.g. one of the nodes don't pass ClusterValidation stage) then the benchmark will be skipped.

For a complete reference of the architecture behind CBF please refer to the [Design document](https://sourceforge.net/apps/trac/cachebenchfwk/wiki/DesignDoc). 



# Configuration
Here is where you can find the complete example: CompleteConfigurationExample. This section will take each individual element and detail it.[[BR]]
An important aspect is the fact that the configuration will only be defined on the master, and it basically defines the way in which the master coordinates the slaves.
*Master configuration*
	
	#!xml
	<master bindAddress="${127.0.0.1:bind.address}" port="2103"/>
	
Master will open its sever socket at that address (host/port) and wait for connections from slaves. "${127.0.0.1:bind.address}" syntax can be read: if there is a system property named "bind.address" the use that one; otherwise default to "127.0.0.1". This way of specifying values can be used for all XML attributes.[[BR]][[BR]]
*Benchmark configuration*
	
	#!xml
	   <benchmark initSize="2" maxSize="4" increment="1">
	      <DestroyWrapper runOnAllSlaves="true"/>
	      <StartCluster/>
	      <ClusterValidation partialReplication="false"/>
	      <Warmup operationCount="100000"/>
	      <WebSessionBenchmark numberOfRequestsPerThread="50000" opsCountStatusLog="10000" numOfThreads="5"/>
	      <CsvReportGeneration/>
	   </benchmark>
	
In this section we define two two things:
- on how many nodes the benchmark will run. In this example, the benchmark will run on 2 nodes (initSize), 3 then 4 nodes (maxSize). After each run, the cluster size is incremented with "increment", until the "maxSize" is reached.
- The other important aspect defined here is the stages that defines the benchmark[[BR]]
     1. DestroyWrapper - this will make sure that the cluster is shut down between runs, e.g. after the benchmark is run on 3 nodes, before starting the 4 nodes cluster make sure that the 3 nodes one is off.[[BR]]
     2. StartCluster - this will start the cluster on an appropriate number of nodes (initSize <= nr. nodes <= maxSize).[[BR]]
     3. ClusterValidation - verifies weather the cluster is formed. Each nodes does a put in the cluster on a unique key, and makes sure that it sees the values added by all other nodes. "partialReplication" set to true, will not wait for all elements to replicate, but acknowledge cluster formation when at least a key is seen.
     4. Warmup. This will warmup the node by running "operationCount" writes and then "operationCount" reads on the node.
     5. WebSessionBenchmark is the actual benchmark. Follow the link for an exact description of it.
     6. CsvReportGeneration this will generate a csv file with the result of WebSessionBenchmark. This file corresponds to an (clusterSize, product) touple, will be further used by report generation. It corespondent to a point in the sample graphical report bellow.
*Product configuration*

	
	#!xml
	   <products>
	      <infinispan4>
	         <config name="repl-async.xml"/>
	         <config name="repl-sync.xml"/>
	         <config name="dist-sync.xml"/>
	         <config name="dist-async.xml"/>
	         <config name="dist-sync-l1.xml"/>
	         <config name="dist-async-l1.xml"/>
	      </infinispan4>
	      <jbosscache3>
	         <config name="mvcc/mvcc-repl-sync.xml"/>
	         <config name="mvcc/mvcc-repl-async.xml"/>
	      </jbosscache3>
	   </products>
	
In this section we configure what products we want to benchmark, and which configuration for this products we want to benchmark.
In this example we benchmark two products: infinispan4 and jbosscache3. For each product we benchmark different configurations, each defined by an "config" element. The benchmark as defined in the previous section will be run against every (product, config) combo: infinispan4 configured with "repl-async.xml" file will be run on a cluster of 2, then 3, then 4 nodes. Once this is finished, CBF will run the next infinispan4 configuration (repl-sync.xml) on 2,3 the 4 nodes. After all infinispan4 configurations are done, jbosscache3's "mvcc/mvcc-repl-sync.xml" will be used on 2-4 nodes cluster, etc. There's no restriction on the number of configured products or configurations. 
*Report generation*
	
	#!xml
	   <reports>
	      <report name="sync-repl">
	         <item product="infinispan4" config="repl-sync.xml"/>
	         <item product="jbosscache3" config="mvcc/mvcc-repl-sync.xml"/>
	      </report>
	      <report name="async-repl">
	         <item product="infinispan4" config="repl-async.xml"/>
	         <item product="jbosscache3" config="mvcc/mvcc-repl-async.xml"/>
	      </report>
	      <report name="dist">
	         <item product="infinispan4" config="dist-*"/>
	      </report>
	      <report name="all_included" includeAll="true"/>
	   </reports>
	

In this last section report generation is configured. For each "report" element and graphical report will be generated that will only contain the specified items. The sample report presented in the Context section (at the top of the page) correspond to the first report configuration, named "sync-repl". This way of organizing reports, allows one to compare similar configuration of products, e.g.  
it doesn't really makes sense to compare performance of sync replication for infinispan4 with the one of a async replication of jbosscache3. If you want all the items to be placed on the same report, use "includeAll" attribute - see "all-included" report.

# Running the benchmark
The sequence in which CBF should be started is the following:[[BR]]
- start the master. Once started, the master will block until all the slaves connected to it. The number of slaves expected to connect is equal to *maxSize_' attribute, from '_benchmark* element[[BR]]
- start *maxSize*(see bellow) slaves[[BR]]
- after all the slaves are started and connected to the master, the benchmark will start as described in the *Architecture* section[[BR]]
- after the master is started and all the slaves are connected, it is not possible to add/remove/replace slaves[[BR]]
- if one of the slave process fails unexpectedly, then master will shutdown itself and all slaves[[BR]]
- if the master is killed, all slaves shut down. This might take a while, depending on the length of the task the slave was executing at the time[[BR]]

CBF comes with a number of scripts that help starting the master and the nodes. They are present in the distribution: [[BR]]
- see BuildBinaries for obtaining a distribution and about its content [[BR]]
- and UsingTheScripts for information on what each scripts does and how it should be launched [[BR]]
[[BR]]
