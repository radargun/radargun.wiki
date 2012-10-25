# Configure

This is a benchmark that simulates web session replication within a cluster of web container. On each node, several threads are started. It supports the following configuration params, default values are in square brackets ("[]").

* numberOfRequests [`50000`] - total number of operations run by all the threads against the cluster(reads + writes). The number of operations per thread is numberOfRequests / numOfThreads.
* writePercentage [`20`] - out of the total number of operations(numberOfRequests), "writePercentage" will be writes and the rest reads. By default 80% reads and 20% writes.
* numberOfAttributes [`100`] - each thread will operate on a fixed pool of attributes.
* sizeOfAnAttribute [`1000`] - each attribute in the session will have that size, in bytes.
* numOfThreads [`10`] - the number of threads that will run the benchmark on each node (at the same time).
* keyGenerator [`org.radargun.stressors.StringKeyGenerator`] - allows you to specify an key factory to generate the keys.
* useTransactions [`false`] - shall the operations be executed within a transaction's scope? `CacheWrapper.startTransaction()` and `CacheWrapper.endTransaction(boolean)` methods are used for controlling transaction's boundaries
* transactionSize [`1`] - the number of operations to be executed within a transaction's scope. E.g. if transactionSize is set to 5, then 5 operations execute between transaction's begin and end. The type(put/get) of operations is controlled by the writePerecentage attribute. Ignored if `useTransactions` is set to `false`.
* commitTransactions [`true`] - on transaction completion, shall the transactions be committed or rolled back. Ignored if `useTransactions` is set to `false`.
* duration [`-1`] - if a value is set then the benchmark will be run for the specified duration and the numberOfRequests attribute is ignored. The value can be specified in several ways: `4000` means `4000 milliseconds`; `45s` means `45 seconds`; `5m` means `5 minutes`; etc.

# Output
The generated CSV file contains following columns:

* `DURATION`: readDuration + writeDuration; the total amount of time (millis) spent by all(i.e. sum) the threads this node in put and get operations 
* `REQ_PER_SEC`: (readCount + writeCount) / ((DURATION/numOfThreads)/1000.0) - average number of requests executed within a second on this node (by all threads, cumulated)  
* `READS_PER_SEC`: readCount / ((readDuration/numOfThreads)/1000.0); 
* `WRITES_PER_SEC`: writeCount / ((writeDuration/numOfThreads)/1000.0);
* `READ_COUNT`: readCount, total number of reads
* `WRITE_COUNT`: writeCount, total number of writes
* `FAILURES`: number of operations(either put or get) that failed. This should be normally 0.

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