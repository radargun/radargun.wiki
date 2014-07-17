# Introduction
This document should describe the architecture of RadarGun 2.x. The architecture of previous versions won't be described.

# Master and Slaves
RadarGun has two types of nodes:

## Master
There is always only one master. This loads the configuration, controls execution of the benchmark and produces reports. The master is started as a server, slaves connect to it. No Service (tested system - see below) is started on the master.

## Slave
Slaves are nodes which execute the benchmark, gather statistics and other info. The slaves start a Service - this is the tested system (such as Infinispan, EHCache, Memcached client etc.). Naturally, there can be many slaves.

## Local mode
In clustered scenario, there are separate JVMs for each Master and Slave. If you need only single Slave, you can start both Master and Slave in the same JVM - this is called the local mode and is triggered using <local /> instead of <clusters>...</clusters> in the configuration.
