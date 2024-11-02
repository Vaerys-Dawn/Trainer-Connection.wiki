## Battles vs Rematches  
In this mod two key terms are used, Battles and Rematches, Battles are the first battle the player attempts with each trainer and can only be won once, once that battle has been won, if there is a rematch enabled on that trainer, the rematch will become available, otherwise no further battles can be attempted from that trainer unless the data is reset.  

## Vs. Seeker  
The Vs. Seeker is an item that can be used as an unlock condition for battles and rematches this item can be charged by walking, it will take 1km of in-game walking to fully charge, once charged a sound will play and a notification will be sent to the player's chat box, this will change the tooltip and display the item as enchanted.  

## Special unlock items
### Barrier
If a barrier is set as the unlock item for a battle or rematch, the battle or rematch must be enabled via commands.   
The barrier will not show up as a valid item if set as the unlock item and will hide the unlock button completely.  
### Vs. Seeker
If a Vs. Seeker is set as the unlock item, then rather than consuming or requiring the item, a charged Vs. Seeker must be held instead, once the unlock button is pressed the charge stored in the Vs. Seeker will be removed and the battle or rematch will be unlocked.  

## Abandonment  
Abandonment will occur when a trainer leaves a 50-block radius around either the player's battle location (or the entity associated with the trainer if no teleport location is set up) every 30 seconds. This is not dependent on when the player leaves but rather happens at a 30-second interval from server start.  
  
Abandonment will teleport the entity to the trainer's home location and trigger the `abandoned_command` presented in the trainer's config.  
## Messages  

