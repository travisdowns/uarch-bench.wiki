Miscellaneous links that I'll probably want to read again in the future.

<!-- To update use:
cd ~/dev/uarch-bench.wiki/
gh-md-toc --no-backup Links.md
git add Links.md
git commit -m 'update toc'
git push
-->
<!--ts-->
   * [Memory](#memory)
      * [Caches](#caches)
      * [DRAM](#dram)
      * [L3/Superqueue](#l3superqueue)
      * [TLB/paging](#tlbpaging)
      * [Coherency Etc](#coherency-etc)
   * [ALU/Core](#alucore)
      * [Voltage](#voltage)
      * [Power](#power)
   * [Timing](#timing)
   * [Perf](#perf)

<!-- Added by: tdowns, at: Mon 14 Sep 2020 12:26:50 AM -03 -->

<!--te-->

# Memory

## Caches

[Cache behavior for all recent Intel](https://uops.info/cache.html) at uops.info.

## DRAM

[Detailed DDR4 stuff](https://www.systemverilog.io/ddr4-basics)

[DRAMA: Exploiting DRAM Addressing for Cross-CPU Attacks](https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_pessl.pdf) Description of physical -> DRAM mapping RE techniques, and results for many systems including Skylake DDR4. Uses a timing approach to find pairs of addresses that have a bank/row conflict. Associated [github repo](https://github.com/IAIK/drama) with the RE tool.

[Ulrich Drepper's What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)

[Sandy Bridge physical address to DRAM mapping](http://lackingrhoticity.blogspot.com/2015/05/how-physical-addresses-map-to-rows-and-banks.html) well described. Note that Ivy Bridge is apparently more complex in the channel mapping.

[Method for reverse engineering the physical-DRAM mapping](https://liulei-sys-inventor.github.io/files/pact140-liu-final.pdf) describes how to determine the DRAM bank mappings by searching for bank collisions via timing.

[Physical Address Decoding in Intel Xeon v3/v4 CPUs: A Supplemental Datasheet](https://os.itec.kit.edu/downloads/publ_2017_hillenbrand_xeon_decoding.pdf) describes the physical to DRAM mapping down to rank granularity (socket, channel, rank, but not finder). They use a combination of a linear DRAM mapping and the normal interleaved mapping for the same region of DRAM, and then write a token using one mapping and search for it with the other, allowing exact determination of the interleaving function w/o any dependence on timing.

## L3/Superqueue

[Detailed reverse engineering of the LLC/LC ring bus using contention](https://www.usenix.org/conference/usenixsecurity21/presentation/paccagnella).

Descripiton of how to map offcore traffic counters to specific locations on the die, and a bit about the types of busses that are involved:

https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/777530

Description of the physical address to slice mapping (see references) and a strategy to have slice-locality in the L3:

https://people.kth.se/~farshin/documents/slice-aware-eurosys19.pdf

Good description of the uncore and QPI linkes, including LLC. For Westmere but probably still relevant in many ways:

[Intel Technology Journal](https://www.intel.com/content/dam/www/public/us/en/documents/research/2010-vol14-iss-3-intel-technology-journal.pdf)

## TLB/paging

Reverse engineering of the intermediate paging caches: [Reverse Engineering Hardware Page Table Caches Using Side-Channel Attacks on the MMU](https://download.vusec.net/papers/revanc_ir-cs-77.pdf) and this similar set of slides: [https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-van_schaik.pdf](https://www.usenix.org/system/files/conference/usenixsecurity18/sec18-van_schaik.pdf).

## Coherency Etc

John McCalpin's description of how coherency works in KNL and Skylake-SP is excellent:

[Topology and Cache Coherence in Knights Landing and Skylake Xeon Processors](https://www.ixpug.org/documents/1524216121knl_skx_topology_coherence_2018-03-23.pptx)

[A list of all sorts of links](http://lastweek.io/notes/cache_coherence/) to coherency and caching info on Intel processors.

# ALU/Core

[The thesis **Combining static and dynamic approaches to model loop performance in HPC**](https://pdfs.semanticscholar.org/4665/1a6ae327dd5b29da854f2eb1cf48b2014a02.pdf) has lots of good stuff in the appendices A and B, including methodologies for measuring the little-known load matrix size.

## Branch Prediction

[BTB and branch throughput measurement on Cloudflare blog](https://blog.cloudflare.com/branch-predictor/)



## Voltage

[Skylake voltage](http://forum.notebookreview.com/threads/undervolting-e-g-skylake-in-linux.807953/) thread on notebook review.

[Underclock](https://github.com/mihic/linux-intel-undervolt) readme, including links to three tools that do the heavy lifting for you. 

## Power

Power and energy use. 

[Energy Efficiency Features of the Intel Skylake-SPProcessor and Their Impact on Performance](https://arxiv.org/pdf/1905.12468.pdf) shows that 512-bit xor power consumption depends significantly on the number of bits which are flipped and also less strongly on the number of 1 bits in the output.

[DGEMM performance is data-dependent](https://hal.inria.fr/hal-02401760/document) describes how matrix multiplication performance varies based on the element values, with constant values having the lowest energy (possibly due to fewer bit flips in the FMA and associated circuitry). 

# Timing

John McCalpin on the costs of `rdtsc` and `rdtscp` on [Intel Forum](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/697093).

Another [forum post](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/531142) with more `rdtsc` details and some kernel module to measure performance.

# Perf

[The only thing](http://cscads.rice.edu/Eranian-perf_events-CScADS-2011.pdf) I've found with any type of explanation of the *PEBS shadow* effect.

# Misc

[Intel, AMD, Graviton cloud CPU share](https://javatar.bluematrix.com/sellside/EmailDocViewer?encrypt=679cc0ab-d495-482e-b8b4-8d6bbc80aa27&co=Jefferies&mime=HTML&id=replaceme@bluematrix.com).

# AMD

[All manuals](https://www.amd.com/en/support/tech-docs) (PPR for perf counters)