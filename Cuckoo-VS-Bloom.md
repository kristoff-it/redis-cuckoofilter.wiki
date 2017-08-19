Cuckoo filters VS Bloom Filters
===============================
(work in progress)

Why choose Cuckoo over Bloom
----------------------------
- **Faster `CHECK`**: 
Bloom requires more hashes and more sparse memory access 
than Cuckoo which requires only 2 hashes and (generally)
2 word-aligned reads.
- **Deletion of items**:
Bloom filter implementations might not include this 
extension and it will result in a far worse memory-performance
tradeoff than using Cuckoo.
- **Hashing-function agnosticism**:
Especially in the remote-server case this is pretty good to have,
as it frees you from the choice of either sending a lot of bytes
through the wire.
- **Reliable error rates**:
If staying under a specific error rate is important to your 
application and you would prefer hard failure over degradation
of performance (potentially relevant for distributed systems),
with Cuckoo filters you can choose a filter size and a 
fingerprint size to set the maximum error rate under a defined
threshold.

Why choose Bloom over Cuckoo
----------------------------
- **Faster `ADD`**:
Cuckoo filters are more memory-efficient because they have
the ability of shuffling items around as more are added to 
the filter, which also implies that as the filter gets filled
new insertions will need to shuffle progressively more items,
degrading insertion performance.
- **Composability**:
If you have multiple Bloom filters you can *sum* them together
very easily. This kind of operations is not possible the same 
way with Cuckoo filters.
- **Degradability**: 
If you undersize a Bloom filter, it will still be able to hold
more items than it was supposed originally to, degrading its 
false positive rate. This means you won't have to worry about
a procedure to recover in case you "overflow" your original 
estimate, as long as you are ok with having a higher error rate.
Cuckoo filters are on the opposite side of the spectrum in this
regard, meaning that you will get a hard error in case of 
overfilling but in exchange the max error rate is more reliable.

