Miscellaneous links that I'll probably want to read again in the future.

<!-- To update use:
cd ~/dev/uarch-bench.wiki/ && add-toc.sh Links.md && cd -
-->
<!--ts-->
   * [Memory](#memory)
      * [DRAM](#dram)
      * [L3/Superqueue](#l3superqueue)
      * [Coherency Etc](#coherency-etc)
   * [ALU/Core](#alucore)
   * [Timing](#timing)

<!-- Added by: tdowns, at: 2019-03-04T20:21-03:00 -->

<!--te-->

# Memory

## Caches

[Cache behavior for all recent Intel](https://uops.info/cache.html) at uops.info.

## DRAM

[Detailed DDR4 stuff](https://www.systemverilog.io/ddr4-basics)

[DRAMA: Exploiting DRAM Addressing for Cross-CPU Attacks](https://www.usenix.org/system/files/conference/usenixsecurity16/sec16_paper_pessl.pdf) Description of physical -> DRAM mapping RE techniques, and results for many systems including Skylake DDR4. Uses a timing approach to find pairs of addresses that have a bank/row conflict. Associated [github repo](https://github.com/IAIK/drama) with the RE tool.

[Ulrich Drepper's What Every Programmer Should Know About Memory](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf)

[Sandy Bridge physical address to DRAM mapping](http://lackingrhoticity.blogspot.com/2015/05/how-physical-addresses-map-to-rows-and-banks.html) well described. Note that Ivy Bridge is apparently more complex in the channel mapping.

[Method for reverse engineering the physical-DRAM mapping](http://asg.ict.ac.cn/baoyg/downloads/PACT12-BPM.pdf) describes how to determine the DRAM bank mappings by searching for bank collisions via timing.

[Physical Address Decoding in Intel Xeon v3/v4 CPUs: A Supplemental Datasheet](https://os.itec.kit.edu/downloads/publ_2017_hillenbrand_xeon_decoding.pdf) describes the physical to DRAM mapping down to rank granularity (socket, channel, rank, but not finder). They use a combination of a linear DRAM mapping and the normal interleaved mapping for the same region of DRAM, and then write a token using one mapping and search for it with the other, allowing exact determination of the interleaving function w/o any dependence on timing.

## L3/Superqueue

Descripiton of how to map offcore traffic counters to specific locations on the die, and a bit about the types of busses that are involved:

https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/777530

## TLB/paging

Reverse engineering of the intermediate paging caches: [Reverse Engineering Hardware Page Table CachesUsing Side-Channel Attacks on the MMU](https://download.vusec.net/papers/revanc_ir-cs-77.pdf)

## Coherency Etc

John McCalpin's description of how coherency works in KNL and Skylake-SP is excellent:

[Topology and Cache Coherence in Knights Landing and Skylake Xeon Processors](https://www.ixpug.org/documents/1524216121knl_skx_topology_coherence_2018-03-23.pptx)

[A list of all sorts of links](http://lastweek.io/notes/cache_coherence/) to coherency and caching info on Intel processors.

# ALU/Core

[The thesis **Combining static and dynamic approaches to model loop performance in HPC**](https://pdfs.semanticscholar.org/4665/1a6ae327dd5b29da854f2eb1cf48b2014a02.pdf) has lots of good stuff in the appendices A and B, including methodologies for measuring the little-known load matrix size.

## Voltage

[Skylake voltage](http://forum.notebookreview.com/threads/undervolting-e-g-skylake-in-linux.807953/) thread on notebook review.

[Underclock](https://github.com/mihic/linux-intel-undervolt) readme, including links to three tools that do the heavy lifting for you. 

# Timing

John McCalpin on the costs of `rdtsc` and `rdtscp` on [Intel Forum](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/697093).

Another [forum post](https://software.intel.com/en-us/forums/software-tuning-performance-optimization-platform-monitoring/topic/531142) with more `rdtsc` details and some kernel module to measure performance.

# Perf

[The only thing](http://cscads.rice.edu/Eranian-perf_events-CScADS-2011.pdf) I've found with any type of explanation of the *PEBS shadow* effect.
