# Context

RadarGun is meant to be a generic benchmarking mechanism in which both the benchmark (i.e. the data access pattern used) and the product that needs to be benchmarked are pluggable. This page describes the way in which new products (i.e. _plugins_, in RadarGun parlance) can be added to the framework.

## Directory structure

1. The first thing to do is to get the source code from git (a plugin can also be built based on binaries, but this is the simplest way to do it). In order to do that, refer to the _Download source code_ section on the [[Building Binaries]] page. 
1. Add new product plugin directory. A new directory should be added under the `${RADARGUN_HOME}/plugins` directory. The naming convention used is `<product-name><major-version>`, e.g., `infinispan4`, `jbosscache3` etc. All the plugin-related code and configuration will be added to this directory. **Important**: this directory name will identify the product and will be used in configuration files. E.g. in the following snippet from `benchmark.xml`, both `coherence3` and `infinispan4` correspond to existing plugin directories `${RADARGUN_HOME}/plugins/coherence3` and `${RADARGUN_HOME}/plugins/infinispan4`.


    <bench-config> 
    ...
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
        ...   
    </bench-config>

1. Add maven support. It's going to be maven that will do the building and assembly, so maven configuration files will be required. Add pom.xml in the root of the newly created module. Bellow is a snippet of the pom.xml from infinispan4 plugin, annotated with comments:

    <?xml version="1.0"?>
    <project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <!-- this element is mandatory, it links this new module to the framework -->
        <parent>
            <groupId>org.radargun</groupId>
            <artifactId>radargun-plugin-parent</artifactId>
            <version>1.1.0-SNAPSHOT</version>
            <relativePath>../pom.xml</relativePath>
        </parent>
        <artifactId>plugin-infinispan4</artifactId>
        <name>Infinispan 4.x plugin for benchmark framework</name>
        <!-- this section describe module's dependencies, and should be customised --> 
        <dependencies>
            <dependency>
                <groupId>org.infinispan</groupId>
                <artifactId>infinispan-core</artifactId>
                <version>4.0.0.FINAL</version>
            </dependency>
        </dependencies>
    </project>

1. Implement the `CacheWrapper` interface. This is an abstraction of a distributed cache, and RadarGun is only aware of this abstraction. Follow the javadocs for more details of the API.  Useful help might come from existing implementations as well. This new implementation should be placed under `${RADARGUN_ROOT}/plugins/<new-plugin>/src/main/java`. As an example, if the plugin class is `org.radargun.ProductXyzWrapper`, then the file location relative to the RadarGun root is: `${RADARGUN_ROOT}/plugins/<new-plugin>/src/main/java/org/radargun/ProductXyzWrapper.java`

1. Specify the plugin implementation. The following file must exist: `${RADARGUN_ROOT}/plugins/<new-plugin>/src/main/resources/cacheprovider.properties`. This file should contain following entry (replace `org.radargun.ProductXyzWrapper` with the appropriate class name):

    org.radargun.wrapper org.radargun.ProductXyzWrapper

1. Other resources needed by the cache wrapper implementation. Any other such resources should be placed under `${RADARGUN_ROOT}/plugins/<new-plugin>/src/main/resources`. That directory will be in the classpath at runtime.

## Rebuilding the distribution

After all the above steps are done, you'll have to re-build a distribution to include the new plugin. First thing you'll have to enable the plugin in `${RADARGUN_ROOT}/pom.xml`, by adding it in the module section:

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

After that follow the stept described in the `Compile and build distribution` section of [[Building Binaries]].

## Contribute your changes!

If it is not for a proprietary clustering solution, we request you to contribute your new plugin back to the RadarGun project, via a pull request on GitHub.