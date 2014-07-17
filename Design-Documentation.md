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
RadarGun can benchmark many distributed systems (such as Infinispan or Oracle Coherence). Each such system needs an adaptor, these adaptors are built as maven modules in the plugins/ directory - for historical reasons, we call them simply Plugins. Therefore, Plugin is module used to adapt any distributed system used in RadarGun. We sometimes also use the term Plugin for the distributed system itself.

In order to interface the vendor-specific API with RadarGun, we need an adaptation layer. As there are usually multiple features that each Plugin provides (such as lifecycle, information about cluster, transactions, java.util.Map-like interface etc.), RadarGun defines interfaces called Traits (annotated with @Trait, see org.radargun.traits package).

RadarGun retrieves the Traits from a Service - this is a class (annotated with @Service) in the Plugin which binds the Trait implementation (as functionality) to the instance of the distributed system. The Service is created before each scenario and persist until the scenario ends. It can have several no-arg methods annotated with @ProvidesTrait - these are called after the service is created and the runtime objects returned are analyzed: this way RadarGun detects which Traits the Service provides.

In plugin, there may be multiple Services (in order to spare resources). For example, plugin infinispan60 provides service with Infinispan in embedded mode, service with Infinispan HotRod client and service that can run standalone Infinispan Server. The plugin and service is selected in configuration using the &lt;setup plugin="..." service="..." /&gt;. The service name here is only symbolic; each plugin contains file conf/plugin.properties which binds these names to the implementing class:

service.my_service_name=com.my.Service

Note that each plugin is loaded in its own classloader, which has all JARs from plugins' lib/ directory and RadarGun main classloader as its parent. When some stage (see below) has a property that accepts class name, the class is usually loaded from this classloader in order to allow plugin-specific classes to be used.