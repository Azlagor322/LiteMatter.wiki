# Mechanics of Generators
Generators do not require loading chunks, so they will generate pixels whenever the server is running, until the internal storage is full.  
The generator contains containers for pixels. In each container, you can either destroy items or reassemble them if you have set a price for them. You can also install custom crafts that require several units of containers for assembly.
# Generator creation
1. Let's make a monster recycler. It processes parts of monsters into pixels, after which you can reassemble them or craft yourself a legendary weapon.  
   Run command `/lmatter menu` and create a new generator  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192834160197390480/image.png" alt="drawing" width="400"/>  
   I use the ItemEdit plugin to set the item name and description and then set it as a generator item  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192834278183141477/image.png" alt="drawing" width="400"/>
2. Now let's add 2 containers. The first one will collect pixels from parts of monsters (bones, spider eyes, etc.), and the second container will accept netherite so that we can create legendary weapons for ourselves  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192835004586278922/image.png" alt="drawing" width="400"/>  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192835070847897671/image.png" alt="drawing" width="400"/>  
   These containers are empty for now, let's set them up  
   Set ID `&cMonsters` and Display Name `&cMonsters: &7[ &3%now_storage% &7| %max_storage% ]`  
   We’ll also take parts of the monsters and move them to the GUI to set the price  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192835994194550784/image.png" alt="drawing" width="400"/>  
   We'll do the same for the netherite container.
3. Great! Now let's create a custom craft. To do this, let’s create a rare sword for ourselves in advance to move it to the GUI  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192837072537534494/image.png" alt="drawing" width="400"/>  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192837117622108211/image.png" alt="drawing" width="400"/>  
   Now let's set the price for this item using 2 containers  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192841071865106442/image.png" alt="drawing" width="400"/>  
   <img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192840775671754793/image.png" alt="drawing" width="400"/>  
4. Great! Now we give a generator through the GUI and place it in the world.
# Config
You can also set a base price for all items. Then the generator will destroy any items    
<img src="https://cdn.discordapp.com/attachments/1111777792342900807/1192842028199981237/image.png" alt="drawing" width="400"/>