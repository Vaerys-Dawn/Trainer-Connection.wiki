## npctc_debug  
   -> `reset_player_all [trainer ID]` - resets all data for all trainers for that player  
   -> `reset_player [trainer ID] [player]` - resets all data for one player for that trainer  
   -> `reset_trainer [trainer ID]` - resets data for all players for that trainer  
   -> `stop_battle [trainer ID]` - stops the battle state for that trainer regardless of player  
   -> `enable_all_battles [trainer ID]` - enables all battles for this trainer  
   -> `disable_all_battles [trainer ID]` - disables all battle for this trainer  
   -> `enable_all_rematches [trainer ID]` - enables all rematches for this trainer  
   -> `disable_all_rematches [trainer ID]` - disables all rematches for this trainer  
   -> `generate_template` - generates a default template file in your modpack's folder  

## npctc  
   -> `interact [trainer ID] [player] [entity]` - the central command that enables the mod to work, if you want to have a player interact with an npc trigger this command. The entity will be the entity that battles are started with (i.e. where pokemon are thrown from, and where the abandon system will default to if there is no teleport locations set)  
   -> `battle_win [trainer ID] [player] [entity]` - trigger this when the player wins the battle associated with this trainer  
   -> `battle_lose [trainer ID] [player] [entity]` - trigger this when the plater loses the battle associated with this trainer  
   -> `rematch_win [trainer ID] [player] [entity]` - trigger this when the player wins a rematch associated with this trainer  
   -> `rematch_lose [trainer ID] [player] [entity]` - trigger this when the player loses a rematch associated with this trainer  
