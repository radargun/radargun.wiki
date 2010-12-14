# Context

The *cachebenchfwk* is thought as a generic benchmarking mechanism in which both the benchmark (i.e. the data access pattern used) and the product that needs to be benchmarked are pluggable. This page describes the way in which new products (i.e. plugins, in RadarGun talk) can be added to the framework.

# Adding the directory structure
1. The first thing to do is to get the source code from GIT (a plugin can also be built based on binaries, but this is the simplest way to do it). In order to do that, refer to "Download source code" section from [[Build Binaries]] wiki page.
2. Add new product plugin dir. A new folder should be added under <RadarGun>/plugins directory. The used naming convention is <product-name><major-version>, e.g. infinispan4, jbosscache3 etc. All the plugin-related stuff will be added under this directory. *Important:_' this dir name will identify the product and will be used in configuration files. E.g.  in the following snippet from benchmark.xml, both '''coherence3''' and '_infinispan4* correspond to existing plugin directories <RadarGun>/plugins/coherence3 and <RadarGun>/plugins/infinispan4.
```xml
<bench-config> 
	     <!-- ... -->
	    <products>
	      <coherence3>
	         <config name="replicated"/>
	         <config name="distributed"/>
	      </coherence3>
	      <infinispan4>
	         <config name="repl-sync.xml"/>
	         <config name="dist-sync.xml"/>
	      </infinispan4>
	   </products>
	
	   <reports>
	      <report name="sync-repl">
	         <item product="infinispan4" config="repl-sync.xml"/>
	         <item product="coherence3" config="replicated"/>
	      </report>
	   </reports>
	     <!-- ... -->
	</bench-config>
```	
	
1. Add maven support. It's going to be [maven](http://maven.apache.org) that will do the building and assembly, so maven configuration files will be required. Add pom.xml in the root of the newly created module. Bellow is a snippet of the pom.xml from infinispan4 plugin, annotated with comments:


	
```xml
	<?xml version="1.0"?>
	<project xmlns="http://maven.apache.org/POM/4.0.0"
	         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	   <modelVersion>4.0.0</modelVersion>
	
	   <!-- this element is mandatory, it links this new module to the framework -->
	   <parent>
	      <groupId>org.cachebench</groupId>
	      <artifactId>cache-benchmark-plugin-parent</artifactId>
	      <version>1.0.0-SNAPSHOT</version>
	      <relativePath>../pom.xml</relativePath>
	   </parent>
	
	   <artifactId>plugin-infinispan4</artifactId>
	   <name>Infinispan 4.x plugin for benchmark framework</name>
	
	   <!-- this section describe module's dependencies, and should be customised --> 
	   <dependencies>
	      <dependency>
	         <groupId>org.infinispan</groupId>
	         <artifactId>infinispan-core</artifactId>
	         <version>4.0.0-SNAPSHOT</version>
	      </dependency>
	   </dependencies>
	</project>
```	
	
1. Implement the [CacheWrapper](http://cachebenchfwk.git.sourceforge.net/git/gitweb.cgi?p=cachebenchfwk/cachebenchfwk;a=blob;f=framework/src/main/java/org/cachebench/CacheWrapper.java). This is an abstraction of a distributed cache, and the RadarGun is only aware of this abstraction. Follow the javadocs for more details of the API.Useful help might come from existing implementation as well. This newly added class should be placed under *<RadarGun>/plugins/<new-plugin>/src/main/java_' so that it will be seen by maven. As an example, if the plugin class is org.cachebench.ProductXyzWrapper, then the file location relative to RadarGun root is:  _<RadarGun>/plugins/<new-plugin>/src/main/java/org/cachebench/ProductXyzWrapper.java*
1. Specify the plugin implementation. Following mandatory  (RadarGun won't use your plugin otherwise) file should be added under _<RadarGun>/plugins/<new-plugin>/src/main/resources/cacheprovider.properties_. This file should contain following entry(replace org.cachebench.ProductXyzWrapper with the appropriate class name):

	
	org.cachebenchfwk.wrapper org.cachebench.ProductXyzWrapper
	
  
6. Other resources needed by the cache wrapper implementation. Any other such resources should be placed under _<RadarGun>/plugins/<new-plugin>/src/main/resources_. That directory will be in the classpath at runtime. 


# Rebuilding the distribution
After all the above steps are done, you'll have to re-build a distribution that includes the new plugin. First thing you'll have to enable the plugin in the <RadarGun>/pom.xml, by adding it in the module section:


	
```xml
	   <modules>
	      <module>framework</module>
	<!-- add the plugin bellow, as an module element-->
	      <module>plugins/infinispan4</module>
	      <module>plugins/jbosscache2</module>
	      <module>plugins/jbosscache3</module>
	      <module>plugins/ehcache16</module>
	      <module>plugins/ehcache17</module>
	      <module>plugins/terracotta3</module>
	   </modules>
```	

After that follow the stept described in the _Compile and build distribution_ section of BuildBinaries.

# Commit back
If it is not for a proprietary clustering  solution, we request you to commit back the wrapper to the RadarGun, so that other people can use it for other benchmarks as well. Look [here](http://sourceforge.net/project/memberlist.php?group_id=134461) for becoming a contributor.
