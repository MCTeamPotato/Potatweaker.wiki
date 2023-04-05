Before you start configuring, you have to decide what you want to do.

Here's what you can do with this mod (the specific entity names that appear below can theoretically be applied to any entity with a registry name, and the specific probabilities can theoretically be adjusted to any integer from 0 ~ 100):

Remove zombies spawn;

Removal of 30% of skeleton spawn;

Replacing spawned villagers with endermans;

Replacing 66% of spawned spiders with fish.
____
Then, you need to understand the meaning of each configuration item in the configuration file.

the replaced: the entity to be replaced or removed;

the replacers: the replacers lol;

the replacer entity NBT: the NBT of the replacer, without writing "{}";

the replacement chance: the probability that the replacement/removal will occur;

is removal: mark "the replaced" as a removal rather than a replacement;

remove by chance: let the removal follow "the replacement chance".

Okay, now let's implement them one by one.
## Remove zombies spawn
the replaced：["minecraft:zombie"]

the replacers: ["fuck you zombies"]

replacer entity NBT: [""]

the replacement chance: [1314]

is removal: [true]

remove by chance: [false]
## Removal of 30% of skeleton spawn
the replaced：["minecraft:skeleton"]

the replacers: ["fuck you skeletons"]

replacer entity NBT: [""]

the replacement chance: [31]

is removal: [true]

remove by chance: [true]
## Replacing spawned villagers with endermans
the replaced：["minecraft:villager"]

the replacers: ["minecraft:enderman"]

replacer entity NBT: [""]

the replacement chance: [101]

is removal: [false]

remove by chance: [false]
##Replacing 66% of spawned spiders with fish
the replaced：["minecraft:spider"]

the replacers: ["minecraft:fish"]

replacer entity NBT: [""]

the replacement chance: [67]

is removal: [false]

remove by chance: [false]
____
How about combining all of the above implementations? Of course you can! Then you get a Potatweaker that removes zombie spawn, removes 30% of skeleton spawn, replaces spawned villagers with Mordor, and replaces 66% of spawned spiders with fish.

the replaced：["minecraft:zombie", "minecraft:skeleton", "minecraft:villager", "minecraft:spider"]

the replacers: ["fuck you zombies", "fuck you skeletons", "minecraft:enderman", "minecraft:fish"]

replacer entity NBT: ["", "", "", ""]

the replacement chance: [1314, 30, 101, 67]

is removal: [true, true, false, false]

remove by chance: [false, true, false, false]

## Other explanation

NBT does not need to write "{}", just write the string directly, for example, if the replacer is a witherstorm, write "Phase:7" or something like that.

In fact, replacer is also replaced, for example, you write a zombie probability replaced by a skeleton, and then write a skeleton probability replaced by a zombie, then this replacement can be nesting recursive, and will have a significant impact on performance or even archive freeze (that is, you are writing a turd), if you have some strange needs and therefore think I should ban such nesting, you can give me feedback, but I won't write if no one gives feedback, I'm lazy.