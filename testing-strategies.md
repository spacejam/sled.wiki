sled uses the following tests:

* quickcheck-based model testing on the Tree, PageCache, and Log
* proptest-based model testing on the PageTable using the model crate
* linearizability testing on the PageTable
* deterministic concurrent model testing using linux realtime priorities
* ThreadSanitizer on a concurrent workload
* LeakSanitizer on a concurrent workload
* failpoints with model testing: at every IO operation, a test can cause the system to simulate a crash 
* crash testing: processes are quickly spun up and then `kill -9`'d while recovering and writing. the recovered data is verified to recover the log in-order, stopping at the first torn log message or incomplete segment
* fuzzing: libfuzzer is used to generate sequences of operations on the Tree
* TLA+ has been used to model some of the concurrent algorithms, but much more is necessary