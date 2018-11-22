CPU performance papers, often Intel or x86 specific.

**Non-Determinism and Overcount on Modern Hardware Performance Counter Implementations**

[This paper](http://web.eece.maine.edu/~vweaver/projects/deterministic/deterministic_counters.pdf) describes cases where x86 PMU counters are inexact, usually due to overcounting when external events occur.

**Attack Directories, Not Caches: Side-Channel Attacks in a Non-Inclusive World**

[This paper](http://iacoma.cs.uiuc.edu/iacoma-papers/ssp19.pdf) describes in some detail the structure of the SKX (Skylake-SP, Skylake-X, etc) non-inclusive L3 cache, including the snoop filter structure. Interesting even apart from any cache side channel possibilities. 