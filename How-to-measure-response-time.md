## What's wrong about how RadarGun 2.x measures response times

The stress tests used in Radargun 2.x (the logic mostly in [TestStage](https://github.com/radargun/radargun/blob/branch_2.x/core/src/main/java/org/radargun/stages/test/TestStage.java) and its inheritors, and [Stressor](https://github.com/radargun/radargun/blob/branch_2.x/core/src/main/java/org/radargun/stages/test/Stressor.java)) share a flaw that appears in many benchmark tools. These tools try to simulate unlimited amount of users, executing requests (or sequences of requests - _conversations_) using fixed number of threads.

Currently, we set fixed number of threads and (when we set non-zero request `period`) each of them follows this pattern:
```
long startTime = currentTime();
for (long request = 1; ; ++request) {
   doRequest();
   long nextRequestTime = startTime + request * period;
   long sleepTime = nextRequestTime - currentTime();
   if (sleepTime > 0) {
      sleep(sleepTime);
   }
}
```
This works as long as all the requests take shorter time than `period`, but this is not true in practice. As an example imagine that `period` = 10ms, regular request takes 2ms but a stalled request takes 35ms.
When we're benchmarking for 100ms (for the sake of this example), we can execute e.g. 4x 2ms (at time 0, 10, 20 and 30), then at 40 the 35ms one, then another 4 at 75, 77, 79 and 81 and last one at 90. The average response time would be `(9 * 2 + 35) / 10 = 5.3ms`, but this is not correct.

The thread that is stalled for 35 ms is often holding a lock (or occupying worker thread - any kind of synchronization) on the service and therefore it can block the other requests. 
If users requested our service uniformly (every 10ms), they would experience latencies 2, 2, 2, 2, 35, 27, 19, 11, 3 and 2ms. This gives us average response time `5 * 2 + 35 + 27 + 19 + 11 + 3 / 10 = 10.5ms` which is almost twice the previous result. And this is what users would actually experience.

Average response time is not the only property we measure, but others are skewed as well by our way of sampling the requests.

So, current stress tests don't report response times correctly. Do these provide precise value for throughput? Yes, we have actually been able to execute X requests in Y minutes, but that's all. It is not the maximum throughput possible; for determining maximum throughput we need to scale up the load = lower the period of requests or increase the number of threads. But finding out the maximum throughput takes several iterations. We can also see throughput when the server is overloaded, although the response times are in this situation even further from users experienced response times.

In the past we also used tests with no request period whatsoever (this configuration option is preserved), just having fixed number of threads executing requests as fast as possible. This is a degenerated case of the above; we even don't attempt to set certain load on the servers, the response time defines the load through backpressure. So you can compare two services at certain _concurrency_, but not at given load. Another glitch is that you can execute different types of requests, with certain probabilities. If the same thread executes different requests, one slow type limits the number of executed requests of another type.

When designing/configuring a benchmark, always ask yourselves: what do I want to measure? You can't measure just _performance_ - that's not a _quantity_. Common things you'd like to see is:
* response time (average and distribution) under certain load
** meeting certain threshold may be more important than the actual values; your SLA can tell e.g. 90% requests < 1ms, 99% < 100ms
* maximum throughput: in any test, you need to increase the load until the service can't handle that
** not handling the load can either mean not meeting certain performance criteria (SLA), or just not getting the responses at all (usually you get an exceptional response such as timeout) - that means that you're not actually executing the desired load
* compare different services/versions under the same load: backpressure must not affect the test itself, otherwise you are not comparing apples to apples
* scale cluster size (or any resource that can be scaled)
** keep the load constant or scale load along with the resources, and see how response times change
* compare maximum throughput of different versions or with different number of responses: measure maximum throughput independently and compare the result values