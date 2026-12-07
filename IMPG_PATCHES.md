# impg patches to syng

This fork of [richarddurbin/syng](https://github.com/richarddurbin/syng) carries
impg-specific patches on its `main` branch, which the impg submodule pins.
Keep this file current as patches are added, removed, or upstreamed.

The `impg-integration` branch is older: it is an ancestor of `main` and holds
only the first patches. Do not force-push `main`.

## Current patches (on `main`, newest last)

### `23b6547` — add impg FFI helper wrappers for static-inline functions

Exposes static-inline functions from syng headers so Rust FFI can call them.
Lives entirely in `impg_syng_helpers.c` — no changes to upstream files. Safe to
leave as-is; purely additive. Could be upstreamed as `impg_ffi_helpers.c` if
desired.

### `1dbfd58` — feat: add impg_syng_suppress_debug helper for FFI

Adds a runtime toggle to silence the C `printf` debug output from
`syngBWTnext` et al. Lives in `impg_syng_helpers.c`. Additive, no upstream file
changes.

### local — keep syng GBWT load diagnostics off stdout

Redirects `syngBWTread`'s "read GBWT..." diagnostic and `timeUpdate` summary
from stdout to stderr. impg streams BED/GFA/FASTA query results on stdout, so
native diagnostics must not be mixed into machine-readable output.

### `ce46949` — fix: hash REMOVED sentinel collides with hashInt(1)

**Genuine upstream bug.** Patches `hash.c` line 98.

The original code:
```c
REMOVED = hashInt((I64MAX-1)^I64MAX) ;
```
simplifies to `REMOVED = hashInt(1) = I64MAX - 1`, which is a perfectly
legitimate hash of the integer key `1`. With this sentinel, every
`hashAdd(h, hashInt(1), ...)` call treated the slot as REMOVED and assigned a
fresh index each time, so `startCount(sb, 1, true)` always returned 0 instead
of incrementing. Two `syngBWTpathStartNew(gbwt, 1)` calls would both get
`jLast=0` and collide.

This breaks any syng index built from scratch whenever the very first k-mer
added to the kmer hash ends up as a GBWT start node (which is almost always —
the first sequence's first syncmer gets `kmer_index = 1`). Silent at build
time; crashes at query time as:
```
FATAL ERROR: syngBWTpathStartOld startNode 1 count 0 >= startCount 0
```

Our patch uses a middle-of-range sentinel:
```c
REMOVED.i = 0x4000000000000000LL ;
```
This corresponds to `hashInt(0x3FFFFFFFFFFFFFFF)`, an impractically large key
that no real syng workload will ever use. All existing tests pass, and the
yeast235 pangenome (235 genomes, byte-identical chrIII across samples) now
builds and queries correctly.

**Should be upstreamed.** Reproducer: build a syng index with any two
byte-identical sequences, then query the first one — crashes at the C layer.
The impg test suite has both FFI-level and CLI-level regression tests
(`tests/test_syng_startcount.rs` and
`tests/test_syng_integration.rs::test_syng_identical_sequences_build_and_query`).

### local — make process-global mutable state safe under concurrent queries

`SyngIndex` and `SyngMatcher` are `unsafe impl Send + Sync`, and impg queries
them from Rayon worker threads. Several C translation units kept mutable
*static* state that those concurrent paths write:

| File | State | Fix |
| :--- | :--- | :--- |
| `utils.c` | `totalAllocated`, `maxAllocated`, `rOld`/`rFirst`, `tOld`/`tFirst` | `_Thread_local` |
| `hash.c` | `nCreated`, `nDestroyed`, `nAdded`, `nBounced`, `nFound`, `nNotFound` | `_Thread_local` |
| `array.c` | `totalAllocatedMemory`, `totalNumberCreated`, `totalNumberActive`, `reportArray` | `_Thread_local` |
| `rskip.c` | `static U64 rng` in `randomDepth` | `_Thread_local` |
| `syngbwt3.c` | `rsWrite` scratch pointers `iSym`/`runLen`/`size` | `_Thread_local` |
| `syngbwt3.c`, `syng.c`, `impg_syng_helpers.c` | `pathCount` | `__atomic_*` builtins |
| `ONElib.c` | `HIST` (read by the `qsort` comparator `HSORT`), `nAlloc`, `totalAlloc` | `_Thread_local` |
| `ONElib.c` | `isFirst` guarding the `sizeof` checks at file open | `_Static_assert`, flag removed |
| `syngbwt3.c`, `rskip.c` | `callCount` in `syngBWTadd`, `rebuildAddLinear`, `addDirect` | `_Thread_local` |
| `utils.c` | `isFirst` in `timeUpdate` | `_Thread_local`, same storage as `rOld`/`tOld` |
| `utils.c` | `setlocale` on every `timeUpdate` call | `pthread_once` |
| `hash.c` | `REMOVED`, assigned on every `hashCreate` | `static const` with a constant initializer |
| `array.c` | `isFirst` in `uArrayCreate` | `_Thread_local` |

Two groups of symptoms:

1. **Counters** (`utils.c`, `hash.c`, `array.c`, `rskip.c`) are diagnostics only,
   so a lost update costs a wrong number in a report. They are still undefined
   behavior, and LLVM is free to miscompile the surrounding loop. The RNG in
   `rskip.c` was already documented as per-thread, so `_Thread_local` is the
   intended semantics.
2. **Correctness** (`rsWrite`, `pathCount`):
   - `rsWrite` frees and reallocates its `static I64 *iSym, *runLen` scratch
     buffers. Two `SyngIndex` saves running at once — the normal case for the
     `syng-local:<window>` partitioned pipeline — hit a double free or a
     use-after-free on the second writer.
   - `pathCount` is read by `syngBWTnext` / `syngBWTmatch` as a debug gate. `impg_syng_suppress_debug` wrote it during queries, and in the files impg compiles it is the only writer (the increment in `syng.c` is in the standalone `main`). These accesses now use the GCC/clang builtins `__atomic_load_n` / `__atomic_fetch_add` / `__atomic_store_n`.
   - `HIST` in `ONElib.c` was repointed by every `vcCreateCodec` while another thread's `qsort` read it, so two ONE files written at once sorted a code table by the other file's histogram.

`timeUpdate` prints nothing on a thread's first call and the deltas since that thread's previous call afterwards.

Replacing the C statics with `_Thread_local` changes `hashStats()` /
`arrayReport()` to report only the calling thread's totals. Nothing in impg
reads those reports, so this only affects ad-hoc C-level debugging.

**Should be upstreamed.** Reproducer: build two syng indices concurrently in one
process (or run `impg partition` with `--gfa-engine syng-local:<window>`), or run
any multi-threaded syng query under ThreadSanitizer.

### local — no phantom path when an edge longer than 65535 bp creates a node

Fixes `nodeCreateOnePath` in `syngbwt3.c` (added by `dc18190`). A simple node side stores its
offset in a `U16`, so an edge longer than 65535 bp makes that side an Rskip when the node is
created. `dc18190` gave that Rskip one run and a directory count of 1, and set the count of the
other side to 1. That records a second path in the opposite direction that never existed. Its
rank shift then travels along the path to the next junction node, where the build dies with
`FATAL ERROR: syngBWTadd -ve output retVal -3` (`RS_ERROR_INDEX_OVERFLOW`), or the GBWT walks
the wrong nodes without any error. Now each side gets only the path that created the node: the
side it enters by gets a directory count, the side it leaves by gets a run.

In a random test (2,000 graphs, 30 sequences each, added forward and reverse as impg does,
5 nodes, edge offsets 10, 20 or 70,000 bp), the old code crashed on 59 graphs and walked wrong
on 944. The fixed code walked all 2,000 correctly. With offsets of 10 and 20 bp only, both
versions walked all 2,000 correctly. The smallest crash is one sequence with syncmers 2, 1, 2, 1
at positions 0, 20, 70,020 and 70,040 (`tests/test_syng_startcount.rs`
`test_long_edge_paths_walk_back_exactly` in impg). Seen on HPRC release 2 NA20346: hap1 has 3
edges longer than 65535 bp, and adding one hap2 contig after it crashed.

**Should be upstreamed** together with `dc18190`.

### local — 64-bit kmer hash sizes, guarded `syngBWTmatchStart`, no stdout print in `syngBWTmatch`

`kmerhash.c` shifted an `int` 1 by the table dimension (`1 << kh->dim`) in `kmerHashCreate`,
`doubleTable`, `kmerHashWriteOneFile` and `kmerHashReadOneFile`. The table reaches dimension 31
at about 322M distinct syncmers (0.3 x 2^30), where the shift is undefined: the write loop got a
negative size and wrote no locations, and the mask lost its high bits. Now the shifts are 64-bit.
`syngBWTmatchStart` read the node without the bounds check `syngBWTmatch` has, and called
`rsDirSum` on a NULL run-length for a node no path enters; now it dies on an out-of-range node
and returns a count of 0 for an empty one. `syngBWTmatch` printed "MATCH at %d node empty!" on
stdout, where impg writes BED, PAF and GFA; the false return is the signal, so the print is gone.

**Should be upstreamed.**

### local — closed syncmers use the last k-mer of the sequence

`syncmerIterator` and `syncmerNext` advanced the hash and then stopped when the sequence was
consumed, so the hash of the last k-mer was dropped: a syncmer whose window ends at the last base
was never selected, while one that starts at base 0 was. With syng's window of `w+1` k-mers
(syng.c, syngmap.c) the window spans the whole `w+k` syncmer, so the two strands of a sequence then
differ at its ends. On 2000 random 1 kb sequences with k 8 and window 56, a sequence and its
reverse complement selected 80 and 83 different canonical syncmers in 159 sequences; now they
select the same ones. The loops now stop before advancing, and the length check allows a sequence
of exactly one window (`w+k-1` bases). With a window of `w` k-mers the one syncmer added at the
end extends past the sequence, so the `w+k` syncmers that fit are unchanged.

**Should be upstreamed.**

## Upstream commits after the merge base `b659846`

`main` does not merge `upstream/main`. On 2026-12-06 we reviewed the 10 upstream commits up to
`5cc7703` (2026-10-13) and cherry-picked only the one that changes what impg runs. impg compiles
the files listed in its `build.rs`, and its binary links this `ONElib.c`, not the copy in
onecode-rs, so `ONElib.c` changes also apply to the `.1aln` files impg reads.

Ported:

- `9d2083a` support TMPDIR. `oneSchemaCreateFromText` and `oneSchemaCreateFromFile` wrote their
  temporary schema files to `/tmp` even when `TMPDIR` was set, and impg creates a schema for every
  ONE file it opens. The code is unchanged; only the HISTORY comment differs, because upstream's
  lists `4c8ce85`, which we did not port.

Not ported:

| Commit | File | Why not |
| :--- | :--- | :--- |
| `4c8ce85` I64 list lengths | `ONElib.c` | Fails only for one list line of 2^28 bytes or more. impg writes khash lists in chunks of 2^22 integers (32 MiB) and 2^27 bp, and the longest GBWT run list on yeast11 has 131 entries. |
| `a6aa2ba` + `80784ab` | `rskip.c` | Net code under impg's defines: `RSKIP_SEARCH_COUNT` counters (not defined), `DEBUG`-gated checks (`DEBUG` is 0 and `callCount` starts at 1), and a `.count` to `.sum` change that `80784ab` reverts. |
| `3c8a9ce` file of file names | `syng.c` | impg does not compile `syng.c`. |
| `f114b2b` | `syngbwt3.c` | Only code under `#ifdef RSKIP_SEARCH_COUNT`. |
| `a4c39c7` | `syngmap.c` | impg does not compile `syngmap.c`. |
| `28050a1` hExplore | `seqhash.c` | Only a `main` under `#ifdef H_EXPLORE`. |
| `a4ed6ba` edge count > U16MAX | `syngbwt3.c` | `dc18190` already has the `!inNrun` read fix, and also handles a single edge with offset or count above 65535 and no runs. The extra `else if (inN > 0)` guard covers a node with one empty side, which impg indexes do not contain. |
| `5cc7703` OpenRead endings | `ONElib.c` | Changes only a path that does not exist as given, or `nthreads > 1`. impg checks that `.1gbwt` and `.1khash` exist before opening them, and every caller in impg, fastga-rs and syng's compiled files passes 1 thread. |

## Workflow for syncing upstream changes

The block below merges all of upstream. Since the review above we cherry-pick per commit instead,
on a branch with a PR.

```bash
cd vendor/syng
git fetch origin               # origin = pangenome/syng
git fetch upstream             # add upstream = richarddurbin/syng if needed
git checkout main
git merge upstream/main        # may need to resolve conflicts in hash.c
git push origin main
```

Then in impg, bump the submodule pointer and commit.
