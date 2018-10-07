In Table 2-5 of the [optimization manual](https://software.intel.com/en-us/download/intel-64-and-ia-32-architectures-optimization-reference-manual), Intel quotes their L2 cache as having 64 bytes "Peak Bandwidth" and ~29 bytes "Sustained Bandwidth", for Skylake client:

[[/images/intel-SKL-l2.png|Intel Optimization Manual Table 2-5]]

Past version of this document only included the 64-byte bandwidth figure, but this led to some [complaints](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/532346) that this figure wasn't achievable. Indeed, just because 64 bytes can travel between the L1 and L2 every cycle, doesn't mean you can get 64 bytes _into registers_ every cycle so you can operate on them! In this scenario the limitation is actually the L1D cache: it can't handle simultaneously servicing two 32-byte read requests from the core, and accepting a 64-line from the L2 cache<sup>1</sup>.

So the ~29 byte figure probably represents 1 cycle to accept a 64-byte line from the L2, and then 1 cycle to do the two 32-byte reads. That would lead to 32 bytes per cycle bandwidth and then you lose 3(ish) cycles get ~29 probably due to interference from the L2 streaming prefetcher.

We can test this with `./uarch-bench.sh --test-name=memory/bandwidth/*normal*` which just iterates linearly over the data, reading 32 bytes at a time (and adding together all the byte values using `vpaddb`):

```
vpaddb ymm0,ymm0,YMMWORD PTR [rcx]       ; cache line 0
vpaddb ymm1,ymm1,YMMWORD PTR [rcx+0x20]  ; cache line 0
vpaddb ymm0,ymm0,YMMWORD PTR [rcx+0x40]  ; cache line 1
vpaddb ymm1,ymm1,YMMWORD PTR [rcx+0x60]  ; cache line 1
vpaddb ymm0,ymm0,YMMWORD PTR [rcx+0x80]  ; cache line 2
vpaddb ymm1,ymm1,YMMWORD PTR [rcx+0xa0]  ; cache line 2
vpaddb ymm0,ymm0,YMMWORD PTR [rcx+0xc0]  ; cache line 3
; etc
```

We get results like:

```
** Running group memory/bandwidth : Linear AVX2 loads **
                               Benchmark    Cycles     Nanos
                  8-KiB linear bandwidth      1.02      0.39
                 16-KiB linear bandwidth      1.03      0.40
                 32-KiB linear bandwidth      1.17      0.45
                 54-KiB linear bandwidth      2.15      0.83
                 64-KiB linear bandwidth      2.08      0.80
                128-KiB linear bandwidth      2.07      0.80
                256-KiB linear bandwidth      2.11      0.81
                512-KiB linear bandwidth      3.60      1.39
```

The numbers above are all "per 64 byte cache line". So while the region is less than the 32 KiB L1 size we get about 1 cycle per line, exactly as expected since the Skylake has 2 load units. In the L2 range, we se an average about 2.1 cycles per line, which works out to ~30.5 bytes per cycle, or even slightly better than the sustained bandwidth published by Intel.

Let's turn off all the prefetchers with `wrmsr -a 0x1a4 "$((2#1111))"`, and try again:

```
** Running group memory/bandwidth : Linear AVX2 loads **
                               Benchmark    Cycles     Nanos
                  8-KiB linear bandwidth      1.02      0.39
                 16-KiB linear bandwidth      1.03      0.40
                 32-KiB linear bandwidth      1.16      0.45
                 54-KiB linear bandwidth      2.02      0.78
                 64-KiB linear bandwidth      2.01      0.78
                128-KiB linear bandwidth      2.00      0.77
                256-KiB linear bandwidth      2.01      0.77
                512-KiB linear bandwidth      4.18      1.61
```

Now for the 128 KiB size which fits squarely in L2 we have exactly 2.00 cycles per line, or 32 bytes/cycle. So we can pretty sure one of the prefetchers is competing with our accesses and incurring the ~5% slowdown (hint: it's the L2 streamer, which you can test by only turning of that one: `wrmsr -a 0x1a4 "$((2#0001))"`). From now on, we'll leave the prefetchers off, to better isolate the L1/L2 performance (at the end we'll return to this topic since we want to know what happens in the usual case the prefetchers are on).

Can we do better than one line every two cycles?

Our theory is that the L1D is the bottleneck: it takes 1 cycle to receive a line from L2, and 1 cycle to do the 2 reads of the new data from L1<sup>2</sup>. For example, you can find a [similar explanation here](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/782234#comment-1924592). Under this theory, even if we access each line once (only a single read), we'll still take more than a cycle per line. Let's try that with `./uarch-bench.sh --test-name=memory/load-parallel/parallel-load-128`:

```
** Running group memory/load-parallel : Parallel loads from fixed-size regions **
                               Benchmark    Cycles     Nanos
                   128-KiB parallel load      1.00      0.39
```

This benchmark performs a series of randomized loads<sup>3</sup>, one per cache line and reports the time per line. On Skylake client we get exactly 1.00 cycles per line. So in fact the L1D and L2 are capable of coordinating in such a way that the L1D is able to service a load request from the core, and accept the line from L2, all within a single cycle.






---

<sup>1</sup> ... and possibly also serving a tag check for a read that will miss and need to allocate a miss handling buffer (fill buffer).

<sup>2</sup> Of course the fill from L2 and the subsequent access of the data from L1 don't happen in back-to-back cycles: it takes a dozen or so cycles for the line to arrive from L2 so the associated reads will be satisfied man cycles after the initial request. In a loop with many reads however, you'll reach a steady state where you'll be receiving lines from some previous iteration and satisfying reads from some even earlier iteration, so we can kind of ignore the actual latencies for now: Intel CPUs have enough MLP to largely hide the L2 latency.

<sup>3</sup> In this case, "parallel" means that the loads do no depend on one another, so can potentially overlap in execution. `memcpy` is an example of obviously parallel loads (and stores), while pointer-chasing would be the poster-child for serial loads. In this way, we measure load throughput and not load latency.