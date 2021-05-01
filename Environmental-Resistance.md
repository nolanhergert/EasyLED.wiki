## Permeability
  * Is immersion in liquid water the same effect as a cloud of water vapor? I would think so, since vapor can escape from the water into the object, right?
  * Can dissolved salt go through silicone?



## Thermal cycling
  * Changing the temperature of air causes the internal pressure to vary widely! I think it's inevitable that water is going to get inside...
  * Some bonding materials are not flexible, so the expansion and contraction can lead to delamination from the surface.


Do I have to test all the variables at once? How many cycles?

If only 10s of cycles are needed, maybe I can just manually move them back and forth between a hot, humid chamber and the fridge/freezer. Sounds good to me!





All great points. Nice hack that you're using a combination of both.

Because of this conversation already, I am throwing together a temperature/humidity/salt fog testing chamber to see what I find out...some principles:

  * Silicone is not liquid permeable but very vapor-permeable. While salt might not be able to evaporate off a board over time, maybe various types of acids can since we can smell the acid when it's curing? (your anecdote of a cap failing with a permatex joint is contradicting this). I think I also need to wash my PCBs since the flux can have acid too.
    * I've noticed the IP67 rolls I receive take pains to not have the silicone touch the board (PCB is an inch inside from the side of the sheath). Seems like a good compromise that might work.

  * Why is silicone used for IP67 strips in the first place? What do you think about the "IP65" strips that don't use silicone and are much easier to adhere to? I feel like they will yellow over time, but it might be worth the tradeoff? Water intrusion might be a problem too.

  * My application is completely outdoors (bicycle helmet), but just needs to be rain resistant. My current design is using cheap snap fit cases, but they'll probably have gaps for water vapor to get in. What is a good long-term conformal coating for the PCB? Hoping that nail polish or a cheaper equivalent will work, but I'm skeptical.


I have a few more questions if you're interested. We can call if you'd like. (nolan.hergert@gmail.com)

  * It seems like you are using inter-strip clamping connectors right (no soldering)? How are you waterproofing them? Hmm...maybe marine heat shrink?

  * Have you tried open-to-water-vapor connectors, something like USB? My prototype USB power pack has done fine over two years with an "exposed" USB connection, other than a bit of rust in places. But then again I don't leave it out in the rain either. Curious as to your opinion.
