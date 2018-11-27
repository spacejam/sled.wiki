Here is a guide for learning about the techniques being built into sled.

### Indexing
Sled is indexed using a Bw-Tree, which can achieve B+ tree-like read performance with LSM-tree-like write performance. Some recent research has suggested that a concurrent Adaptive Radix Tree (ART) may be able to perform significantly better for indexing, but said research has not sufficiently demonstrated that this is the case for an ART that is backed by disk. The Bw-Tree in sled is a relatively small amount of code compared to the pagecache underneath, and we will experiment with an ART that is backed by the same pagecache, comparing performance. But this is not a short-term priority.

[The Bw-Tree: A B-tree for New Hardware
Platforms](https://15721.courses.cs.cmu.edu/spring2018/papers/08-oltpindexes1/bwtree-icde2013.pdf)
[Building a Bw-Tree Takes More Than Just Buzz Words](http://www.cs.cmu.edu/~huanche1/publications/open_bwtree.pdf)
[The ART of Practical Synchronization](https://15721.courses.cs.cmu.edu/spring2018/papers/09-oltpindexes2/leis-damon2016.pdf)

### Caching
Sled uses a pagecache that is based on LLAMA. This lets us write small updates to pages without rewriting the entire page, achieving low write amplification. Flash storage lets us scatter random reads in parallel, so to read a logical page, we may read several fragments and collect them in memory. The pagecache can be used to back any high level structure, and provides a lock-free interface that supports RCU-style access patterns.

[LLAMA: A Cache/Storage Subsystem for Modern Hardware](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/llama-vldb2013.pdf)
### Concurrency Control
### Storage
### Logging
### IO
### Replication
### Reclamation
### Checkpointing

https://15721.courses.cs.cmu.edu/spring2018/schedule.html