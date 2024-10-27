***
**What is `sse2neon.h` and why do we need it for OLC PGE 2.0 Mobile development?**

* _The `sse2neon.h` is required as mobile CPU's and GPU's are nowhere near as powerful as their Desktop cousins._
* _Therefore we need to use SIMD (Single Instruction Multiple Data) technology in order to make our games playable on these weak devices._ 
* _The `sse2neon.h` allows use to write one set of SIMD instructions sets that will be supported across multiple CPU types (X86/X64/ARM/ARM64) and multiple instruction set types (SSE2, SSE4.2, NEON).
***

# What is SIMD [wikipedia](https://en.wikipedia.org/wiki/Single_instruction,_multiple_data)
Single instruction, multiple data (SIMD) is a type of [parallel processing](https://en.wikipedia.org/wiki/Parallel_computer) in [Flynn's taxonomy](https://en.wikipedia.org/wiki/Flynn%27s_taxonomy). SIMD can be internal (part of the hardware design) and it can be directly accessible through an [instruction set architecture](https://en.wikipedia.org/wiki/Instruction_set_architecture) (ISA), but it should not be confused with an ISA. SIMD describes computers with [multiple processing elements](https://en.wikipedia.org/wiki/Multiple_processing_elements) that perform the same operation on multiple data points simultaneously.

# What is NEON [wikipedia](https://en.wikipedia.org/wiki/ARM_architecture_family#Advanced_SIMD_(Neon))
The Advanced SIMD extension (also known as Neon or "MPE" Media Processing Engine) is a combined 64- and [128-bit](https://en.wikipedia.org/wiki/128-bit_computing) SIMD instruction set that provides standardised acceleration for media and signal processing applications.

***
**_In short but SIMD and NEON are the same thing but use different syntax_**
Therefore we use a header file that can reinterpcast our SIMD syntax to neon, this header file is `sse2neon.h`
***




