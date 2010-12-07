# Configure

This is a benchmark that simulates web session replication within a cluster of web container.
On each node, several threads are started. 
It supports the following configuration params, default values are in square brackets ("[]"):[[BR]]
-numberOfRequestsPerThread [50000] - each thread will run that many operations against the cluster, reads + writes.[[BR]]
-writePercentage[20] - out of the total number of operations(numberOfRequestsPerThread), "writePercentage" will be writes and the rest reads. By default 80% reads and 20% writes.[[BR]] 
-numberOfAttributes[100] - each thread will operate on a fixed pool of attributes.[[BR]]
-sizeOfAnAttribute[1000] - each attribute in the session will have that size, in bytes.[[BR]]
-numOfThreads[10] - the number of threads that will run the benchmark on each node (at the same time).[[BR]]

# Output

The generated CSV file contains following columns:[[BR]]
- DURATION = readDuration + writeDuration; the total amount of time (millis) spent by all(i.e. sum) the threads this node in put and get operations [[BR]]
- REQ_PER_SEC = (readCount + writeCount) / ((DURATION/numOfThreads)/1000.0) - average number of requests executed within a second on this node (by all threads, cumulated)  [[BR]]
- READS_PER_SEC = readCount / ((readDuration/numOfThreads)/1000.0);[[BR]] 
- WRITES_PER_SEC = writeCount / ((writeDuration/numOfThreads)/1000.0);[[BR]]
- READ_COUNT = readCount, total number of reads[[BR]]
- WRITE_COUNT = writeCount, total number of writes[[BR]]
- FAILURES = number of operations(either put or get) that failed. This should be normally 0.[[BR]]

# Collision

Each threads does puts and gets on the cache on a unique keys: no collision will happen between the keys of any two threads, or nodes.
Following notation pattern assures zero collision:

	
	caheWrapper.put("SESSION_" + <nodeIndex> + "_" + <threadIndex>, "ATTRIBUTE_" + <rndValue>, value);
	
Where:[[BR]]
-nodeIndex - is the unique index of the slave[[BR]]
-threadIndex - is the unique index of the thread in the slave[[BR]]
