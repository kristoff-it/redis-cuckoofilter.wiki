Choosing the Correct Settings
=========================
What follows is a short guide to help you choose the best settings for your application.
If you need further information please consult the original paper.

First of all, pick the a correct filter size
--------------------------------------------
Since Cuckoo Filters can incur in a failure state when they get too full, you need to know in advance an upper estimate of how many items you're going to put in. In the original paper Cuckoo filters have been shown to sustain a 95% fill rate but it's a good idea not to get too close to that limit (unless you are willing to put in place a recovery procedure for when an insert fails).

Redis Cuckoofilter has 3 possible settings for fingerprint size and various filter sizes you can choose from (all of which are powers of 2 for performance reasons). With `fpsize` set to `1` the filter size is also the max number of elements that you can fit inside (ie a `64K` filter will hold 65536 items max). With bigger `fpsize` values you have to divide the filter size by how big each fingerprint is to get the capacity of the filter (ie a `128K` filter with `fpsize` set to `2` will still hold 65535 items).

**It's worth noting that the error rate for a Cuckoo filter starts at 0 when empty, and grows up to a maximum value (which can be computed with a formula) when full.**

Fingerprint sizes and corresponding error rates
-----------------------------------------------

| FPSIZE | ERROR RATE   | ERROR RATE % | _BUCKET SIZE_ |
|--------|--------------|--------------|---------------|
| 1      | 0.03         | 3%           | _4_           |
| 2      | 0.0001       | 0.01%        | _4_           |
| 4      | 0.0000000009 | 0.00000009%  | _2_           |

About bucket size
-----------------
Bucket size is not a parameter that users can set for a filter and is included in the previous table just for clarity.
The choice of bucket size has been fixed inside the code for performance reasons.

Redis' main bottlenecks are connection speed and memory bandwidth. The first bottleneck is addressed by making the interfaces of this module accept a {hash, fprint} tuple instead of the full item, while the second is addressed by making sure that the code makes parsimonious use of memory.

For this reason each bucket is word of half-word aligned and a `CF.CHECK` request is resolved in a maximum of 2 memory reads (1 read per bucket, 2 possible buckets per item).
This means that filters with `fpsize` equal to `4` have only 2 items per bucket so that a single word-aligned read can fetch a full bucket.