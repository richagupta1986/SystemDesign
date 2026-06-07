# CHAPTER 5: DESIGN CONSISTENT HASHING

<style>
.chapter-shell {
background: linear-gradient(180deg, #f8fbff 0%, #ffffff 100%);
border: 1px solid #dbeafe;
border-radius: 12px;
padding: 16px 18px;
margin: 14px 0;
max-width: 920px;
}
.chapter-shell p,
.chapter-shell li {
line-height: 1.72;
}
.chapter-shell h2,
.chapter-shell h3 {
scroll-margin-top: 18px;
}
.chapter-shell p[align="center"] img {
border: 1px solid #e5e7eb;
border-radius: 10px;
padding: 4px;
background: #ffffff;
box-shadow: 0 1px 2px rgba(15, 23, 42, 0.06);
}
.chapter-note {
background: #eef6ff;
border-left: 4px solid #2563eb;
padding: 10px 12px;
border-radius: 8px;
margin: 12px 0;
}
.step-card {
background: #f9fafb;
border: 1px solid #e5e7eb;
border-radius: 10px;
padding: 8px 12px;
margin: 8px 0 12px;
}
.api-box {
background: #0b1020;
color: #f8fafc;
border-radius: 10px;
padding: 10px 12px;
margin: 8px 0 10px;
font-family: Consolas, "Courier New", monospace;
white-space: pre-wrap;
}
.pill-pros {
display: inline-block;
background: #dcfce7;
color: #166534;
padding: 2px 10px;
border-radius: 999px;
font-weight: 700;
}
.pill-cons {
display: inline-block;
background: #fee2e2;
color: #991b1b;
padding: 2px 10px;
border-radius: 999px;
font-weight: 700;
}
.qa-box {
background: linear-gradient(135deg, #fff8e8 0%, #fff1f2 100%);
border: 1px solid #fbcfe8;
border-radius: 12px;
padding: 12px 14px;
margin: 10px 0 14px;
}
.qa-intro {
color: #7c2d12;
font-weight: 600;
margin-bottom: 8px;
}
.qa-row {
margin: 8px 0;
line-height: 1.55;
}
.qa-candidate {
color: #1d4ed8;
font-weight: 700;
}
.qa-interviewer {
color: #9f1239;
font-weight: 700;
}
.flow-box {
background: #f8fafc;
border: 1px solid #d1d5db;
border-radius: 12px;
padding: 10px 14px;
margin: 10px 0 14px;
}
.flow-list {
margin: 0;
padding-left: 20px;
}
.flow-list.flow-list-number {
padding-left: 22px;
}
.flow-list li {
margin: 8px 0;
line-height: 1.6;
}
.flow-list li strong {
color: #0f766e;
}
.hl {
background: #fef08a;
color: #1f2937;
padding: 0 4px;
border-radius: 4px;
font-weight: 700;
}
.hl-soft {
background: #dbeafe;
color: #0f172a;
padding: 0 4px;
border-radius: 4px;
}
</style>

<div class="chapter-shell">

<div class="chapter-note"><strong>Interview lens:</strong> Focus on scalability tradeoffs, bottleneck identification, and realistic design constraints in design consistent hashing.</div>

To achieve **horizontal scaling**, it is important to distribute requests/data efficiently and evenly across servers. **Consistent hashing** is a commonly used technique to achieve this goal. But first, let us take an in-depth look at the problem.

The rehashing problem If you have n  cache servers, a common way to balance the load is to use the following hash method:

serverIndex = hash(key) % N, where N is the size of the server pool.

Let us use an example to illustrate how it works. As shown in Table 5-1, we have 4 servers and 8 string keys with their hashes.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-001.jpg" alt="Chapter 5 figure 1" /></p>

To fetch the server where a key is stored, we perform the modular operation f(key) % 4. For instance, hash(key0) % 4 = 1 means a client must contact server 1 to fetch the cached data. Figure 5-1 shows the distribution of keys based on Table 5-1.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-002.jpg" alt="Chapter 5 figure 2" /></p>

This approach works well when the size of the server pool is fixed, and the data distribution is even. However, problems arise when new servers are added, or existing servers are removed. For example, if server 1 goes offline, the size of the server pool becomes 3. Using the same hash function, we get the same hash value for a key. But applying modular operation gives us different server indexes because the number of servers is reduced by 1. We get the results as shown in Table 5-2 by applying hash % 3:

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-003.jpg" alt="Chapter 5 figure 3" /></p>

Figure 5-2 shows the new distribution of keys based on Table 5-2.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-004.jpg" alt="Chapter 5 figure 4" /></p>

As shown in Figure 5-2, most keys are redistributed, not just the ones originally stored in the offline server (server 1). This means that when server 1 goes offline, most cache clients will connect to the wrong servers to fetch data. This causes a storm of cache misses. Consistent hashing is an effective technique to mitigate this problem.

Consistent hashing Quoted from Wikipedia: "Consistent hashing is a special kind of hashing such that when a hash table is re-sized and consistent hashing is used, only k/n  keys need to be remapped on average, where k is the number of keys, and n is the number of slots. In contrast, in most traditional hash tables, a change in the number of array slots causes nearly all keys to be remapped [1]”.

Hash space and hash ring Now we understand the definition of consistent hashing, let us find out how it works. Assume SHA-1 is used as the hash function f, and the output range of the hash function is: x0, x1, x2, x3, …, xn. In cryptography, SHA-1’s hash space goes from 0 to 2^160 - 1. That means x0 corresponds to 0, xn corresponds to 2^160 – 1, and all the other hash values in the middle fall between 0 and 2^160 - 1. Figure 5-3 shows the hash space.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-005.jpg" alt="Chapter 5 figure 5" /></p>

By collecting both ends, we get a hash ring as shown in Figure 5-4:

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-006.jpg" alt="Chapter 5 figure 6" /></p>

Hash servers Using the same hash function f, we map servers based on server IP or name onto the ring. Figure 5-5 shows that 4 servers are mapped on the hash ring.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-007.jpg" alt="Chapter 5 figure 7" /></p>

Hash keys One thing worth mentioning is that hash function used here is different from the one in “the rehashing problem,” and there is no modular operation. As shown in Figure 5-6, 4 cache keys (key0, key1, key2, and key3) are hashed onto the hash ring

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-008.jpg" alt="Chapter 5 figure 8" /></p>

### Server lookup

To determine which server a key is stored on, we go clockwise from the key position on the ring until a server is found. Figure 5-7 explains this process. Going clockwise, key0  is stored on server 0; key1 is stored on server 1; key2 is stored on server 2 and key3 is stored on server 3.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-009.jpg" alt="Chapter 5 figure 9" /></p>

Add a server Using the logic described above, adding a new server will only require redistribution of a fraction of keys.

In Figure 5-8, after a new server 4 is added, only key0 needs to be redistributed. k1, k2, and k3 remain on the same servers. Let us take a close look at the logic. Before server 4 is added, key0 is stored on server 0. Now, key0 will be stored on server 4 because server 4 is the first server it encounters by going clockwise from key0’s position on the ring. The other keys are not redistributed based on consistent hashing algorithm.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-010.jpg" alt="Chapter 5 figure 10" /></p>

Remove a server When a server is removed, only a small fraction of keys require redistribution with consistent hashing. In Figure 5-9, when server 1 is removed, only key1 must be remapped to server 2. The rest of the keys are unaffected.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-011.jpg" alt="Chapter 5 figure 11" /></p>

Two issues in the basic approach The consistent hashing algorithm was introduced by Karger et al. at MIT [1]. The basic steps are: • Map servers and keys on to the ring using a uniformly distributed hash function. • To find out which server a key is mapped to, go clockwise from the key position until the first server on the ring is found.

Two problems are identified with this approach. First, it is impossible to keep the same size of partitions on the ring for all servers considering a server can be added or removed. A partition is the hash space between adjacent servers. It is possible that the size of the partitions on the ring assigned to each server is very small or fairly large. In Figure 5-10, if s1 is removed, s2’s partition (highlighted with the bidirectional arrows) is twice as large as s0 and s3’s partition.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-012.jpg" alt="Chapter 5 figure 12" /></p>

Second, it is possible to have a non-uniform key distribution on the ring. For instance, if servers are mapped to positions listed in Figure 5-11, most of the keys are stored on server 2. However, server 1 and server 3 have no data.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-013.jpg" alt="Chapter 5 figure 13" /></p>

A technique called virtual nodes or replicas is used to solve these problems.

Virtual nodes A virtual node refers to the real node, and each server is represented by multiple virtual nodes on the ring. In Figure 5-12, both server 0 and server 1 have 3 virtual nodes. The 3 is

arbitrarily chosen; and in real-world systems, the number of virtual nodes is much larger. Instead of using s0, we have s0_0, s0_1, and s0_2 to represent server 0 on the ring. Similarly, s1_0, s1_1, and s1_2 represent server 1 on the ring. With virtual nodes, each server is responsible for multiple partitions. Partitions (edges) with label s0 are managed by server 0. On the other hand, partitions with label s1 are managed by server 1.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-014.jpg" alt="Chapter 5 figure 14" /></p>

To find which server a key is stored on, we go clockwise from the key’s location and find the first virtual node encountered on the ring. In Figure 5-13, to find out which server k0 is stored on, we go clockwise from k0’s location and find virtual node s1_1, which refers to server 1.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-015.jpg" alt="Chapter 5 figure 15" /></p>

As the number of virtual nodes increases, the distribution of keys becomes more balanced. This is because the standard deviation gets smaller with more virtual nodes, leading to balanced data distribution. Standard deviation measures how data are spread out. The outcome of an experiment carried out by online research [2] shows that with one or two hundred virtual nodes, the standard deviation is between 5% (200 virtual nodes) and 10% (100 virtual nodes) of the mean. The standard deviation will be smaller when we increase the number of virtual nodes. However, more spaces are needed to store data about virtual nodes. This is a tradeoff, and we can tune the number of virtual nodes to fit our system requirements.

Find affected keys When a server is added or removed, a fraction of data needs to be redistributed. How can we find the affected range to redistribute the keys?

In Figure 5-14, server 4 is added onto the ring. The affected range starts from s4 (newly added node) and moves anticlockwise around the ring until a server is found (s3). Thus, keys located between s3 and s4 need to be redistributed to s4.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-016.jpg" alt="Chapter 5 figure 16" /></p>

When a server (s1) is removed as shown in Figure 5-15, the affected range starts from s1 (removed node) and moves anticlockwise around the ring until a server is found (s0). Thus, keys located between s0 and s1 must be redistributed to s2.

<p align="center"><img src="inline_images/chapter-05/chapter-05-img-017.jpg" alt="Chapter 5 figure 17" /></p>

Wrap up In this chapter, we had an in-depth discussion about consistent hashing, including why it is needed and how it works. The benefits of consistent hashing include: • Minimized keys are redistributed when servers are added or removed. • It is easy to scale horizontally because data are more evenly distributed. • Mitigate hotspot key problem. Excessive access to a specific shard could cause server overload. Imagine data for Katy Perry, Justin Bieber, and Lady Gaga all end up on the same shard. Consistent hashing helps to mitigate the problem by distributing the data more evenly.

Consistent hashing is widely used in real-world systems, including some notable ones: • Partitioning component of Amazon’s Dynamo database [3] • Data partitioning across the cluster in Apache Cassandra [4] • Discord chat application [5] • Akamai content delivery network [6] • Maglev network **load balancer** [7]

Congratulations on getting this far! Now give yourself a pat on the back. Good job!

## Reference materials

[1] Consistent hashing: https://en.wikipedia.org/wiki/Consistent_hashing [2] Consistent Hashing: https://tom-e-white.com/2007/11/consistent-hashing.html [3] Dynamo: Amazon’s Highly Available Key-value Store: https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf [4] Cassandra - A Decentralized Structured Storage System: **http**://www.cs.cornell.edu/Projects/ladis2009/papers/Lakshman-ladis2009.PDF [5] How Discord Scaled Elixir to 5,000,000 Concurrent Users: https://blog.discord.com/scaling-elixir-f9b8e1e7c29b [6] CS168: The Modern Algorithmic Toolbox Lecture #1: Introduction and Consistent Hashing: http://theory.stanford.edu/~tim/s16/l/l1.pdf [7] Maglev: A Fast and Reliable Software Network Load Balancer: https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/44824.pdf

</div>
