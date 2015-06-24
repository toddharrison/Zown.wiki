* playerclaim
  * allow = anyone can create a zown within this flagged zown
  * deny = only members/owners can create zowns within this zown
* build
  * allow = Anyone is permitted to build in the zown
  * deny = Only members can place/destroy blocks/entities (includes explosions, liquids, fire)
* mobgrief
  * allow = Allow mob griefing such as creeper explosions and enderman stealing blocks
  * deny = Prevent mob-based explosions and damage of terrain
* interact
  * allow = Anyone is permitted to use/modify entities and block entities
  * deny = Only members can use/modify entities and block entities that have interactions
* flow
  * allow = Placed liquids (water/lava) follow default behavior
  * deny = Placed liquids will not flow
* firespread
  * allow = Fire follows normal spreading behavior
  * deny = Fire will not burn near by flammable objects and spread beyond the block it is on
* playerimmune
  * allow = No environmental player damage is taken (lava, fall, etc)
  * deny = Players take damage like normal and can die
* pvp (note: flag behavior is dependent on world config pvp setting = true)
  * allow = Allows player vs. player damage
  * deny = Players may not attack one another
* hostilecombat
  * allow = Allows mobs and players to attack each other.
  * deny = Prohibits players and mobs from attacking each other.
* villagerimmune
  * allow = Villagers cannot be damaged
  * deny = Villagers take normal damage
* animalimmune
  * allow = Animals cannot be damaged
  * deny = Normal animal damage
* hostilepermit
  * allow = Hostile mobs can spawn and enter
  * deny = Hostile mobs cannot spawn and are removed when they attempt to enter
* passivepermit
  * allow = Animals and villagers can spawn and enter
  * deny = Animals and villagers cannot spawn and are stopped from entering
