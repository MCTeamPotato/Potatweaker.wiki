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