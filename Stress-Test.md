# Configure

This is a benchmark that simulates web session replication within a cluster of web container. On each node, several threads are started. For full description of parameters see [[Stages reference|Stages#stresstest]]

# Output
You can find more about the generated CSV files in [[Understanding StressTest results]].

# Collision and contention

Each thread does puts and gets on the cache on unique keys.  No collision will happen between the keys of any two threads, or nodes. It's up to the `KeyGenerator` to enforce this. The default key generator makes sure that no collision takes place using the following algorithm:

    public class StringKeyGenerator implements KeyGenerator {
        @Override
        public Object generateKey(int nodeIndex, int threadIndex, int keyIndex) {
            return "key_" + nodeIndex + "_" + threadIndex + "_" + keyIndex;
        }
    
        @Override
        public Object generateKey(int threadIndex, int keyIndex) {
            return "key_" + threadIndex + "_" + keyIndex;
        }
    }

Where:
* `nodeIndex` is the unique index of the slave
* `threadIndex` is the unique index of the thread in the slave
* `keyIndex` the unique index of the key in this thread