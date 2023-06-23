![Diagram of the flow between CPP and embedded languages across my tests](https://github.com/nikolay-panovski/TTT_EmbedInCPP/blob/main/TTT_EmbedInCPP/Chart%20Images/flow_diagram.png)

The following notes are strongly based on game design and [(mod API) functionality of The Binding of Isaac: Repentance](https://wofsauge.github.io/IsaacDocs/rep/enums/ModCallbacks.html). It is imagined that the features tested on each point are fundamental for a game mod 
These notes are themselves the base for the used evaluation tests, and various variable names.

Lang is placeholder for Lua and/or JS.

1. mod <no item>, functionality: constantly overwrites last level angel/devil room was spawned in "player entity" to 0 -> (simple, int) var writing from Lang to C++ ->
 - set last level with spawn to 0 -> <pull int Lang->write C++>

requires "player entity" on C++ side: (see diagram)

2. mod <no item>, functionality: constantly reads last level angel/devil room was spawned in from "player entity", does nothing else. -> functionally useless; for var reading from C++ to Lang ->
 - get last level with spawn -> <read int C++->push Lang>

3. mod <property and function, but no item> -> for function callbacks/var juggling between C++ and Lang ->
 - check number of player red hearts -> <read int C++->Lang>
 - add damage from calculation w/ red hearts -> <write float Lang->C++>

requires "player entity" on C++ side:
 - number of red hearts -> int
 - damage -> float
 - AddDamage -> func
 - RemoveHearts -> func
 - MC_CALLBACK??

requires elements on Lang side:
 - number of red hearts -> var (simple storage, not item struct)
 - ItemEffect (fromHearts) { AddDamage, RemoveHearts } -> func (possibly on callback)

3-2.
Same as above, but hook the function ItemEffect into a callback a lot of times (ideally: create a lot of different "item" files in the embedded languages that have unique properties/ItemEffects and hook to the callback) and then keep executing those a number of times. Since the item I would use is the same, I see little meaning in doing that for this test.

4. (UNIMPLEMENTED)
mod <active shop item with charge and price> -> for INSERTING a new item (object? table?) with vars and funcs as object from Lang to C++ ->