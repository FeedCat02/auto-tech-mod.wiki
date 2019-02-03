*Heat Furnace*
-Heats up using the heat system for the mod
-When it is at a 100C it is allowed to smelt the item if there is fuel
-As the furnace heats up it smelts items faster up to a max bonus of 5 times
-If the furnace gets to a certain temperature (default 800C, can be changed in the config) it melts into lava
-Calculations: How long each fuel lasts for {in ticks} = ((roundup to 0dp(default ticks fuel lasts for * 100))/150)*fuel efficiency, Speed of the furnace {in ticks} = (max speed * 5)/state of furnace, State of furnace = between 0-5 (round down(temp of furnace/100)) [if > 5 then state = 5, if < 0 then state = 0]
-Config: The max speed of the furnace (default 150 ticks/7.5 secs), The melting point of the furnace (default 800C), The efficiency of the fuel (default 1)

*Heat System*
-Every block using the heat system will contribute to the heat (every min the random heat changes)
-Biome status, height of the block, exposure to rain contributes to the heat
-Surrounding blocks will contribute heat to adjacent blocks
-Surrounding blocks may melt/freeze into a different block over time
-Calculations: Random heat = ((Random (0-1))-0.5)*10, Biome heat = (16*Minecraft's temperature system)+random heat [if current heat of the block in heat system > biome temp then total heat change reduced by 0.01, if current heat of the block in heat system < biome temp then total heat change increase by 0.01], total heat change reduced by 0.1 if the block is exposed to rain, total heat change increased/decreased depending of the adjacent blocks
-Config: Which blocks affect heat, chance the block melts/freezes, how long it takes before it tries to melt/freeze the block