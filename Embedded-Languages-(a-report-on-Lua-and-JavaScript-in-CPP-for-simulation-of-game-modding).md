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

### Write/Read



***

## References

* Renggli, L., Gîrba, T., & Nierstrasz, O. (2010). Embedding languages without breaking tools. In _European Conference on Object-Oriented Programming_ (pp. 380–404). https://doi.org/10.5555/1883978.1884006
* El-Nasr, M. S., & Smith, B. J. (2006). Learning through game modding. Computers in Entertainment, 4(1), 7. https://doi.org/10.1145/1111293.1111301