# Introduction
This document should describe the architecture of RadarGun 2.x. The architecture of previous versions won't be described.

# Master and Slaves
RadarGun has two types of nodes:

## Master
There is always only one master. This loads the configuration, controls execution of the benchmark and produces reports. The master is started as a server, slaves connect to it. No Service (tested system - see below) is started on the master.

## Slave
Slaves are nodes which execute the benchmark, gather statistics and other info. The slaves start a Service - this is the tested system (such as Infinispan, EHCache, Memcached client etc.). Naturally, there can be many slaves.

## Local mode
In clustered scenario, there are separate JVMs for each Master and Slave. If you need only single Slave, you can start both Master and Slave in the same JVM - this is called the local mode and is triggered using &lt;local /&gt; instead of &lt;clusters&gt;...&lt;/clusters&gt; in the configuration.

# Plugins, Service and Traits
RadarGun can benchmark many distributed systems (such as Infinispan or Oracle Coherence). Each such system needs an adaptor, these adaptors are built as maven modules in the plugins/ directory - for historical reasons, we call them simply Plugins. Therefore, Plugin is any distributed system used in RadarGun.

In order to interface the vendor-specific API of Plugin with RadarGun, we need an adaptation layer. As there are usually multiple features that each Plugin provides (such as lifecycle, information about cluster, transactions, java.util.Map-like interface etc.), RadarGun defines interfaces called Traits (see org.radargun.traits package).