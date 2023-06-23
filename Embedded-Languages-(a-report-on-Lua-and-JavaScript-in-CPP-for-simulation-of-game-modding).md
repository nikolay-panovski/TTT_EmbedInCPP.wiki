## Introduction

This report aims to explore the concept of embedding programming languages with focus on the usage for game modding. An evaluation is presented in the form of comparing the time and memory performance of Lua and JavaScript when embedded in C++ and tested with simple operations, such as writing variables to host code and modifying ("game") objects. Following are explanations of the core concepts, for context. The evaluation procedure can be found [afterwards](#evaluation-of-embedded-languages).

***

**What does it mean to "embed programming languages"?**

The most popular programming languages out there are examples of _general-purpose programming languages_ - they can be used to create software for a variety of target uses. With that come a specific, generalized syntax and a certain level of abstraction that they support in their core functionalities. In specialized domains, this may be viewed as a downside, because those languages might be overly confusing, verbose (Renggli et al., 2010), or not matching the specific needs when it comes to terminology and syntax used in the domain. For these reasons, _domain-specific languages_ may be invented, and they may be based on existing general-purpose ones or _embedded_ on top of them. Being "embedded" here means that an application written in a host language includes a mechanism (as part of its code) that can receive input code (files, scripts) in the specific language and meaningfully hand it over to the base code to handle.

**Why do we embed programming languages?**

As a simple and concrete example, let's consider game modding. A game may itself be written in a lower-level language such as C++. The developers could enable players to make modifications for the game, but they need not let everyone copy or modify the source code directly. Instead, they add a scripting layer to the game and define the conventions that players need to follow to produce meaningful modifications. It would be convenient for players to not need C++ knowledge to get into modding. Therefore, the developers choose (or create) another language to _embed_ into the codebase of the game application. Benefits include abstraction from conventions in the base code and accessibility via the lower difficulty to write mods than that of working on the game itself.

This area is considerably large. Some examples of games with open modding support include [Minecraft](https://www.curseforge.com/minecraft/search?page=1&pageSize=20&sortType=1&class=mc-mods), [Binding of Isaac: Repentance](https://steamcommunity.com/app/250900/workshop/), [Celeste](https://gamebanana.com/games/6460), [Sonic Mania](https://gamebanana.com/games/6045) (famous for itself being developed by Sonic fangame creators), [Sonic Robo Blast 2](https://www.srb2.org/) (itself a fangame).

Related areas that utilize a concept of embedding include: game engines (for example: [Unity](https://docs.unity3d.com/Manual/CreatingAndUsingScripts.html) - C# compiled to C++), general applications extensions (for example: [Blender add-ons](https://blendermarket.com/categories/interface)), template engines for web applications (for example: [Razor (for Laravel)](https://laravel.com/docs/10.x/blade#displaying-data), and embedded systems (for example, running Lua instead of raw C on hardware like printers, or on "bare metal").

Furthermore, El-Nasr and Smith (2006) analyzed the potential of game scripting languages and engines for hands-on learning of computer sciences skills.

**How does an embedded language communicate with a host language within an application?**

A common approach is to expose hooks during the lifecycle of the application - places for user code to register to, so that it executes at the respectively specified times (at start, on click, every frame, ...) to alter the appearance or behaviour of the application. Examples can be Unity's ["message" methods](https://docs.unity3d.com/Manual/ExecutionOrder.html) (Awake, OnEnable, Update, ...), and [mod callbacks](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html) such as in Binding of Isaac.

## Evaluation of embedded languages

**What specific languages to embed, why, and how?**

* Lua is a long-term and proven favorite, especially for game modding – it has simple syntax for the users, and small size and great portability for the embedding developers (so that adding modding support isn't an overhead already with the language code). Finally, embedding is trivially direct in the C++ case - include the one library and then up to a couple of headers in the code.
* JavaScript is notorious for mostly the opposite properties, however syntax and usage are an exception. As a "language of the Web" and stably popular among modern languages, many people know it, and an argument for embedding it despite operational drawbacks may be [simplicity and familiarity](https://github.com/rjamesnw/v8dotnet/issues/35). With that choice, things are a bit harder on the embedder side - there are involved solutions such as Mozilla’s [SpiderMonkey](https://firefox-source-docs.mozilla.org/js/index.html) and Google’s [V8](https://v8.dev/docs/embed), and some more basic engines such as [ChaiScript](http://chaiscript.com/) and [Duktape](https://duktape.org/).

For embedding JavaScript, I have chosen to use Duktape, since its structure and syntax are very similar to those of Lua in the C++ embedded context. Even the stack for communication between host and embedded language is present on both sides. In fact, the engine [openly admits to borrowing a lot from Lua conceptually](https://duktape.org/guide.html#comparisontolua).

Other languages could be in consideration here, for example Python, with similar arguments for embeddability and syntax, however such examples are themselves commonly used and explored. Meanwhile, the arguments for _and against_ JavaScript make it an interesting study case in this context.

The base wrappers to run minimal code tests in both languages in my case look like the following pseudo-code:
```
context = embedded_lang_init_context();
parse_script_from_file(context, filename);    // optionally wrap that in error checking code
push_global_object_to_stack();
RunTestMethodWithMeasurements();    // <-- my entry point for varying content of tests, distinct name convention compared to the libraries used
                                    // in here operations will mainly involve the respective stack
pop_global_object_from_stack();
embedded_lang_close_context(context);
```

**What scenarios to test?**

Game mods may use exposed API functions for example to directly modify in-game variables or to modify/insert new game items. A minimal approach to simulating these for the evaluations here would include testing: _writing variables_ from script files to C++ code, _reading_ from C++ code to the embedded stack, and _function calls_ in script files to take, transform and give back some input (game stats).

### Evaluation Proposal

Embed Lua and JavaScript in C++ via mechanisms with similar complexity and syntax, in order to compare their time performance and memory usage during operations that simulate a simple game modding/scripting engine (such as writing primitive variables to C++ code or calling functions that modify C++ objects).

## Results and analysis

The following tests primarily focus on time complexity and efficiency; memory is harder to analyze well, as addressed at the end of this section. The tests have been done in batches of 1000 samples * 60 runs - with the goal of rapidly simulating game update loops at a common rate of 60 FPS; logically, here based on the simiplicity of the tests compared to full games, the results are much faster, in terms of micro- to nanoseconds. The simulation ideas behind these tests can be viewed [in the dedicated page](https://github.com/nikolay-panovski/TTT_EmbedInCPP/wiki/Fictional-goal-operations-and-%22Game-items%22).

### Write/Read

In these tests, one integer is read from a Lua/JS file respectively and written to a variable of a "Player" entity in the C++ code, and vice versa.

![Chart showing the average time for write/read operations per language embedded in C++](https://github.com/nikolay-panovski/TTT_EmbedInCPP/blob/main/TTT_EmbedInCPP/Chart%20Images/chart1.png)

This chart shows that Lua has a clear time advantage to JavaScript both in writing and reading simple variables. Surprising here is the extent to which Lua is faster - around 15 times for both operations, clocking in at mere ~1-2 microseconds on average compared to the ~22-28 microseconds of JavaScript.

The next chart reveals another tendency, also unexpected - in both languages the time for writes/reads may spike during some samples.

![Chart showing the time for each sample for write operations per language embedded in C++, including some spikes](https://github.com/nikolay-panovski/TTT_EmbedInCPP/blob/main/TTT_EmbedInCPP/Chart%20Images/chart2.png)

The first couple of samples naturally takes more time in both languages, however this phenomenon happens later without a clear pattern. The slowdown spikes are more often and bigger in JavaScript-related code, with some extreme cases taking up to 30 times the "baseline" time for a complete sample (>600K nanoseconds as opposed to ~20K; the chart has these peaks scaled down for overall visibility). Still, some spikes in the Lua code are just as severe when compared to its own, faster baseline. However, in general it is also the more stable language regarding those.

### Function calls

In these tests, one variable is read from the C++ code, then sent to a script function on the respective Lua/JS stack, modified and finally written again to a variable of a "Player" entity in the C++ code.

![Chart showing the average time per language for more involved function calls, including reading and writing across languages](https://github.com/nikolay-panovski/TTT_EmbedInCPP/blob/main/TTT_EmbedInCPP/Chart%20Images/chart3.png)

The advantage of Lua is even stronger in this situation - with 5.5 vs 131 microseconds, it is 23 times faster than JavaScript when operations with the stacks in all directions (get, push, execute function from global) are involved. However, such results may be flawed from the test setups themselves - what is for sure is that both language implementations have similar syntax and structure of their virtual stacks, and their variable types are also similar. At the same time, these results warrant a deeper check on the implementations of said stacks and types. Also to consider is that Duktape (for JS) was run in a "general" mode, while it can also be compiled with more restrictive and faster settings.

### On memory usage

The first test (of Write) was later run with memory measurements included alongside the time measurements. Those were attempted in the following form:
```
#include <Windows.h>
#include <Psapi.h>

...
PROCESS_MEMORY_COUNTERS counters;
GetProcessMemoryInfo(GetCurrentProcess(), &counters, sizeof(counters));

sampleTimeWriter << i << "," << sampleTime /* << "," << counters.WorkingSetSize*/ << "\n";
```
This was dropped as an idea from the other tests, because the results could not be called valid - the Windows API here exposes a number of memory counters, of which WorkingSetSize has the closest meaning to "program memory usage", however, the samples generate a stable value after the first one. This indicates that this size is regulated by Windows or Visual Studio and does not represent the raw footprint or usage of the test program.

The last chart represents a vague comparison, illustrating that Lua is slightly more efficient in memory as well, within the scope of this test. However, almost all conclusions would need to be verified with a better test setup.

![Chart showing program memory usage while writing from both languages to C++, potentially skewed](https://github.com/nikolay-panovski/TTT_EmbedInCPP/blob/main/TTT_EmbedInCPP/Chart%20Images/chart4_memory.png)

## Conclusions and considerations

This evaluation, supported by the set of tests, shows that Lua is generally a better choice for a language to embed than JavaScript. The results from the simple scenarios hint at a generally unacceptable overhead if JavaScript is to be used as a scripting or modding language in dynamic games with a lot of interacting objects - the growing timing differences with the growing setup complexity are a particular cause for concern. With similar ease of embeddability and API usage, it would be recommended that JavaScript developers switch to Lua if needed.

Considerations for future evaluations still remain. Duktape has been run with general, default settings in these tests, but it _is_ possible to apply more optimized settings. On top of that, API documentations reveal that certain function calls might also be optimized by taking "fast paths" as intended or using versions that skip potentially costly guards and operations. While that applies to both languages, it is a more common case for Duktape, which is more concerned with working around JavaScript internals to provide maximum speed. JavaScript might not be up to speed against Lua, but with engine implementations like this it tries to be a usable alternative.

***

## References

* Renggli, L., Gîrba, T., & Nierstrasz, O. (2010). Embedding languages without breaking tools. In _European Conference on Object-Oriented Programming_ (pp. 380–404). https://doi.org/10.5555/1883978.1884006
* El-Nasr, M. S., & Smith, B. J. (2006). Learning through game modding. Computers in Entertainment, 4(1), 7. https://doi.org/10.1145/1111293.1111301