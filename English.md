# English
## Part I
→ Entity joins world

→ Check if the config is empty. If yes, no further execution, otherwise continue.

→ Get the index of this entity in "the replaced" config. If the index is -1 (That means this entity doesn't exist in the "the replaced" config), no further execution, otherwise continue.

→ Check if this entity has "potatweaker.spawned" tag. If yes, no further execution, otherwise continue.

→ Get the values of "remove by chance", "is removal", "the replacement chance" according to the index

→ Enter Part II.
## Part II
→ Check the value of "is removal". If it's true, enter Part III, otherwise enter Part IV.
## Part III
→ Check the value of "remove by chance". If it's true, cancel the EntityJoinWorld event according to the "the replacement chance" value, otherwise immediately cancel the event.

→ Enter Part V.
## Part IV
→ Cancel the EntityJoinWorld event according to the "the replacement chance" value and "/execute in dim run summon entity position nbt" will be called to replace it.

→ Enter Part V.
## Part V
→ Finally, if the entity joins world successfully, add "potatweaker.spawned" tag to it.
# Attention
Not every value is used in a configuration file.

For example, if you configure the "is removal" to "true" and "remove by chance" to false, the "the replacement chance" and "the replacer" is not necessary anymore.

But you still need to fill in all values for a config set of an entity. 

Because the event works with INDEX. Things won't go well if you don't follow this index rule when you add multiple entities.

Continuing with the example above, you can write 114514 to "replace chance" & "I love you" to "the replacer" as they're not used in this set.