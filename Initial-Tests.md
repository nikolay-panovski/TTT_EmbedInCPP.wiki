Following is a record of tests I did initially when getting started with embedding in general (Lua only). Most of these are not meaningful tests for benchmarking properly as per Evaluation Proposal.

***

* Example (Test0): "Hello World" printing to get started.\
 The print() call is on the .lua side.
* Example (Test1): Summation of a number read from .lua file and a number read from .exe args on the C++ side.\
 It works, when splitting code away from a single main() function - has been degraded: the C++ int is now embedded within the C++ test class (it could easily be const).
* Example (Test2): Populating an array with keys 1\~100 and values 1^2\~100^2 via for-loop (.lua file); fetching then printing values from the array (does not matter how large it is) until a nil value is found (C++).\
 Note that this is DIFFERENT (as a procedure) from creating an empty Lua table/array in the .lua file and then pushing keys-values in it from the C++ side via lua_(raw)seti.\
 (This latter procedure will not be tested, because I do not see practical usage in engaging in such tests, even if I was only benchmarking Lua against itself - what is the (immediate) usage of using C++ to indirectly populate a Lua array not within the .lua file itself? Will data be saved to disk or something?)\
 Changing the array "size", AKA the number of values printed, requires only changing the max number in the .lua for-loop (allowing to reuse this without recompiling executable).


These "example" tests explored how the interaction between Lua and C++ works fundamentally (with relevant common functions). They were also made in a period where I was not aware what "read", "write", "from/to Lua", and "from/to C++" mean in this context.


* (ReadNumber): Reading a number from .lua file. The test only does this (the number is not modified or printed; its storage ends after the read, because it is scoped locally to an if-block).\
 TestRunner: Test is repeated in 64 successions (samples) of 1024 reads (runs) each. Time measurements ARE printed. Time is measured after each run AND after each sample -> each run is "pure" time, each sample also contains <#runs> MeasureTime calls with printf_s calls. (Respectively, total printed program time also contains all run prints AND all sample prints.)
* (ReadString): Reading a string from .lua file. The test only does this (the string is not modified or printed; its storage ends after the read, because it is scoped locally to an if-block).\
 TestRunner: See remarks above.