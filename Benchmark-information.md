# Sample Benchmarks

### Summary

The benchmarks measure the performance of a `usize` key with a `usize` value for accesses into the Bitmap Trie versus the stock std Rust HashMap.

The benchmark functions are designed to cover access patterns from highly local to highly random and sparsely distributed.

These single-threaded sample [benchmarks](https://github.com/pliniker/bitmaptrie-rs/blob/master/benches/lib.rs) were run on an 8-core 3.6GHz Intel E3-1271.

The HashMap remains faster for spatially sparse, random key accesses but the Bitmap Trie excels with spatially dense and sequential key accesses while retaining support for sparse, random access.

Enabling popcnt on this CPU brings the spatially distributed accesses (in terms of key value) of the `*_insert_randoms_*` benchmarks closer to the HashMap performance, while the already-performant spatially sequential access improves proportionally even more.

In summary, as a sparse vector where data is clustered, the Bitmap Trie is a good choice, especially on CPUs with the popcnt instruction.

### Standard Compilation

Using llvm intrinsic for popcnt, running `cargo bench`:

```
running 15 tests
test bench::bench_hashmap_crud                  ... bench:     800,287 ns/iter (+/- 44,043)
test bench::bench_hashmap_insert_randoms_dense  ... bench:   1,650,341 ns/iter (+/- 229,760)
test bench::bench_hashmap_insert_randoms_sparse ... bench:   1,638,822 ns/iter (+/- 193,544)
test bench::bench_hashmap_insert_repeat         ... bench:     306,175 ns/iter (+/- 11,876)
test bench::bench_hashmap_insert_sequence       ... bench:   1,589,613 ns/iter (+/- 59,269)
test bench::bench_hashmap_iter_dense            ... bench:     100,899 ns/iter (+/- 3,570)
test bench::bench_hashmap_iter_seq              ... bench:     101,591 ns/iter (+/- 4,657)
test bench::bench_trie_crud                     ... bench:   2,445,613 ns/iter (+/- 158,191)
test bench::bench_trie_insert_randoms_dense     ... bench:   2,057,116 ns/iter (+/- 114,655)
test bench::bench_trie_insert_randoms_sparse    ... bench:   3,208,144 ns/iter (+/- 270,412)
test bench::bench_trie_insert_repeat            ... bench:     173,999 ns/iter (+/- 7,364)
test bench::bench_trie_insert_sequence          ... bench:     392,339 ns/iter (+/- 13,575)
test bench::bench_trie_iter_dense               ... bench:     215,239 ns/iter (+/- 8,388)
test bench::bench_trie_iter_seq                 ... bench:      77,430 ns/iter (+/- 2,957)
test bench::bench_trie_multicache_crud          ... bench:   2,610,620 ns/iter (+/- 93,071)

test result: ok. 0 passed; 0 failed; 0 ignored; 15 measured
```

### Native Optimized Compilation

With native popcnt instruction.

```
running 15 tests
test bench::bench_hashmap_crud                  ... bench:     790,739 ns/iter (+/- 46,725)
test bench::bench_hashmap_insert_randoms_dense  ... bench:   1,620,653 ns/iter (+/- 194,017)
test bench::bench_hashmap_insert_randoms_sparse ... bench:   1,627,137 ns/iter (+/- 235,966)
test bench::bench_hashmap_insert_repeat         ... bench:     312,309 ns/iter (+/- 12,255)
test bench::bench_hashmap_insert_sequence       ... bench:   1,570,723 ns/iter (+/- 72,510)
test bench::bench_hashmap_iter_dense            ... bench:     101,391 ns/iter (+/- 3,818)
test bench::bench_hashmap_iter_seq              ... bench:     100,489 ns/iter (+/- 3,863)
test bench::bench_trie_crud                     ... bench:   2,006,162 ns/iter (+/- 60,831)
test bench::bench_trie_insert_randoms_dense     ... bench:   1,726,908 ns/iter (+/- 58,479)
test bench::bench_trie_insert_randoms_sparse    ... bench:   2,864,609 ns/iter (+/- 1,531,003)
test bench::bench_trie_insert_repeat            ... bench:     118,149 ns/iter (+/- 21,625)
test bench::bench_trie_insert_sequence          ... bench:     267,873 ns/iter (+/- 163,665)
test bench::bench_trie_iter_dense               ... bench:     199,937 ns/iter (+/- 19,873)
test bench::bench_trie_iter_seq                 ... bench:      71,424 ns/iter (+/- 1,698)
test bench::bench_trie_multicache_crud          ... bench:   2,109,023 ns/iter (+/- 59,881)

test result: ok. 0 passed; 0 failed; 0 ignored; 15 measured
```

The recompile command line after the initial `cargo bench`:

```
rustc benches/lib.rs --crate-name lib --crate-type bin -C target-feature=+popcnt -C target-feature=+lzcnt -C target-cpu=native -C opt-level=3 -g --test -C metadata=ca43229eb2f83da2 -C extra-filename=-ca43229eb2f83da2 --out-dir /home/pliniker/src/bitmaptrie-rs/target/release --emit=dep-info,link -L dependency=/home/pliniker/src/bitmaptrie-rs/target/release -L dependency=/home/pliniker/src/bitmaptrie-rs/target/release/deps --extern rand=/home/pliniker/src/bitmaptrie-rs/target/release/deps/librand-12e778fcd5eb28e9.rlib --extern bitmaptrie=/home/pliniker/src/bitmaptrie-rs/target/release/libbitmaptrie.rlib

rustc src/lib.rs --crate-name bitmaptrie --crate-type lib -C target-feature=+popcnt -C target-feature=+lzcnt -C target-cpu=native -C opt-level=3 -g --test -C metadata=2fe60d532aac80b4 -C extra-filename=-2fe60d532aac80b4 --out-dir /home/pliniker/src/bitmaptrie-rs/target/release --emit=dep-info,link -L dependency=/home/pliniker/src/bitmaptrie-rs/target/release -L dependency=/home/pliniker/src/bitmaptrie-rs/target/release/deps --extern rand=/home/pliniker/src/bitmaptrie-rs/target/release/deps/librand-12e778fcd5eb28e9.rlib
```

### Other Possible Benchmarks

Comparison with Vec is appropriate: it is safe to say that Vec will likely be up to an order of magnitude or two faster but cannot reasonably accomodate sparse data.