# RadarGun

RadarGun is a framework that benchmarks various Java based caching/data grid products (open source and commercial) against each other. The goal is that end users configure the test framework based on their own cache usage needs so comparisons are extremely relevant. Even though it was primarily intended for benchmarking distributed caches/data grids, it can also be used for comparing local caches (e.g. [JSR107](http://www.jcp.org/en/jsr/detail?id=107)).

Radargun has been successfully used for benchmarking performance under heavy load on clusters of 100+ nodes.

## Status
We currently haven't made any formal releases.  At this point it is recommended that you get the source code from source control and build RadarGun yourself, using Maven.

You might also want to try our [[Five Minute Tutorial]] for getting in touch with RadarGun.

## Source Control

We use GitHub for source control. You can get the source code [here](https://github.com/radargun/radargun).

## Reporting Bugs

Please use [GitHub's IssueTracker](https://github.com/radargun/radargun/issues).

## Documentation
All documentation for the project is maintained on this wiki.

### Users Documentation
General:
* [[Five Minute Tutorial]]
* [Video](http://vimeo.com/album/1968418/video/44718099) presentation on RadarGun
* [[Using The Scripts]]
* [[Distributed Benchmarks]]
* [[Stress Test]] - the most often used testing stage
* [[Understanding StressTest results]]
* [[Stages reference|Stages]]
* [[Measuring Distribution]] of entries across nodes
* [[Benchmarking JTA Performance]]

Plugin-specific:
* [[Coherence Plugin Setup]]

### Developer Documentation
* [[Design Documentation]]
* [[Building Binaries]]
* [[Writing Custom Plugins]]