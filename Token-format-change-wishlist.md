**Token**
1. **Shared seal dictionary:** each distinct seal is stored once per token and referenced by index. (30..60% token size reduction; more when replacing node id-s with signer bitmap)
2. **Replaceable proofs:** what a transition commits to (source, transfer, data) is fixed, and its inclusion proof is swappable evidence. That allows refreshing, re-consolidating or compacting a proof without re-signing.
3. **Compaction across splits and joins:** a split commits to its source and its transfers, and the history can then be restated compactly.
4. **Compacted-history record:** a commitment to the state after the compacted transitions, plus a proof tagged with its proof system (for example a STARK). Joins and bridging could require compaction first.
5. **Migration transition:** restates an old-format token in the new format.
6. **Size header first:** format version, number of transitions, total bytes, deepest proof path, and the epochs and seals referenced. Verifiers can then meter the work before parsing. (EVM optimization)
7. **Explicit value fields:** amounts per coin type, so value conservation in fungible splits and joins is checkable without app-specific parsing. (EVM optimization)
8. **Detachable data:** the token commits to a data hash, and the data itself is carried optionally.
9. **Burn-to-bridge transition type:** destination chain, recipient commitment and amount, so a bridge needs no predicate parsing. (EVM optimization)
9. **Bare mint:** skip unicity mint tx whenever a self-contained unique proof of valid mint (the reason with some extra meta-data) is available. Example: bridging: lock proof with committed owner and token id makes mint tx redundant and removes slot blocking risk; example 2: split tx. _creation needs a unique authenticated origin; spending needs single-spend certification_ [#1257](https://github.com/ristik/bft-core/issues/1257)
10. **Algorithm tags:** signature, hash and predicate algorithm identifiers, for post-quantum readiness. (I'd prefer adding a new version of encapsulating structure instead)

**Inclusion proof**

12. **Partition and shard configuration per inclusion proof:** each proof states its partition and shard-configuration version, with the shard worked out from the state ID. That covers partition rollover and shard splits during a token's life.
12. **Partition ID at mint:** the starting point of the token's aggregation lineage. (now hardcoded 7)
13. **Multi-proofs:** proofs against the same tree root share their upper path. (marginal improvement if not too many txs in token)
14. **Lighter proof type:** timestamp-only, with an ephemeral tree. (at the token format level, 11. and 12. above is enough)

**Certificate (UC, unicity tree, input record)**

16. **Self-describing input record:** adds partition, shard, shard-configuration hash and aggregator metadata (tree root, layout version, state-ID format) inside what is signed. (e.g. to distinguish ephemeral time-stamping tree)
16. **Simplify round and time model:** (todo: some duplication beyond what we need for time-based predicates, no guarantees that core round numbers are smooth across epoch change,..?)
17. **Signed part separated from carried evidence:** seal dictionary and deduplication.

**Seal**

19. **Trust-base entry ID in the seal:** names the exact committee or quorum definition, not only the epoch number.
19. **Signature-scheme tag and signer bitmap:** room for one aggregated BLS signature (makes sense >25 root nodes) and other algorithms.
20. **Message-type domain tags:** no signed object can be replayed as another kind.
21. **Optional reserved field for a commitment to past roots:** for example a Merkle Mountain Range based accumulator. (won't implement, UC consolidation replaces it, but why not be prepared)

**Trust base**

23. **Signed history:** each entry is signed by the outgoing committee, with explicit weights and threshold, and references the previous entry's ID. Implemented by PoS work, not in upstream.
23. **One epoch change handoff object:** covers the new committee, its activation round and the previous entry's ID, and serves SDKs, the EVM and aggregators alike. (currently 4 objects: 1) Root handoff records (Prepare, Freeze, the commit H and ack), 2) Trust Base entry 3) Shard config records for aggregators 4) EVM control records (closure, retirement etc) 5) JSON trustbase for old SDKs.)

**Everywhere**

25. **One canonical encoding:** deterministic CBOR with a version tag at the top of each structure, and lengths and counts before content. (root votes, hash chains, signed CBOR maps etc)