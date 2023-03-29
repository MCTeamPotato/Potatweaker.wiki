# 简体中文

本模组的运作原理：
## Part I
→ 实体加入世界 

→ 判断配置文件是否为空，若空，不再执行下面的操作，否则继续。

→ 获取此实体注册名在“the replaced”配置中的索引位置。若位置为-1（代表此实体不存在于“the replaced”中），不再执行下面的操作，否则继续。

→ 检查此实体是否拥有“potatweaker.spawned”标签，若有，不再执行下面的操作，否则继续。

→ 根据索引位置获取配置中“remove by chance”、“is removal”、“the replacement chance”的值。

→ 进入Part II。

## Part II
→ 检查“is removal”的值，若为 true，进入 Part III，若为 false，进入 Part IV。
## Part III
→ 检查“remove by chance”的值，若为true，则根据“the replacement chance”概率禁止实体加入世界，若为false，直接禁止实体加入世界。

→ 进入Part V。
## Part IV
→ 根据“the replacement chance”概率禁止实体加入世界，并调用“/execute in 维度 run summon 实体 位置 NBT”召唤替代。

→ 进入Part V。
## Part V
→ 最后，如果实体顺利地加入了世界，就为它加上“potatweaker.spawned”的标签。
# 注意
在同一列索引中，并不是每一个值都是有被用到的。

比如，如果你将“remove”配置为 true、“removal matches chance”配置为 false，那么“replace chance”和“replacer”就不再被需要了。

但你依然需要填满此索引下的所有值，因为事件是根据索引来运作的。如果你不填满，当你要配置多个实体时，事情可能不会如你的意。

继续遵照上面那个例子，你可以随便填点什么，比如把“replace chance”填成 114514，把“replacer”填成 I love you（但布尔值不能随便乱填，它就 true 跟 false 这俩值，乱填会报错的）。
____
____
____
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

For example, if you configure the "remove" to "true" and "removal matches chance" to false, the "replace chance" and "replacer" is not necessary anymore.

But you still need to fill in all values for a config set of an entity. 

Because the event works with INDEX. Things won't go well if you don't follow this index rule when you add multiple entities.

Continuing with the example above, you can write 114514 to "replace chance" & "I love you" to "replacer" as they're not used in this set.