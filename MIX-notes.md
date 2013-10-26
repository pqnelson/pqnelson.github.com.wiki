## Overview
[MIX](http://en.wikipedia.org/wiki/MIX) appears to be a 12-bit processor. It was designed before the notion of a "Byte" was standardized.

**Definition.** A binary MIX computer would have 6 bits per "MIX byte". (End of definition)

MIX doesn't use the 2's-complement approach which modern computers use. Instead, it keeps track of the "magnitude" of a number, and its "sign" (just as humans do).

**Definition.** A "MIX word" consists of 5 Mix bytes plus a sign. (End of definition)

### Memory
Now, as alluded to, the MIX architecture is 12-bit. Why? Because 2 MIX bytes are used to track the memory "cells" (i.e., we index MIX words, and count using 2 MIX bytes). So it can access at most `2^12` MIX words (4096 MIX word, to be precise). But specifications limit the memory cells to 4000 MIX words. They are numbered from 0 to 3999.

A variety of input and output devices are also included:

* Tape units (devices 0...7).
* Disk or drum units (devices 8...15).
* Card reader (device 16).
* Card punch (device 17).
* Line printer (device 18).
* Typewriter terminal (device 19).
* Paper tape (device 20).

These are too exotic and antiquated for me to really comment in any detail. So I'll examine each one in some detail over time.