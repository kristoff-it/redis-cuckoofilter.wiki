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
through the wire or have to come up with your own fingerprinting
function to use with Bloom.
- Hard error rates:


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
- Degradability: 
