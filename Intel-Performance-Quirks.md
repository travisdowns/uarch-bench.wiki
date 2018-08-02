Weird performance quirks discovered (not necessarily by me) on modern Intel chips. We don't cover things already mentioned in [Agner's guides](https://www.agner.org/optimize/#manuals) or the [Intel optimization manual](https://www.intel.com/.../us/.../manuals/64-ia-32-architectures-optimization-manual.pdf).

### L1-miss loads other than the first hitting the same L2 line have a longer latency of 19 cycles vs 12

[Details at RWT](https://www.realworldtech.com/forum/?threadid=178902&curpostid=178902).  