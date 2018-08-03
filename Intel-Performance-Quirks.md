Weird performance quirks discovered (not necessarily by me) on modern Intel chips. We don't cover things already mentioned in [Agner's guides](https://www.agner.org/optimize/#manuals) or the [Intel optimization manual](https://www.intel.com/.../us/.../manuals/64-ia-32-architectures-optimization-manual.pdf).

### L1-miss loads other than the first hitting the same L2 line have a longer latency of 19 cycles vs 12

It seems to happen only if the two loads issue in the same cycle: if the loads issue in different cycles the penalty appears to be reduced to 1 or 2 cycles. Goes back to Sandy Bridge (probably), but not Nehalem (which can't issue two loads per cycle).

[Details at RWT](https://www.realworldtech.com/forum/?threadid=178902&curpostid=178902).

### adc with a zero immediate, i.e., adc reg, 0 is twice as fast as with any other immediate or register source on Haswell-ish machines

Normally `adc` is 2 uops to `p0156` and 2 cycles of latency, but in the special case the immediate zero is used, it only takes 1 uop and 1 cycle of latency on Haswell machines. This is pretty a important optimization for `adc` since `adc reg, 0` is a common pattern used to accumulate the result of comparisons and other branchless techniques. Presumably the same optimization applies to `sbb reg, 0`. In Broadwell and beyond, `adc` is always a single uop with 1 cycle latency, regardless of the immediate or register source. 

Discussion at the bottom of [this SO answer and the comments](https://stackoverflow.com/a/51649424). Test in uarch bench can be run with `--test-name=misc/adc*`.