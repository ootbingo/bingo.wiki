## v10.6 (2026-06-05)

### TL;DR

12 new goals are added based on survey results, with some existing goals renamed for consistency. 6 of the new goals are variations on existing goals. Many, many synergy changes are made in the spreadsheet here, see comments for explanations and green-colored cells for changes: https://docs.google.com/spreadsheets/d/1-CXsVCQdcf3PjWJYxGx1Izo2SIdM_1K312gLcu_rbCU

Balance change summary:

- Lava Leap changes. For goals in Fire Temple which benefit from this, reduce `timey` by 2min, increase `skill` by 0.5min. Overall this reduces the `time` by 1.5min. Fire Temple goals which just go to the boulder maze room ("Open All 6 Gold Rupee Chests", "All 5 Skulltulas in Fire Temple") reduce `timey` by 1.5min and increase `skill` by 0.5min
- Master Sword (`ms`, child only) synergy for strong child goals are reduced (Hearts goals), and also negative values are allowed to account for goals which are faster as child due to no backtracking (Saria's Song, Soft Soil Skulltulas). Other `ms` changes throughout as well
- Area synergies are fixed for goals which go out to Gerudo's Fortress as Adult and Child (`gfadult`, `gfchild`, `gfboth`), and new age-dependent area synergies are added for Lake Hylia (`lhadult`, `lhchild`, `lhboth`) and daytime-dependent area synergies for Lon Lon Ranch (`llrday`, `llrnight`, `llrboth`)
- In general many synergies are tweaked to allow for generation on normal cards, by reducing synergy to `3.75` or less (this is the current `maxAllowedIndividualSynergy`). Some areas where this is especially prominent - Legit LACS, Boss Keys, Compasses, Bottle Slots
- Many other miscellaneous timing and synergy changes


### Added goals
* Goal *Summon Pierre (Scarecrow) in 10 Different Spots* was added
* Goal *Both Trips with Kaepora Gaebora (Owl)* was added
* Goal *Ocarina of Time* was added
* Goal *Fill the Oasis in Desert Colossus* was added
* Goal *Both Zora's Fountain HPs* was added
* Goal *2 Different Lake Hylia HPs* was added
* Goal *Both Hyrule Field HPs* was added
* Goal *7 Different Soft Soil Skulltulas* was added
* Goal *5 Different Soft Soil Skulltulas* was added
* Goal *Clear 9 Silver Rupee Rooms* was added
* Goal *Clear 6 Silver Rupee Rooms* was added
* Goal *Defeat 7 Different Stalfos* was added
 
### Renamed goals
* Goal *All 5 Lake Hylia Skulltulas* was removed, Goal *All 5 Lake Hylia area Skulltulas* was added
* Goal *Get Bombchu chest in Spirit Temple* was removed, Goal *Open Bombchu chest in Spirit Temple* was added
* Goal *3 Lake Hylia Skulltulas* was removed, Goal *3 Lake Hylia area Skulltulas* was added
* Goal *2 Skulltulas in Lon Lon Ranch* was removed, Goal *2 Lon Lon Ranch area Skulltulas* was added

### Changed goals

**Clear 10 Silver Rupee Rooms**
* Changed type **gfadult** from **1.5** to **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **compass** from **4** to **3.75**

**Fill 20 Item Inventory Slots**
* Changed type **bottleslot** from **4.5** to **3.75**
* Changed type **deku** from **2.5** to **2**
* Changed type **firearrow** from **4** to **3.75**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Removed type **zfadult** (was **2**)
* Removed type **zfchild** (was **2**)
* Changed subtype **compass** from **4** to **3**
* Added subtype **zfadult** with value **2**
* Added subtype **zfboth** with value **-2**
* Added subtype **zfchild** with value **2**

**9 Hearts (no duping)**
* Changed rowtype **ms** from **4** to **2**

**1 Unused Small Key in each Adult Dungeon**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Added type **lhadult** with value **1**
* Added type **lhboth** with value **-1**
* Added type **lhchild** with value **1**
* Changed subtype **bosskey** from **4** to **3.75**
* Changed subtype **songs5** from **4.5** to **2.75**

**Defeat 10 Different Stalfos**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Changed subtype **compass** from **4** to **3.5**

**Open 3 Boss Key Doors**
* Removed type **aganon** (was **3**)
* Removed type **bganon** (was **-2.75**)
* Removed type **cganon** (was **2.75**)
* Removed type **fire** (was **0.5**)
* Removed type **forest** (was **3**)
* Removed type **gtg** (was **1**)
* Removed type **meg** (was **1**)
* Removed type **morpha** (was **1**)
* Removed type **water** (was **2**)
* Added subtype **compass** with value **2**
* Added subtype **map** with value **3**

**Open All 6 Gold Rupee Chests**
* Changed **skill** from **0.25** to **1**
* Added subtype **gtunic** with value **0.25**
* Changed rowtype **bottle** from **1** to **2**

**3 Swords, Tunics, Boots, and Shields**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **irons** from **2** to **1**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3.25** to **2.25**
* Changed subtype **compass** from **4** to **3.75**
* Changed subtype **map** from **6** to **3.75**

**7 Maps**
* Removed subtype **claimcheck** (was **6**)

**All 3 Elemental Arrows**
* Removed type **legitlacs** (was **100**)
* Added subtype **legitlacs** with value **2.5**
* Removed subtype **kd** (was **2**)

**All 8 Skulltulas in Bottom of the Well & Shadow Temple**
* Changed subtype **bossdoor** from **1.5** to **3**
* Changed subtype **bosskey** from **3.5** to **3**

**Both Rusty Switches in Spirit Temple**
* Changed **skill** from **0.75** to **1.5**
* Changed **time** from **16.75** to **16**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.75**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **1.5**)
* Changed rowtype **bottle** from **0** to **2**

**Beat the Spirit Temple**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **legitlacs** from **100** to **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **6** to **2**

**1 Skulltula from each Adult Dungeon**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Added type **lhadult** with value **1**
* Added type **lhboth** with value **-1**
* Added type **lhchild** with value **1**
* Changed type **water** from **3** to **2**
* Changed subtype **bosskey** from **4** to **3.75**
* Changed subtype **songs5** from **4.5** to **2.75**

**Obtain 4 Different Heart Containers**
* Added type **barinade** with value **3**
* Changed type **dc** from **3** to **2**
* Changed type **deku** from **5** to **3**
* Added type **lhadult** with value **1**
* Added subtype **legitlacs** with value **2.5**
* Changed rowtype **ms** from **5.5** to **4**

**Two Fairy Spells**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **bottleslot** from **4** to **3.75**
* Removed subtype **gtunic** (was **0.25**)

**Beat Dodongo's Cavern & Fire Temple**
* Changed **skill** from **0.75** to **1.5**
* Changed **time** from **15.5** to **14.75**
* Changed type **dc** from **3** to **2**
* Changed type **endon** from **-1** to **-0.5**
* Changed subtype **itemslots** from **4** to **3.75**
* Changed subtype **lightarrow** from **3.25** to **1**
* Changed rowtype **ms** from **5** to **6.5**

**Defeat Twinrova**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **legitlacs** from **100** to **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **6** to **2**

**All 9 Soft Soil Skulltulas**
* Changed **time** from **14.5** to **16.5**
* Changed type **selfsynergy** from **-2** to **0**
* Changed type **spirit** from **1** to **2**
* Removed type **zfchild** (was **1**)
* Added subtype **zfchild** with value **1**
* Removed subtype **gfadult** (was **0.25**)
* Removed subtype **gfboth** (was **-0.25**)
* Changed rowtype **ms** from **0** to **-2**

**5 Top Row Songs**
* Changed **time** from **14.25** to **15.25**
* Added type **llrday** with value **3.5**
* Removed type **lonlon** (was **3.5**)

**Beat Jabu-Jabu's Belly & Water Temple**
* Added type **barinade** with value **3**
* Added type **lhadult** with value **1**
* Removed type **hpttg** (was **4.5**)

**All 5 Skulltulas in Water Temple**
* Added type **lhadult** with value **1**
* Added type **poachers** with value **3.5**
* Added subtype **bossdoor** with value **1**
* Changed subtype **bosskey** from **3.75** to **2**
* Added subtype **chuczl** with value **1.5**
* Changed subtype **irons** from **1** to **0.5**
* Removed subtype **poachers** (was **2**)

**Map & Compass in Spirit Temple**
* Changed type **gfadult** from **3** to **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1**)

**All 8 Skulltulas in Ice Cavern & Spirit Temple**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**

**Clear 8 Silver Rupee Rooms**
* Changed type **gfadult** from **1.5** to **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **silverrupee** from **14** to **15**
* Changed subtype **compass** from **4** to **3.75**
* Added subtype **spiritzl** with value **2**

**Goron Bracelet**
* Changed rowtype **ms** from **0** to **-2**

**Quiver (50)**
* Changed type **gfadult** from **3** to **2.5**
* Removed type **quiver** (was **1**)
* Added subtype **quiver** with value **1**

**All 5 Skulltulas in Shadow Temple**
* Changed subtype **bossdoor** from **1.5** to **3**
* Changed subtype **bosskey** from **3.5** to **3**

**Defeat 4 Different Iron Knuckles**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **7.25** to **3**

**Open the Final Door of Spirit Trial**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**

**3 Shields & 3 Boots**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **irons** from **2** to **1**
* Removed type **gtg** (was **1.5**)
* Changed subtype **compass** from **4** to **3.75**
* Changed subtype **map** from **6** to **3.75**
* Changed rowtype **ms** from **5.5** to **6.5**

**Defeat Meg (Purple Poe)**
* Changed rowtype **ms** from **6** to **8**

**Obtain all 5 Small Keys in Shadow Temple**
* Changed subtype **bossdoor** from **1.5** to **3**
* Changed subtype **bosskey** from **3.5** to **3**

**8 Hearts (no duping)**
* Changed rowtype **ms** from **3.25** to **1.5**

**Nayru's Love**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **bottleslot** from **4** to **3.75**

**Fire Medallion**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **12.25** to **11**
* Changed subtype **aganon** from **2.5** to **1**
* Added subtype **bossdoor** with value **1**
* Changed subtype **itemslots** from **4** to **3.75**
* Changed subtype **lightarrow** from **2** to **1**
* Changed rowtype **hookshot** from **0.5** to **1.75**
* Changed rowtype **ms** from **4.75** to **6.75**

**Free all 9 Gorons in Fire Temple**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.5**
* Changed subtype **itemslots** from **4** to **3.75**

**Open the Final Door of Shadow Trial**
* Changed **skill** from **0.75** to **1.5**
* Changed **time** from **12.25** to **12.5**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.75**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **2.5**)
* Changed rowtype **hookshot** from **1** to **2.5**
* Changed rowtype **ms** from **5** to **5.5**

**3 Swords & 3 Shields**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3** to **2**

**3 Shields & 3 Tunics**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3.25** to **2.25**
* Changed subtype **map** from **4.5** to **3.5**

**Frog's HP**
* Changed subtype **hearts3** from **4** to **3**

**Beat the Fire Temple**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **11.25** to **10.5**
* Changed type **endon** from **-1** to **-0.5**
* Changed subtype **aganon** from **2** to **1**
* Added subtype **bossdoor** with value **1**
* Changed subtype **itemslots** from **4** to **3.75**
* Changed subtype **lightarrow** from **3.25** to **1**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **4** to **5.5**

**Open the Final Door of Water Trial**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **11.5** to **11.75**
* Removed type **lightarrow** (was **5**)
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.75**
* Added subtype **lightarrow** with value **2.5**
* Removed subtype **poachers** (was **2.5**)
* Changed rowtype **hookshot** from **0.5** to **2**
* Changed rowtype **ms** from **5** to **5.5**

**Obtain 16 Different Heart Pieces**
* Added type **lhadult** with value **1**
* Added type **lhboth** with value **-1**
* Added type **lhchild** with value **1**

**Light Arrows**
* Added type **inclacs** with value **100**
* Removed type **legitlacs** (was **100**)
* Added subtype **legitlacs** with value **2.5**

**Saria's Song**
* Changed rowtype **ms** from **0** to **-1**

**5 Zora area HPs**
* Changed type **irons** from **2** to **1**

**All 4 Wasteland/ Colossus area Skulltulas**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Removed subtype **gfadult** (was **0.25**)
* Removed subtype **gfboth** (was **-0.25**)

**8 Different Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**

**Beat the Deku Tree & Forest Temple**
* Added type **cganon** with value **1.75**
* Changed type **deku** from **5** to **3**
* Removed subtype **cganon** (was **1.75**)
* Removed subtype **czl** (was **1.25**)

**Open Forest Temple Boss Key Door**
* Changed type **claimcheck** from **10** to **5**
* Added subtype **bossdoor** with value **3**
* Changed subtype **bosskey** from **4.25** to **3**
* Changed rowtype **ms** from **3** to **1**

**Defeat Volvagia**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **10.75** to **10**
* Changed subtype **aganon** from **1** to **0.25**
* Added subtype **bossdoor** with value **1**
* Changed subtype **hearts3** from **3.5** to **2.5**
* Changed subtype **itemslots** from **4** to **3.75**
* Changed subtype **lightarrow** from **2.75** to **1**
* Changed rowtype **bottle** from **1.5** to **2**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **4.25** to **5.75**

**All 5 Skulltulas in Fire Temple**
* Changed **skill** from **0.5** to **1.25**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **1** to **2**

**Blue Gauntlets**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3** to **2**

**Spirit Temple Boss Key**
* Changed type **gfadult** from **3** to **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **aganon** from **1** to **0.5**
* Added subtype **bossdoor** with value **3**
* Changed subtype **bosskey** from **6** to **3.5**

**All 5 Skulltulas in Spirit Temple**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**

**6 Maps**
* Removed subtype **claimcheck** (was **3**)

**Obtain 3 Different Heart Containers**
* Added type **barinade** with value **3**
* Changed type **dc** from **3** to **2**
* Changed type **deku** from **5** to **3**
* Added type **lhadult** with value **1**
* Changed subtype **compass** from **4** to **3.5**
* Added subtype **legitlacs** with value **2.5**
* Changed subtype **map** from **4** to **3.5**
* Changed rowtype **ms** from **4** to **2.5**

**Farore's Wind**
* Removed subtype **gtunic** (was **0.25**)

**7 Different Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**

**Forest Temple Boss Key**
* Removed type **gfadult** (was **1**)
* Removed type **gtg** (was **1**)
* Added subtype **bossdoor** with value **1.5**
* Changed subtype **bosskey** from **4.25** to **3**
* Changed rowtype **ms** from **3** to **1**

**Defeat both Flare Dancers**
* Changed **skill** from **0.25** to **1**
* Changed **time** from **10** to **9.25**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.25**
* Changed rowtype **bottle** from **1.5** to **2**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **3.25** to **4.75**

**3 Tunics & 3 Boots**
* Changed type **irons** from **2** to **1**

**Double Defense**
* Removed subtype **gtunic** (was **0.25**)

**4 Bottles of Milk**
* Changed type **bottleslot** from **100** to **3.75**
* Added type **llrday** with value **3.5**
* Removed type **lonlon** (was **3.5**)
* Removed subtype **childreset** (was **1**)

**6 Different Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Removed type **quiver** (was **0.75**)
* Added subtype **quiver** with value **0.75**

**Win Bombchu Bowling Prize**
* Changed type **dc** from **3** to **2**
* Changed type **kd** from **3** to **2**
* Removed type **gfchild** (was **1**)

**Beat Jabu-Jabu's Belly**
* Added type **barinade** with value **3**
* Removed type **hpttg** (was **4.5**)
* Changed subtype **hearts3** from **4** to **3**

**Defeat Amy (Green Poe)**
* Removed type **gfadult** (was **3**)
* Removed type **gtg** (was **1**)

**Defeat Nabooru-Knuckle**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **bosskey** from **6** to **2**

**Open the Final Door of Forest Trial**
* Added type **childreset** with value **1.25**
* Changed type **deku** from **5** to **3**
* Removed type **aganon** (was **3**)
* Removed type **bganon** (was **-2.75**)
* Removed type **dmcchild** (was **0.75**)
* Changed subtype **bosskey** from **1** to **2**
* Added subtype **compass** with value **2**
* Changed subtype **firearrow** from **4** to **3**
* Added subtype **map** with value **2**
* Removed subtype **poachers** (was **1**)

**Open 2 Boss Key Doors**
* Changed type **shadowzl** from **2** to **1**
* Removed type **aganon** (was **3**)
* Removed type **bganon** (was **-2.75**)
* Removed type **cganon** (was **2.75**)
* Removed type **fire** (was **0.5**)
* Removed type **gtg** (was **0.5**)
* Removed type **morpha** (was **1**)
* Removed type **water** (was **2**)
* Added subtype **compass** with value **2**
* Added subtype **map** with value **3**

**3 Shields**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3** to **2**

**3 Swords & 3 Boots**
* Changed type **irons** from **2** to **1**

**7 Hearts (no duping)**
* Changed rowtype **ms** from **2.5** to **1**

**Fire Arrows**
* Added type **lhadult** with value **1**
* Removed type **water** (was **1.5**)

**All 4 Lon Lon Ranch area Skulltulas**
* Added type **llrnight** with value **2**
* Removed type **lonlon** (was **1.75**)
* Removed subtype **childreset** (was **1**)

**Defeat Barinade**
* Added type **barinade** with value **3**
* Removed type **hpttg** (was **4.5**)
* Changed subtype **hearts3** from **4** to **3**

**Obtain all 8 Small Keys in Fire Temple**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.5**

**Megaton Hammer**
* Changed **skill** from **0.25** to **1**
* Changed **time** from **8.5** to **8**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed subtype **itemslots** from **4** to **3.75**
* Changed rowtype **bottle** from **1.5** to **2**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **2.5** to **3.75**

**Shadow Temple Boss Key**
* Changed subtype **bossdoor** from **1.5** to **3**
* Changed subtype **bosskey** from **4.25** to **3.5**
* Changed rowtype **ms** from **2.25** to **4.25**

**Mirror Shield**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **gtg** (was **1.5**)
* Changed subtype **bosskey** from **3** to **2**

**1 Skulltula from each Child Dungeon**
* Changed subtype **compass** from **4** to **3.5**
* Changed subtype **map** from **4** to **3.5**

**3 Boss Keys**
* Removed type **aganon** (was **3**)
* Removed type **bganon** (was **-2.75**)
* Removed type **cganon** (was **2.75**)
* Changed subtype **map** from **4** to **3**
* Removed subtype **claimcheck** (was **1**)

**3 Boots**
* Changed type **irons** from **2** to **1**
* Changed rowtype **ms** from **3** to **4**

**All 4 Gerudo Valley area Skulltulas**
* Changed type **gfadult** from **2** to **2.5**
* Changed type **gfchild** from **2** to **2.5**

**5 Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Removed subtype **longshot** (was **1.5**)

**All 4 Skulltulas in Deku Tree**
* Changed type **deku** from **3** to **2**

**Map & Compass in Jabu-Jabu**
* Removed type **hpttg** (was **4.5**)

**Map & Compass in Fire Temple**
* Changed **skill** from **0** to **0.75**
* Changed **time** from **7.25** to **7**
* Added subtype **bossdoor** with value **1**
* Changed subtype **gtunic** from **0.75** to **0.25**
* Changed rowtype **bottle** from **1.5** to **2**
* Changed rowtype **hookshot** from **0.25** to **1.75**
* Changed rowtype **ms** from **2.75** to **3.75**

**3 Skulltulas in Water Temple**
* Added type **lhadult** with value **1**
* Added subtype **bossdoor** with value **1**
* Added subtype **bosskey** with value **1**
* Changed subtype **irons** from **1** to **0.5**

**Desert Colossus HP**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **bosskey** from **3** to **2**

**Silver Gauntlets**
* Changed type **gfadult** from **3** to **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed subtype **bosskey** from **3** to **2**

**Open the Final Door of Light Trial**
* Removed type **bganon** (was **-1.75**)
* Removed type **cganon** (was **1.75**)
* Changed subtype **bosskey** from **2.5** to **2**
* Changed rowtype **ms** from **2.25** to **4.25**

**Open 50 Rupee chest in Wasteland**
* Changed subtype **kd** from **2** to **0.5**
* Removed subtype **gfadult** (was **0.25**)
* Removed subtype **gfboth** (was **-0.25**)

**Forest Medallion**
* Changed type **pg** from **4** to **2.25**
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**

**Defeat Dark Link**
* Added type **lhadult** with value **1**
* Added subtype **bossdoor** with value **1**
* Added subtype **bosskey** with value **1**
* Changed rowtype **ms** from **7** to **5**

**Longshot**
* Added type **lhadult** with value **1**
* Added subtype **bossdoor** with value **1**
* Added subtype **bosskey** with value **1**
* Changed rowtype **ms** from **7** to **5**

**Bronze Gauntlets**
* Added subtype **bosskey** with value **2**

**Open the Final Door of Fire Trial**
* Changed subtype **bosskey** from **3.5** to **2**
* Changed subtype **gtunic** from **0.75** to **0.5**

**6 Hearts**
* Changed rowtype **ms** from **1.75** to **0.5**

**Obtain 12 Different Heart Pieces**
* Added type **lhadult** with value **1**
* Added type **lhboth** with value **-1**
* Added type **lhchild** with value **1**

**Epona's Song**
* Added type **llrday** with value **3.5**
* Removed type **lonlon** (was **3.5**)
* Removed subtype **childreset** (was **1**)

**37th Heart Piece (Child Fortress)**
* Changed subtype **kd** from **2** to **0.5**
* Removed subtype **gfadult** (was **0.25**)
* Removed subtype **gfboth** (was **-0.25**)

**4 Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Removed subtype **longshot** (was **0.75**)

**Boomerang**
* Removed type **hpttg** (was **4.5**)

**4 Unused Keys in Forest Temple**
* Changed rowtype **ms** from **3** to **2**

**Map & Compass in Water Temple**
* Added type **lhadult** with value **1**
* Added type **lhboth** with value **-1**
* Added type **lhchild** with value **1**
* Changed type **water** from **3** to **2**
* Added subtype **bossdoor** with value **1**

**Beat the Water Temple**
* Added type **lhadult** with value **1**
* Added subtype **bossdoor** with value **2**

**Beat the Shadow Temple**
* Removed type **legitlacs** (was **100**)
* Added subtype **legitlacs** with value **2.5**
* Changed rowtype **ms** from **10** to **5**

**Requiem of Spirit**
* Changed rowtype **ms** from **0.5** to **0**

**500 Rupees**
* Changed rowtype **ms** from **7** to **10**

**3 Unused Keys in Gerudo Training Grounds**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**

**Plant bean in Death Mountain Crater**
* Changed rowtype **ms** from **0** to **-2**

**Water Temple Boss Key**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Removed type **water** (was **1**)
* Changed subtype **bosskey** from **4.25** to **3.5**
* Added subtype **longshot** with value **1**

**Water Medallion**
* Added type **lhadult** with value **1**
* Removed type **gfadult** (was **2**)
* Added subtype **bossdoor** with value **2**
* Added subtype **gfadult** with value **2**
* Changed subtype **hpttg** from **4.5** to **2.75**
* Changed subtype **sariattg** from **4.5** to **2.75**

**Golden Gauntlets**
* Changed subtype **bosskey** from **2.5** to **2**
* Changed rowtype **ms** from **0** to **2**

**2 Boss Keys**
* Changed type **shadowzl** from **2** to **1**
* Removed type **aganon** (was **3**)
* Removed type **bganon** (was **-2.75**)
* Removed type **cganon** (was **2.75**)
* Removed subtype **claimcheck** (was **1**)

**Clear 4 Silver Rupee Rooms**
* Changed type **shadow** from **1** to **5**

**Fill all 4 Bottle Slots**
* Changed type **bottleslot** from **4.5** to **3.75**

**All 3 Kokiri Forest area Skulltulas**
* Removed type **deku** (was **0.25**)

**Bullet Bag (40)**
* Changed type **deku** from **3** to **2**
* Removed subtype **cganon** (was **1**)
* Removed subtype **czl** (was **1**)

**Milk**
* Added type **llrday** with value **3.5**
* Removed type **lonlon** (was **3.5**)
* Changed subtype **bottleslot** from **4.5** to **3.75**
* Removed subtype **childreset** (was **1**)

**Ice Arrows**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Changed subtype **kd** from **2** to **0.5**

**Iron Boots**
* Changed type **irons** from **2** to **1**

**Defeat a White Wolfos**
* Changed type **gfadult** from **3** to **2.5**
* Changed type **gfboth** from **-3** to **-2.5**
* Changed type **gfchild** from **3** to **2.5**
* Changed type **irons** from **1.5** to **0.75**

**Beat the Deku Tree**
* Added type **cganon** with value **1.75**
* Changed type **deku** from **5** to **3**
* Removed subtype **cganon** (was **1.75**)
* Removed subtype **czl** (was **1.25**)

**Beat Dodongo's Cavern**
* Changed type **dc** from **3** to **2**

**Defeat Morpha**
* Added type **lhadult** with value **1**
* Changed subtype **bossdoor** from **0.5** to **2**

**Defeat Bongo-Bongo**
* Removed type **legitlacs** (was **100**)
* Added subtype **legitlacs** with value **2.5**
* Changed rowtype **ms** from **10** to **5**

**Giant's Wallet**
* Changed rowtype **ms** from **6** to **10**

**7 Different Bottled Contents**
* Changed **skill** from **0** to **0.75**
* Changed **time** from **3.5** to **4.5**
* Changed type **bottleslot** from **4.5** to **3.75**

**Ruto's Letter**
* Changed subtype **bottleslot** from **4.5** to **3.75**

**Fairy Slingshot**
* Changed type **deku** from **2.5** to **2**
* Removed subtype **cganon** (was **1**)
* Removed subtype **czl** (was **0.5**)

**Map & Compass in Deku Tree**
* Changed type **deku** from **3** to **2**
* Removed subtype **cganon** (was **1**)
* Removed subtype **czl** (was **0.5**)

**Defeat Queen Gohma**
* Added type **cganon** with value **1.25**
* Changed type **deku** from **5** to **3**
* Removed subtype **cganon** (was **1.25**)
* Removed subtype **czl** (was **1**)

**Silver Scale**
* Changed subtype **bottleslot** from **4** to **3**

**Defeat King Dodongo**
* Changed type **dc** from **3** to **2**

**Fire Temple Boss Key**
* Added subtype **bossdoor** with value **1**
* Removed subtype **gtunic** (was **0.25**)

**Ganon's Castle Boss Key**
* Changed subtype **bosskey** from **4.25** to **3.25**
* Changed rowtype **ms** from **0** to **2**

**5 Hearts**
* Changed rowtype **ms** from **1** to **0**

**Lon Lon Ranch HP**
* Added type **llrboth** with value **-1**
* Added type **llrday** with value **1**
* Added type **llrnight** with value **1**
* Removed type **lonlon** (was **1.75**)

**Bolero of Fire**
* Removed subtype **gtunic** (was **0.25**)

**Bomb Bag (30)**
* Removed type **bbprize** (was **1.5**)
* Added subtype **bbprize** with value **1.5**

**Defeat a Skull Kid**
* Removed type **forest** (was **0.25**)

## v10.5.1 (2025-06-20)

### TL;DR

Timing and synergy changes in a few areas. No new goals.

- Adjusted a few goal times which incorrectly included the `endon` time. Most notable are Beat Jabu goals and "Silver Gauntlets"
- Adjustments for new goal times after recent timings. Most notable are "5 Top Row Songs" and "4 Bottles of Milk"
- Added a few new synergies to handle RBA traps that require Back in Time showing up with Back in Time goals: `bulletbagchild2`, `silverscale`, `silverscalechild2`
  -  These are set up similar to the recently added `spiritzl` synergy which has the `min -2` synergy filter, which only activates if the targeted goal (Bullet Bag, Silver Scale) plus 2 goals with subtype synergy (expected to be an RBA trap goal + Back in Time goal) are all present
- Added a `jjump` synergy to account for antisynergies with "4 Bottles of Milk" and goals which do Jungle Jump
- Miscellaneous adjustments based on strong rows
  - Adding missing `marketgs` to ChildZL goals, Map/Compass/Boss Key synergies to X Different Heart Pieces goals, a few other missing or incorrect synergies
- Renamed a few synergies to clarify their usage. Notably `childchu` to `chucojiro` to reflect that this is for antisynergies with needing both Bottom of the Well bombchus and Cojiro, and `texttransfer` to `sariattg` and adding a `hpttg` for goals which use Glitched HP Text for Text Transfer Glitch (TTG). Removed some 0 synergies from the `chucojiro` column in cases where Child Cojiro is easily obtained, to avoid incorrect antisynergies
- Added a `shadowzl` synergy with `min -2` synergy filter to handle triple goal synergies which benefit from Shadow Temple with Zelda's Lullaby which weren't previously handled, specifically Boss Key goals
- Adjusted the time of a couple long goals ("Clear 10 Silver Rupee Rooms", "Quiver (50)")

### Changed goals

**Open All 6 Gold Rupee Chests**
* Changed **time** from **18.5** to **16.5**
* Changed type **selfsynergy** from **-1** to **-3**

**Fill 20 Item Inventory Slots**
* Changed **time** from **19** to **18.5**
* Changed type **gfadult** from **2.5** to **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **botw** (was **0**)
* Added subtype **childreset** with value **0.5**
* Added subtype **shadowzl** with value **2**
* Added subtype **softsoil** with value **3**

**5 Top Row Songs**
* Changed **time** from **18.25** to **14.25**
* Added type **czl** with value **5.75**
* Changed type **saria** from **4.75** to **2.75**
* Added type **sariattg** with value **4.5**
* Removed type **child2** (was **2.5**)
* Removed type **forest** (was **3**)
* Removed type **pg** (was **2.25**)
* Removed type **poachers** (was **3.5**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **child2** with value **2**
* Added subtype **swords** with value **0.5**
* Removed subtype **aganon** (was **0.25**)
* Removed subtype **bothzl** (was **-3.5**)
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **chuczl** (was **1.5**)
* Removed subtype **czl** (was **3.5**)

**Defeat 10 Different Stalfos**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **18** to **17**
* Added type **endon** with value **-0.5**
* Added type **jjump** with value **1**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**

**1 Unused Small Key in each Adult Dungeon**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**

**Clear 10 Silver Rupee Rooms**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **17.5** to **18.5**
* Changed type **bganon** from **-1.75** to **-0.75**
* Changed type **cganon** from **1.75** to **0.75**
* Added type **endon** with value **-0.5**
* Added subtype **shadowzl** with value **2**

**7 Maps**
* Changed **time** from **17.5** to **16.5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed rowtype **bottle** from **100** to **1**

**Open 3 Boss Key Doors**
* Added type **shadowzl** with value **2**

**All 3 Elemental Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **1.75**
* Added subtype **sariattg** with value **1.75**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **1.75**)

**All 8 Skulltulas in Bottom of the Well & Shadow Temple**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Added subtype **shadowzl** with value **2**

**1 Skulltula from each Adult Dungeon**
* Added subtype **saria** with value **1.5**
* Added subtype **shadowzl** with value **2**

**10 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **itemslots** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **chuczl** (was **1.5**)

**3 Swords, Tunics, Boots, and Shields**
* Changed **time** from **15.5** to **16.5**
* Changed type **selfsynergy** from **-2** to **-1**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)

**Two Fairy Spells**
* Changed subtype **child2** from **5.5** to **2.5**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **marketgs** with value **2**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Beat Dodongo's Cavern & Fire Temple**
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**
* Removed subtype **child2** (was **1.5**)

**Beat Jabu-Jabu's Belly & Water Temple**
* Changed **time** from **15.5** to **14.5**
* Added type **hpttg** with value **4.5**

**9 Hearts (no duping)**
* Changed **time** from **15** to **18**
* Changed type **selfsynergy** from **-3** to **0**

**Obtain 4 Different Heart Containers**
* Changed **time** from **14.75** to **15.75**
* Changed type **selfsynergy** from **-1** to **0**
* Added subtype **aganon** with value **1.25**
* Added subtype **bganon** with value **-1.25**
* Added subtype **bosskey** with value **2**

**All 4 Market area Skulltulas**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**

**All 9 Soft Soil Skulltulas**
* Changed **skill** from **1** to **1.5**
* Removed type **child2** (was **4**)
* Removed type **childchu** (was **0**)
* Added subtype **bosskey** with value **2**
* Added subtype **child2** with value **2**
* Added subtype **gfboth** with value **-0.25**
* Added subtype **hearts3** with value **1**
* Added subtype **hearts4** with value **0.5**
* Added subtype **map** with value **3**
* Added subtype **swords** with value **0.5**

**Biggoron's Sword**
* Removed type **swords** (was **1**)
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **3.5**
* Added subtype **sariattg** with value **3.5**
* Added subtype **shadowzl** with value **2**
* Added subtype **swords** with value **1**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **3.5**)

**Green Gauntlets**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **child2** with value **2.5**
* Added subtype **map** with value **2**
* Added subtype **marketgs** with value **2**
* Added subtype **shadowzl** with value **2**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**All 5 Skulltulas in Water Temple**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Map & Compass in Spirit Temple**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Clear 8 Silver Rupee Rooms**
* Changed type **bganon** from **-1.75** to **-0.75**
* Changed type **cganon** from **1.75** to **0.75**
* Added type **endon** with value **-0.5**
* Added subtype **shadowzl** with value **2**

**Din's Fire**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed subtype **marketgs** from **4** to **2**
* Added subtype **shadowzl** with value **2**

**Goron Bracelet**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**

**All 5 Skulltulas in Shadow Temple**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Open the Final Door of Spirit Trial**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Quiver (50)**
* Changed **skill** from **0** to **0.5**
* Changed **time** from **12.5** to **13.5**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Defeat Meg (Purple Poe)**
* Added type **jjump** with value **1**

**Obtain all 5 Small Keys in Shadow Temple**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Obtain 16 Different Heart Pieces**
* Changed **time** from **12.25** to **10.25**
* Added type **gfboth** with value **-2**
* Added type **gfchild** with value **2**
* Changed type **selfsynergy** from **-1** to **-3**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **3**
* Added subtype **map** with value **3**
* Added subtype **spirithover** with value **1**
* Removed subtype **spirit** (was **1**)

**Nayru's Love**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Changed rowtype **hookshot** from **2.5** to **1**

**Fire Medallion**
* Removed subtype **child2** (was **1.5**)

**3 Swords & 3 Shields**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)

**Frog's HP**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscalechild2** with value **6**

**Beat the Fire Temple**
* Removed subtype **child2** (was **1.5**)

**6 Maps**
* Changed **time** from **10.5** to **9.75**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Changed rowtype **bottle** from **1.5** to **1**

**Obtain 3 Different Heart Containers**
* Changed **time** from **10.5** to **9.5**
* Changed type **selfsynergy** from **-1** to **-2**
* Added subtype **aganon** with value **1.25**
* Added subtype **bganon** with value **-1.25**
* Added subtype **bosskey** with value **2**

**Light Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **4.25**
* Added subtype **sariattg** with value **4.25**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **4.25**)

**Saria's Song**
* Added type **chucojiro** with value **0**
* Added type **sariattg** with value **4.5**
* Removed type **childchu** (was **0**)
* Removed type **texttransfer** (was **4.5**)
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**

**4 Bottles of Milk**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **10.75** to **9**
* Added subtype **jjump** with value **-1**

**5 Zora area HPs**
* Added type **hpttg** with value **4.5**
* Added type **jabu** with value **1.5**
* Added type **rang** with value **2.75**
* Added subtype **marketgs** with value **2**
* Changed rowtype **ms** from **100** to **0**

**All 4 Wasteland/ Colossus area Skulltulas**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**

**8 Different Unused Keys in Gerudo Training Grounds**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)
* Changed rowtype **ms** from **7** to **4**

**Beat the Deku Tree & Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**

**Defeat Volvagia**
* Removed subtype **child2** (was **1.5**)

**Blue Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**Spirit Temple Boss Key**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **hpttg** with value **4.5**
* Added subtype **sariattg** with value **4.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)
* Removed subtype **texttransfer** (was **4.5**)

**9 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **itemslots** with value **1**
* Removed subtype **childchu** (was **-1.5**)

**Farore's Wind**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**7 Different Unused Keys in Gerudo Training Grounds**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Beat Jabu-Jabu's Belly**
* Changed **time** from **9.75** to **8.75**
* Added type **hpttg** with value **4.5**

**Forest Temple Boss Key**
* Added subtype **poachers** with value **2.25**

**4 Skulltulas in Shadow Temple**
* Changed **time** from **9.5** to **8.25**
* Added subtype **shadowzl** with value **2**

**Open 5 Gold Rupee Chests**
* Changed **time** from **8.75** to **7.75**
* Changed type **selfsynergy** from **0** to **-1**

**Double Magic**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**Double Defense**
* Added type **aganon** with value **1**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **aganon** (was **0.5**)
* Removed subtype **childchu** (was **-1.5**)

**Win Bombchu Bowling Prize**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Removed type **gtg** (was **1**)

**Silver Gauntlets**
* Changed **time** from **8.75** to **7.75**

**Open the Final Door of Forest Trial**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Open 2 Boss Key Doors**
* Added type **shadowzl** with value **2**

**3 Swords & 3 Boots**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)

**Fire Arrows**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Keaton Mask**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)
* Added subtype **shadowzl** with value **2**

**All 4 Lon Lon Ranch area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Defeat Barinade**
* Changed **time** from **8.5** to **8.25**
* Added type **hpttg** with value **4.5**

**Fairy Bow**
* Added type **jjump** with value **1**

**All 8 Death Mountain area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Shadow Temple Boss Key**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**8 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**3 Boss Keys**
* Added type **shadowzl** with value **2**

**All 4 Gerudo Valley area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Gerudo's Card**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **7.75** to **8**

**Map & Compass in Jabu-Jabu**
* Added type **hpttg** with value **4.5**

**3 Skulltulas in Water Temple**
* Changed subtype **bbprize** from **-4** to **-2**

**Open the Final Door of Light Trial**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **shadowzl** with value **2**
* Removed subtype **childchu** (was **-1.5**)

**5 Maps**
* Changed **time** from **7** to **6.5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Obtain 12 Different Heart Pieces**
* Changed **time** from **7** to **6**
* Changed type **selfsynergy** from **-1** to **-2**
* Added subtype **bosskey** with value **1**
* Added subtype **compass** with value **1.5**
* Added subtype **gfboth** with value **-1**
* Added subtype **gfchild** with value **1**
* Added subtype **map** with value **1.5**

**Open 50 Rupee chest in Wasteland**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**
* Removed subtype **child2** (was **2**)

**Forest Medallion**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **hpttg** with value **3.75**
* Added subtype **sariattg** with value **3.75**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-1**)
* Removed subtype **texttransfer** (was **3.75**)

**Defeat Dark Link**
* Changed subtype **bbprize** from **-4** to **-2**

**Longshot**
* Changed subtype **bbprize** from **-4** to **-2**

**Bronze Gauntlets**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**

**Open the Final Door of Fire Trial**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **6.5** to **7**
* Changed subtype **gtunic** from **0.25** to **0.75**

**7 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**All 8 Kakariko area Skulltulas**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**37th Heart Piece (Child Fortress)**
* Removed type **childchu** (was **0**)
* Added subtype **gfboth** with value **-0.25**
* Removed subtype **child2** (was **2**)

**Boomerang**
* Added type **hpttg** with value **4.5**

**4 Unused Keys in Forest Temple**
* Added subtype **saria** with value **1.5**

**500 Rupees**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
* Removed subtype **childchu** (was **-1**)

**All 5 Skulltulas in Dodongo's Cavern**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **5.25** to **5.5**

**Beat the Forest Temple**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscalechild2** with value **3**

**Water Medallion**
* Added subtype **hpttg** with value **4.5**
* Added subtype **sariattg** with value **4.5**
* Removed subtype **childchu** (was **-1**)
* Removed subtype **texttransfer** (was **4.5**)

**6 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**2 Boss Keys**
* Added type **shadowzl** with value **2**

**Clear 4 Silver Rupee Rooms**
* Added subtype **map** with value **2**
* Added subtype **shadowzl** with value **2**

**Bullet Bag (40)**
* Added type **bulletbagchild2** with value **6**
* Added subtype **cganon** with value **1**
* Added subtype **compass** with value **2**
* Added subtype **czl** with value **1**
* Added subtype **map** with value **2**

**Iron Boots**
* Changed rowtype **ms** from **2** to **1.25**

**Beat Dodongo's Cavern**
* Removed type **endon** (was **-1**)
* Removed type **gfadult** (was **2**)
* Added subtype **gfadult** with value **2**

**Defeat Phantom Ganon**
* Added subtype **bulletbagchild2** with value **2.5**
* Added subtype **silverscalechild2** with value **2.5**

**Plant bean in Death Mountain Crater**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **4.5** to **5**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Map & Compass in Shadow Temple**
* Added subtype **shadowzl** with value **2**

**4 Songs**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Giant's Wallet**
* Changed subtype **bulletbag** from **-3** to **-6**
* Added subtype **bulletbagchild2** with value **6**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-6**
* Added subtype **silverscalechild2** with value **6**
* Removed subtype **childchu** (was **-1**)

**4 Maps**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Blue Fire**
* Removed subtype **incmilkbottles** (was **-2**)

**All 3 Skulltulas in Ice Cavern**
* Changed rowtype **ms** from **1** to **2**

**Fairy Slingshot**
* Added subtype **cganon** with value **1**
* Added subtype **czl** with value **0.5**

**Map & Compass in Deku Tree**
* Added subtype **cganon** with value **1**
* Added subtype **czl** with value **0.5**

**Defeat Queen Gohma**
* Changed subtype **czl** from **0.5** to **1**

**3 Swords & 3 Tunics**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)

**Blue Potion**
* Added subtype **bulletbag** with value **-3**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1.5**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1.5**)

**Silver Scale**
* Added type **silverscale** with value **100**
* Added type **silverscalechild2** with value **6**
* Removed type **cuccorba** (was **-6**)

**All 3 Skulltulas in Bottom of the Well**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

**Defeat King Dodongo**
* Removed type **endon** (was **-0.5**)

**3 Swords**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-1**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Removed subtype **childchu** (was **-1**)

**Exactly 30 Deku Sticks**
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **chucojiro** with value **-0.5**
* Removed subtype **childchu** (was **-0.5**)

**Quiver (40)**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Bolero of Fire**
* Added subtype **lightarrow** with value **-1.5**

**Giant's Knife**
* Removed type **swords** (was **1**)
* Added subtype **bulletbagchild2** with value **3**
* Added subtype **silverscale** with value **-3**
* Added subtype **silverscalechild2** with value **3**
* Added subtype **swords** with value **1**

**Bomb Bag (30)**
* Changed type **bbprize** from **2.5** to **1.5**
* Added subtype **chucojiro** with value **-1.5**
* Removed subtype **childchu** (was **-1.5**)

**Bullet Bag (50)**
* Added type **bulletbagchild2** with value **6**

**Map & Compass in Bottom of the Well**
* Added type **chucojiro** with value **0**
* Removed type **childchu** (was **0**)

## v10.5.1 short (2025-06-20)

### TL;DR

- Switched the order of the skill and selfsynergy synergy columns in the spreadsheet 
- Added selfsynergy value 0 to goals which previously had it as empty
- Added a few `endon` timing to goals
- Other minor timing and synergy adjustments

### Changed goals

**4 Compasses**
* Changed **skill** from **-4** to **0**
* Added type **selfsynergy** with value **-4**

**Din's Fire**
* Added type **selfsynergy** with value **0**

**Farore's Wind**
* Added type **selfsynergy** with value **0**

**3 Songs**
* Added type **selfsynergy** with value **0**

**20 Different Skulltulas**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Obtain 12 Different Heart Pieces**
* Added type **selfsynergy** with value **0**

**Plant 7 Magic Beans**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Goron Bracelet**
* Added type **selfsynergy** with value **0**

**Clear 4 Silver Rupee Rooms**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**Double Magic**
* Added type **selfsynergy** with value **0**

**Get Bombchu chest in Spirit Temple**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**4 Maps**
* Changed **skill** from **-3** to **0**
* Added type **selfsynergy** with value **-3**

**6 Hearts**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Win Bombchu Bowling Prize**
* Added type **selfsynergy** with value **0**

**8 Magic Beans**
* Added type **selfsynergy** with value **0**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **10.75** to **9.75**
* Changed type **endon** from **-1** to **-1.25**
* Added type **selfsynergy** with value **0**

**Defeat 3 Different Stalfos**
* Added type **endon** with value **-1**
* Added type **selfsynergy** with value **0**

**Skull Mask**
* Added type **selfsynergy** with value **0**

**Magic Bar**
* Added type **selfsynergy** with value **0**

**Beat Dodongo's Cavern**
* Changed **time** from **10** to **9**
* Added type **selfsynergy** with value **0**

**Zora's Sapphire**
* Added type **selfsynergy** with value **0**

**Gerudo's Card**
* Added type **selfsynergy** with value **0**

**1 Skulltula from each Child Dungeon**
* Changed **skill** from **-3.5** to **0**
* Added type **selfsynergy** with value **-3.5**

**Plant 6 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Goron's Ruby**
* Added type **selfsynergy** with value **0**

**Defeat Barinade**
* Changed type **endon** from **-0.5** to **-0.75**
* Added type **selfsynergy** with value **0**

**All 7 Child Kakariko area Skulltulas**
* Added type **selfsynergy** with value **0**

**Saria's Song**
* Added type **selfsynergy** with value **0**

**Both Child Wasteland/ Colossus area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 5 Child Death Mountain area Skulltulas**
* Added type **selfsynergy** with value **0**

**Map & Compass in Jabu-Jabu**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**6 Different Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**15 Different Skulltulas**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**3 Compasses**
* Added type **selfsynergy** with value **0**

**7 Different Bottled Contents**
* Added type **selfsynergy** with value **0**

**Keaton Mask**
* Added type **selfsynergy** with value **0**

**All 4 Lon Lon Ranch area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 4 Skulltulas in Deku Tree**
* Added type **selfsynergy** with value **0**

**Beat the Deku Tree**
* Added type **selfsynergy** with value **0**

**Kokiri's Emerald**
* Added type **selfsynergy** with value **0**

**All 5 Skulltulas in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Defeat King Dodongo**
* Added type **selfsynergy** with value **0**

**Fill all 4 Bottle Slots**
* Added type **selfsynergy** with value **0**

**7 Magic Beans**
* Added type **selfsynergy** with value **0**

**Both Hyrule Field area Skulltulas**
* Added type **selfsynergy** with value **0**

**All 4 Skulltulas in Jabu-Jabu**
* Changed **time** from **7.75** to **8.75**
* Added type **selfsynergy** with value **0**

**Epona's Song**
* Added type **selfsynergy** with value **0**

**Boomerang**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**5 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**Requiem of Spirit**
* Added type **selfsynergy** with value **0**

**3 Maps**
* Added type **selfsynergy** with value **0**

**Milk**
* Added type **selfsynergy** with value **0**

**Ganon's Castle Boss Key**
* Added type **selfsynergy** with value **0**

**All 3 Child Lake Hylia Skulltulas**
* Added type **selfsynergy** with value **0**

**Defeat Big Octo**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Open 50 Rupee Chest in Wasteland**
* Added type **selfsynergy** with value **0**

**5 Hearts**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Obtain 8 Different Heart Pieces**
* Added type **selfsynergy** with value **0**

**6 Magic Beans**
* Added type **selfsynergy** with value **0**

**Blue Fire**
* Added type **selfsynergy** with value **0**

**Bomb Bag (30)**
* Added type **selfsynergy** with value **0**

**All 4 Child Zora's Domain area Skulltulas**
* Added type **selfsynergy** with value **0**

**37th Heart Piece (Child Fortress)**
* Added type **selfsynergy** with value **0**

**4 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**200 Rupees**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Exactly 30 Deku Sticks**
* Added type **selfsynergy** with value **0**

**Defeat all Lizalfos in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Defeat a White Wolfos**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Adult's Wallet**
* Changed **skill** from **-2** to **0**
* Added type **selfsynergy** with value **-2**

**Plant 5 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Both Child Gerudo Valley area Skulltulas**
* Added type **selfsynergy** with value **0**

**Defeat Queen Gohma**
* Added type **selfsynergy** with value **0**

**3 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**Ruto's Letter**
* Added type **selfsynergy** with value **0**

**Ice Arrows**
* Added type **endon** with value **-0.5**
* Added type **selfsynergy** with value **0**

**Both Child Kokiri Forest area Skulltulas**
* Added type **selfsynergy** with value **0**

**Map & Compass in Deku Tree**
* Added type **selfsynergy** with value **0**

**Bullet Bag (40)**
* Added type **selfsynergy** with value **0**

**Map & Compass in Dodongo's Cavern**
* Added type **selfsynergy** with value **0**

**Silver Scale**
* Added type **selfsynergy** with value **0**

**Golden Scale**
* Added type **selfsynergy** with value **0**
* Added subtype **bottle** with value **1**

**Both Gerudo Valley HPs**
* Added type **selfsynergy** with value **0**

**2 Unused Keys in Gerudo Training Grounds**
* Added type **selfsynergy** with value **0**

**5 Magic Beans**
* Added type **selfsynergy** with value **0**

**Plant bean in Death Mountain Crater**
* Added type **selfsynergy** with value **0**

**Both Child Lost Woods area Skulltulas**
* Added type **selfsynergy** with value **0**

**Both HPs in Death Mountain Crater**
* Added type **selfsynergy** with value **0**

**Fairy Slingshot**
* Added type **selfsynergy** with value **0**

**Open 3 Gold Rupee Chests**
* Added type **selfsynergy** with value **0**

**Lon Lon Ranch HP**
* Added type **selfsynergy** with value **0**

**All 3 Skulltulas in Bottom of the Well**
* Added type **selfsynergy** with value **0**

**Plant 4 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Red Potion**
* Added type **selfsynergy** with value **0**

**Green Potion**
* Added type **selfsynergy** with value **0**

**Bottled Fairy**
* Added type **selfsynergy** with value **0**

**Bottled Poe**
* Added type **selfsynergy** with value **0**

**Plant 3 Magic Beans**
* Changed **skill** from **-0.5** to **0**
* Added type **selfsynergy** with value **-0.5**

**Defeat a Skull Kid**
* Added type **selfsynergy** with value **0**

**2 Skulltulas in Lon Lon Ranch**
* Added type **selfsynergy** with value **0**

**Exactly 20 Deku Sticks**
* Added type **selfsynergy** with value **0**

**30 Deku Nuts**
* Added type **selfsynergy** with value **0**

**Lost Dog HP**
* Added type **selfsynergy** with value **0**

**Bullet Bag (50)**
* Added type **selfsynergy** with value **0**

**Fairy Ocarina**
* Added type **selfsynergy** with value **0**
* Added subtype **magic** with value **1**
* Removed subtype **bottle** (was **1**)

**Lens of Truth**
* Added type **selfsynergy** with value **0**

**Map & Compass in Bottom of the Well**
* Added type **selfsynergy** with value **0**

**99 Rupees**
* Added type **selfsynergy** with value **0**

**2 Shields**
* Added type **selfsynergy** with value **0**

## v10.5 (2024-12-27)

### Added goals
* Goal *3 Swords* was added
* Goal *4 Bottles of Milk* was added
* Goal *5 Top Row Songs* was added
* Goal *All 9 Soft Soil Skulltulas* was added
* Goal *Beat the Deku Tree & Forest Temple* was added
* Goal *Beat Dodongo's Cavern & Fire Temple* was added
* Goal *Beat Jabu-Jabu's Belly & Water Temple* was added
* Goal *All 8 Skulltulas in Bottom of the Well & Shadow Temple* was added
* Goal *All 8 Skulltulas in Ice Cavern & Spirit Temple* was added


### Changed goals

**Fill 20 Item Inventory Slots**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-3** to **-4**
* Added type **spiritzl** with value **2**
* Removed type **bothzl** (was **-4.5**)
* Removed type **fortress** (was **3**)
* Removed type **jabu** (was **1.5**)
* Removed type **rang** (was **2.75**)
* Removed type **spirit** (was **2**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **child2** from **3** to **1**
* Changed subtype **czl** from **4.5** to **3.5**
* Changed subtype **longshot** from **3** to **2**
* Added subtype **rang** with value **2**
* Changed subtype **skulls** from **0.5** to **1.5**

**Open All 6 Gold Rupee Chests**
* Changed **time** from **18.25** to **18.5**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-2** to **-1**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)

**Both Rusty Switches in Spirit Temple**
* Changed **time** from **18.25** to **16.75**
* Added type **gfadult** with value **2.5**
* Changed type **lightarrow** from **8** to **5**
* Removed type **fortress** (was **2.5**)
* Added subtype **longshot** with value **0.25**
* Changed subtype **skulls** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Clear 10 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Changed type **spirit** from **2** to **7**
* Removed type **fortress** (was **1.5**)
* Changed subtype **bosskey** from **5** to **3**
* Changed subtype **compass** from **6.5** to **4**
* Changed subtype **map** from **9** to **6**
* Added subtype **poachers** with value **0.5**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**3 Swords, Tunics, Boots, and Shields**
* Changed **time** from **17.25** to **15.5**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-1** to **-2**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Added type **wallet** with value **1**
* Removed type **fortress** (was **2.5**)
* Added subtype **childchu** with value **-1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1.5** to **3**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**9 Hearts (no duping)**
* Changed **time** from **17** to **15**
* Changed subtype **skulls** from **1** to **2.5**

**30 Different Skulltulas**
* Changed **time** from **16.5** to **14.5**
* Added subtype **wallet** with value **1**

**All 3 Elemental Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**

**1 Skulltula from each Adult Dungeon**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Removed type **gtg** (was **1**)
* Changed subtype **poachers** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**10 Songs**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **spiritzl** with value **2**

**Two Fairy Spells**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2** to **1.5**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **7.75**)
* Removed type **fortress** (was **2.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.75** to **2.5**
* Added subtype **spiritzl** with value **2**
* Changed rowtype **ms** from **0** to **4.25**

**All 4 Market area Skulltulas**
* Changed **skill** from **0.5** to **0.25**
* Changed **time** from **16** to **15**
* Added type **storms** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Added subtype **rang** with value **0.5**
* Changed subtype **skulls** from **2** to **3**

**Map & Compass in Spirit Temple**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **15.75** to **14.25**
* Added type **gfadult** with value **3**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Defeat 4 Different Iron Knuckles**
* Changed **time** from **16** to **13.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **4** to **3**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**
* Changed rowtype **ms** from **7** to **2.75**

**Beat the Spirit Temple**
* Changed **skill** from **1** to **1.5**
* Changed **time** from **15.75** to **16.25**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**

**3 Shields & 3 Boots**
* Changed **time** from **15** to **13**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1.5** to **3**
* Added subtype **spiritzl** with value **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Obtain 4 Different Heart Containers**
* Added subtype **skulls** with value **1.75**

**1 Unused Small Key in each Adult Dungeon**
* Changed **time** from **14.25** to **17.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-3** to **0**
* Removed type **fortress** (was **2.5**)
* Removed type **gtg** (was **1**)
* Changed subtype **poachers** from **1** to **2**
* Added subtype **spiritzl** with value **2**

**Open 3 Boss Key Doors**
* Changed **time** from **14.5** to **16.5**
* Changed type **selfsynergy** from **-2** to **0**
* Changed subtype **hearts4** from **1.25** to **2**

**7 Compasses**
* Changed **time** from **14.5** to **17.5**
* Changed type **selfsynergy** from **-3** to **0**
* Added type **spiritzl** with value **2**
* Changed subtype **hearts4** from **2** to **2.5**
* Changed subtype **skulls** from **1** to **3**

**7 Maps**
* Changed **time** from **14.5** to **17.5**
* Changed type **selfsynergy** from **-3** to **0**
* Changed subtype **skulls** from **0.75** to **3**

**Defeat 10 Different Stalfos**
* Changed **time** from **14** to **18**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Changed type **selfsynergy** from **-3** to **0**
* Removed type **fortress** (was **3**)
* Changed subtype **bothzl** from **-2.5** to **-2**
* Changed subtype **czl** from **2.5** to **2**

**Biggoron's Sword**
* Added type **gfadult** with value **1.5**
* Added type **incknife** with value **100**
* Added type **suns** with value **2.5**
* Removed type **fortress** (was **2**)
* Removed type **incsword** (was **100**)
* Changed subtype **bbprize** from **-1.75** to **-6**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Added subtype **spiritzl** with value **2**

**Green Gauntlets**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **bulletbag** from **-3** to **-6**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**All 5 Skulltulas in Water Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **poachers** (was **3.5**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **irons** from **2** to **1**
* Added subtype **poachers** with value **2**
* Removed subtype **chuczl** (was **2**)
* Removed subtype **spirit** (was **-1**)

**Defeat Twinrova**
* Changed **skill** from **1** to **1.5**
* Changed **time** from **14.5** to **15**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**

**Clear 8 Silver Rupee Rooms**
* Added type **gfadult** with value **1.5**
* Changed type **spirit** from **2** to **5**
* Removed type **fortress** (was **1.5**)
* Added subtype **poachers** with value **0.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Din's Fire**
* Changed type **chuczl** from **2** to **1.5**
* Removed type **bothzl** (was **-1.25**)
* Added subtype **bothzl** with value **-1.25**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**Goron Bracelet**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Added subtype **spiritzl** with value **2**

**Fire Medallion**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **13.5** to **12.25**
* Changed subtype **skulls** from **0.25** to **1.5**
* Removed subtype **pg** (was **1**)

**Free all 9 Gorons in Fire Temple**
* Changed **time** from **13.5** to **12**
* Changed subtype **skulls** from **0.5** to **1.5**

**All 5 Skulltulas in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Added subtype **incbotwspskulls** with value **100**
* Added subtype **spiritzl** with value **2**

**All 5 Skulltulas in Spirit Temple**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **13.25** to **10.5**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Removed type **hovers** (was **2.5**)
* Added subtype **hovers** with value **1**
* Added subtype **incicspskulls** with value **100**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Spirit Trial**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Added subtype **botw** with value **-1**
* Added subtype **childchu** with value **-1.5**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Shadow Trial**
* Changed **time** from **13.75** to **12.25**
* Changed type **lightarrow** from **8** to **5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Removed subtype **pg** (was **2**)

**3 Shields & 3 Tunics**
* Changed **time** from **13** to **11**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**
* Added subtype **spiritzl** with value **2**

**8 Hearts (no duping)**
* Changed **time** from **12.75** to **11.75**
* Changed subtype **skulls** from **0.75** to **1.75**

**Quiver (50)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **1**
* Changed subtype **skulls** from **0.25** to **1**

**Defeat Meg (Purple Poe)**
* Changed type **forest** from **3** to **5**
* Added subtype **bosskey** with value **2**
* Changed subtype **skulls** from **1.75** to **2.5**

**Beat the Fire Temple**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **12.5** to **11.25**
* Changed subtype **skulls** from **0.25** to **1.5**
* Removed subtype **pg** (was **1**)

**Obtain all 5 Small Keys in Shadow Temple**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **1.5** to **3.5**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Water Trial**
* Changed **time** from **13** to **11.5**
* Changed type **lightarrow** from **8** to **5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Removed subtype **pg** (was **2**)

**3 Swords & 3 Shields**
* Changed **time** from **11.75** to **11.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Added type **wallet** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Obtain 16 Different Heart Pieces**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
* Changed subtype **skulls** from **0.75** to **1.75**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Nayru's Love**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **2** to **1.5**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **2.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **spiritzl** with value **2**

**All 5 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **1.5**

**Defeat Volvagia**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **12** to **10.75**
* Changed subtype **skulls** from **0.25** to **0.75**
* Removed subtype **pg** (was **1**)

**All 5 Skulltulas in Fire Temple**
* Changed **time** from **12** to **10.5**

**6 Compasses**
* Changed subtype **hearts4** from **1** to **2**
* Changed subtype **skulls** from **1** to **2.5**

**Frog's HP**
* Added type **storms** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **1.5**

**Defeat both Flare Dancers**
* Changed **time** from **11.5** to **10**
* Changed subtype **skulls** from **0.5** to **1.5**

**Blue Gauntlets**
* Changed **time** from **11.5** to **10.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.25** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **bulletbag** from **-3** to **-6**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Spirit Temple Boss Key**
* Changed **time** from **11.5** to **10.75**
* Added type **gfadult** with value **3**
* Added type **spirithover** with value **1**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Removed type **fortress** (was **3**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **2**
* Added subtype **spiritzl** with value **2**

**Open 5 Gold Rupee Chests**
* Changed **time** from **10.5** to **8.75**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **2.5**
* Changed type **selfsynergy** from **-2** to **0**
* Added type **storms** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.25** to **1**

**3 Shields**
* Changed **time** from **10.5** to **8.5**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Added subtype **skulls** with value **1.5**
* Added subtype **spiritzl** with value **2**

**6 Maps**
* Changed subtype **skulls** from **0.75** to **2.5**

**Obtain 3 Different Heart Containers**
* Added subtype **skulls** with value **1**

**Light Arrows**
* Changed type **endon** from **-0.75** to **-1**
* Added type **gfadult** with value **1.5**
* Removed type **fortress** (was **2**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**
* Removed subtype **chuczl** (was **2**)

**Saria's Song**
* Changed type **chuczl** from **2** to **1.5**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **spiritzl** with value **2**

**5 Zora area HPs**
* Added subtype **skulls** with value **2.5**
* Added subtype **softsoil** with value **0.75**

**All 4 Wasteland/ Colossus area Skulltulas**
* Added type **childreset** with value **1.25**
* Added type **gfchild** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **poachers** with value **1.5**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **3**
* Removed subtype **childreset** (was **1.25**)

**8 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**Open Forest Temple Boss Key Door**
* Removed type **pg** (was **1**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **skulls** from **1** to **2**

**9 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**Farore's Wind**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.5** to **1.5**
* Added subtype **spiritzl** with value **2**

**All 8 Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **4** to **6.5**
* Added subtype **softsoil** with value **0.75**

**7 Different Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Added subtype **botw** with value **-1**
* Added subtype **childchu** with value **-1.5**
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.5** to **1**

**Win Bombchu Bowling Prize**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **10** to **8.75**
* Added type **gfchild** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **softsoil** with value **1**

**Forest Temple Boss Key**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Changed subtype **bbprize** from **-2** to **-4**
* Changed subtype **skulls** from **1** to **2**

**Obtain all 5 Small Keys in Forest Temple**
* Changed type **forest** from **3** to **5**
* Changed subtype **skulls** from **1** to **2**

**Map & Compass in Forest Temple**
* Changed type **forest** from **3** to **5**
* Changed subtype **skulls** from **1** to **2.5**

**Obtain all 8 Small Keys in Fire Temple**
* Changed **time** from **10** to **8.5**
* Changed subtype **skulls** from **0.5** to **0.75**

**Megaton Hammer**
* Changed **time** from **10** to **8.5**
* Changed subtype **skulls** from **0.25** to **0.75**

**3 Skulltulas in Water Temple**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **9.5** to **7.5**
* Changed type **longshot** from **2** to **4**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **irons** from **2** to **1**
* Changed subtype **skulls** from **1.5** to **2.25**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)

**4 Skulltulas in Shadow Temple**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **2** to **3**

**Mirror Shield**
* Changed **time** from **10** to **8**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3.5** to **2**
* Added type **spirithover** with value **1**
* Removed type **fortress** (was **2.5**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Silver Gauntlets**
* Changed **time** from **9.75** to **8.75**
* Added type **gfadult** with value **3**
* Changed type **spirit** from **3.25** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **3**)
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**3 Tunics & 3 Boots**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**5 Compasses**
* Changed subtype **hearts4** from **1** to **1.5**
* Changed subtype **skulls** from **1** to **1.5**

**Double Magic**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Added subtype **spiritzl** with value **2**

**Double Defense**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Added subtype **spiritzl** with value **2**

**6 Different Unused Keys in Gerudo Training Grounds**
* Changed **jp** from **ゲルドの修練場の未使用の鍵6つ** to **ゲルドの修練場の未使用の鍵6つ(増殖禁止)**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **8.75** to **9.75**
* Changed subtype **skulls** from **1.25** to **2.5**

**Defeat Amy (Green Poe)**
* Added type **gfadult** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **skulls** from **0.5** to **1.5**

**Map & Compass in Fire Temple**
* Changed **time** from **8.75** to **7.25**
* Changed subtype **skulls** from **0.25** to **0.75**

**Desert Colossus HP**
* Changed **time** from **8.75** to **7.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **3** to **2**
* Added type **spirithover** with value **0.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **hovers** with value **0.25**
* Added subtype **poachers** with value **0.25**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**
* Removed subtype **map** (was **3**)

**Defeat Nabooru-Knuckle**
* Changed **skill** from **1** to **0.75**
* Changed **time** from **9** to **8.75**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **8** to **5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **2**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Forest Trial**
* Removed type **childreset** (was **1.25**)
* Added subtype **skulls** with value **0.5**

**20 Different Skulltulas**
* Added subtype **wallet** with value **1**

**Open 2 Boss Key Doors**
* Changed subtype **hearts4** from **0.25** to **1.25**

**3 Swords & 3 Boots**
* Added type **wallet** with value **1**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**7 Hearts (no duping)**
* Changed **jp** from **ハート7つ** to **ハート7つ(複製禁止)**
* Added subtype **skulls** with value **1**

**Fire Arrows**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **3**)
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**Keaton Mask**
* Changed **time** from **8** to **8.25**
* Changed type **chuczl** from **2** to **1.5**
* Added subtype **skulls** with value **1**
* Added subtype **spiritzl** with value **2**

**Defeat Barinade**
* Changed subtype **skulls** from **1.25** to **2.5**

**Fairy Bow**
* Changed subtype **skulls** from **1** to **2**

**Shadow Temple Boss Key**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **1.5**
* Added subtype **spiritzl** with value **2**

**1 Skulltula from each Child Dungeon**
* Changed subtype **skulls** from **2** to **3.5**

**8 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**3 Boots**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**7 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Added subtype **childreset** with value **0.5**

**All 4 Gerudo Valley area Skulltulas**
* Added type **gfadult** with value **2**
* Added type **gfchild** with value **2**
* Removed type **fortress** (was **2**)
* Added subtype **poachers** with value **1**
* Changed subtype **skulls** from **2** to **3.5**
* Added subtype **softsoil** with value **1.5**

**Gerudo's Card**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.5** to **1**

**5 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Removed type **longshot** (was **1.5**)
* Changed subtype **hovers** from **1.75** to **0.5**
* Added subtype **longshot** with value **1.5**
* Changed subtype **skulls** from **0.25** to **1**

**All 4 Skulltulas in Deku Tree**
* Removed type **quiver** (was **1.75**)
* Changed subtype **childreset** from **1.25** to **0.5**
* Added subtype **quiver** with value **0.5**
* Changed subtype **skulls** from **2** to **3**

**Map & Compass in Jabu-Jabu**
* Changed subtype **skulls** from **0.75** to **2.5**

**All 8 Death Mountain area Skulltulas**
* Changed **skill** from **0.5** to **1.25**
* Changed **time** from **7.5** to **8.5**
* Added type **childreset** with value **1.25**
* Changed subtype **skulls** from **4** to **5**
* Added subtype **softsoil** with value **2.5**
* Removed subtype **childreset** (was **1.25**)

**Get Bombchu chest in Spirit Temple**
* Added type **gfadult** with value **2.5**
* Changed type **spirit** from **5** to **2**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **0.75** to **2**
* Added subtype **spiritzl** with value **2**

**Open the Final Door of Light Trial**
* Removed type **bothzl** (was **-3.5**)
* Removed type **czl** (was **3.5**)
* Added subtype **bothzl** with value **-3.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Changed subtype **chuczl** from **2** to **1.5**
* Added subtype **czl** with value **3.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Added subtype **spiritzl** with value **2**

**5 Maps**
* Changed subtype **skulls** from **0.5** to **1.5**

**Obtain 12 Different Heart Pieces**
* Added subtype **gfadult** with value **1**
* Added subtype **skulls** with value **1**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**All 4 Lon Lon Ranch area Skulltulas**
* Changed **time** from **6.75** to **8**
* Added subtype **childreset** with value **1**
* Changed subtype **rang** from **2.5** to **2.75**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **zfchild** with value **2**

**All 4 Child Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **0.75**

**Open 50 Rupee chest in Wasteland**
* Added type **childreset** with value **1.25**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **poachers** with value **1.5**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **2**
* Removed subtype **childreset** (was **1.25**)

**Forest Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)
* Changed subtype **skulls** from **0.75** to **1.5**

**All 5 Skulltulas in Forest Temple**
* Changed type **forest** from **3** to **5**

**Defeat Dark Link**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **6.75** to **6.5**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **skulls** from **0.25** to **0.5**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)

**Longshot**
* Changed **skill** from **0** to **0.75**
* Removed type **dc** (was **2**)
* Changed subtype **bbprize** from **-2** to **-4**
* Added subtype **dc** with value **2**
* Changed subtype **hovers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.25** to **0.5**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)

**Bronze Gauntlets**
* Changed subtype **bulletbag** from **-3** to **-6**

**Open the Final Door of Fire Trial**
* Changed subtype **poachers** from **0.25** to **0.5**
* Changed subtype **skulls** from **0.25** to **0.5**

**7 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**4 Compasses**
* Added subtype **skulls** with value **0.5**

**All 8 Kakariko area Skulltulas**
* Added subtype **childreset** with value **1**
* Added subtype **poachers** with value **2**
* Changed subtype **skulls** from **4** to **5**
* Added subtype **softsoil** with value **0.75**

**Epona's Song**
* Changed subtype **marketgs** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1.5**
* Changed subtype **songs10** from **3** to **6**

**Plant 5 Magic Beans**
* Added subtype **softsoil** with value **1.25**

**37th Heart Piece (Child Fortress)**
* Added type **gfchild** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Added subtype **gfadult** with value **0.25**
* Added subtype **skulls** with value **1**
* Added subtype **softsoil** with value **1.5**

**4 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Removed type **longshot** (was **0.75**)
* Added subtype **longshot** with value **0.75**
* Changed subtype **skulls** from **0.25** to **1**

**Defeat Big Octo**
* Changed subtype **skulls** from **0.75** to **2.5**

**Boomerang**
* Changed subtype **skulls** from **1** to **2.5**

**4 Unused Keys in Forest Temple**
* Changed type **forest** from **3** to **5**
* Added type **incforestrooms** with value **100**
* Added type **meg** with value **1**
* Changed subtype **skulls** from **1.5** to **2.25**

**Beat the Shadow Temple**
* Changed **time** from **6** to **5.75**
* Changed subtype **poachers** from **0.25** to **0.5**
* Removed subtype **skulls** (was **0.25**)
* Changed rowtype **ms** from **3.75** to **10**

**Requiem of Spirit**
* Added type **gfadult** with value **2.5**
* Added type **gfboth** with value **-2.5**
* Added type **gfchild** with value **2.5**
* Changed type **spirit** from **2.5** to **2**
* Removed type **fortress** (was **2.5**)
* Changed subtype **map** from **2** to **3**
* Changed subtype **poachers** from **-0.25** to **0.25**
* Changed subtype **skulls** from **0.75** to **1.5**
* Added subtype **spiritzl** with value **2**

**Stone of Agony**
* Changed type **skulls** from **6** to **4**

**All 4 Lost Woods area Skulltulas**
* Changed subtype **skulls** from **2** to **3**
* Added subtype **softsoil** with value **1.25**

**3 Lake Hylia Skulltulas**
* Added subtype **softsoil** with value **1.5**

**3 Unused Keys in Gerudo Training Grounds**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**All 5 Skulltulas in Dodongo's Cavern**
* Changed subtype **skulls** from **2.5** to **3.75**

**Beat the Forest Temple**
* Changed subtype **skulls** from **0.75** to **1.5**

**Water Temple Boss Key**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **skulls** from **0.25** to **1**

**Water Medallion**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**Golden Gauntlets**
* Changed subtype **skulls** from **0.25** to **0.5**

**6 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**Clear 4 Silver Rupee Rooms**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **poachers** with value **0.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Fill all 4 Bottle Slots**
* Added subtype **incmilkbottles** with value **100**
* Added subtype **softsoil** with value **0.75**

**Both Hyrule Field area Skulltulas**
* Changed **time** from **4.25** to **3.5**
* Added type **gfadult** with value **1**
* Removed type **fortress** (was **1**)
* Added subtype **poachers** with value **0.5**
* Changed subtype **skulls** from **1** to **1.5**

**All 3 Kokiri Forest area Skulltulas**
* Changed subtype **skulls** from **1.5** to **2**
* Added subtype **softsoil** with value **0.75**

**Bullet Bag (40)**
* Removed type **childreset** (was **1.25**)
* Added subtype **childreset** with value **0.5**
* Added subtype **skulls** with value **1**
* Removed subtype **czl** (was **3**)

**Milk**
* Added subtype **incmilkbottles** with value **100**
* Changed subtype **marketgs** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1.5**

**5 Magic Beans**
* Removed type **childreset** (was **0.5**)
* Changed subtype **child2** from **1** to **2**
* Added subtype **childreset** with value **0.5**

**Both Gerudo's Fortress area Skulltulas**
* Added type **gfadult** with value **2.5**
* Removed type **fortress** (was **2.5**)
* Changed subtype **skulls** from **1.25** to **2**

**Ice Arrows**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hovers** from **0.75** to **0.5**
* Added subtype **itemslots** with value **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**All 3 Skulltulas in Ice Cavern**
* Changed **time** from **4.25** to **3.75**
* Added subtype **incicspskulls** with value **100**
* Changed subtype **skulls** from **1.5** to **3**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Map & Compass in Ice Cavern**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Iron Boots**
* Added type **incboot** with value **100**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Defeat a White Wolfos**
* Changed **time** from **4.75** to **4.25**
* Added type **endon** with value **-0.25**
* Added type **gfadult** with value **3**
* Added type **gfboth** with value **-3**
* Added type **gfchild** with value **3**
* Removed type **fortress** (was **3**)
* Changed subtype **hearts3** from **0.5** to **1.5**
* Changed subtype **skulls** from **0.25** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Beat the Deku Tree**
* Changed subtype **czl** from **3** to **1.25**
* Changed subtype **skulls** from **0.25** to **1**

**Beat Dodongo's Cavern**
* Added type **gfadult** with value **2**
* Removed type **fortress** (was **2**)

**All 4 Skulltulas in Jabu-Jabu**
* Changed subtype **skulls** from **2** to **3**

**Defeat Phantom Ganon**
* Changed subtype **skulls** from **0.75** to **1.5**

**Plant bean in Death Mountain Crater**
* Added type **childreset** with value **1.25**
* Changed subtype **child2** from **2** to **3**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **1.5**
* Removed subtype **childreset** (was **1.25**)

**Map & Compass in Shadow Temple**
* Changed subtype **poachers** from **0.25** to **0.5**

**Defeat Bongo-Bongo**
* Changed subtype **poachers** from **0.25** to **0.5**
* Removed subtype **skulls** (was **0.25**)
* Changed rowtype **ms** from **3.75** to **10**

**3 Songs**
* Added type **storms** with value **1**
* Added subtype **spiritzl** with value **2**

**4 Songs**
* Added type **storms** with value **1**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **spiritzl** with value **2**

**4 Maps**
* Added subtype **skulls** with value **0.5**

**Blue Fire**
* Removed type **aganon** (was **2.5**)
* Removed type **bganon** (was **-2.25**)
* Removed type **cganon** (was **2.25**)
* Added subtype **aganon** with value **2.5**
* Added subtype **bganon** with value **-2.25**
* Added subtype **cganon** with value **2.25**
* Added subtype **incmilkbottles** with value **-2**
* Changed subtype **skulls** from **0.75** to **1.5**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**7 Different Bottled Contents**
* Changed subtype **child2** from **3** to **1**
* Added subtype **incmilkbottles** with value **100**

**Cow in House**
* Added subtype **gfadult** with value **0.75**
* Removed subtype **fortress** (was **0.75**)

**Ruto's Letter**
* Added subtype **incmilkbottles** with value **100**
* Changed subtype **skulls** from **0.5** to **1**
* Added subtype **softsoil** with value **0.75**

**All 4 Adult Zora's Domain area Skulltulas**
* Changed subtype **skulls** from **2** to **3.5**

**Both Gerudo Valley HPs**
* Added type **gfadult** with value **1.5**
* Added type **gfboth** with value **-1.5**
* Added type **gfchild** with value **1.5**
* Removed type **fortress** (was **1.5**)
* Changed subtype **hovers** from **0.5** to **0.25**
* Changed subtype **skulls** from **0.25** to **1**
* Added subtype **softsoil** with value **1.5**

**Ice Cavern HP**
* Changed **time** from **3.5** to **3**
* Changed subtype **skulls** from **1** to **2**
* Removed subtype **zfboth** (was **-1**)
* Removed subtype **zfchild** (was **1**)

**Fairy Slingshot**
* Added subtype **skulls** with value **1**
* Removed subtype **czl** (was **3**)

**Map & Compass in Deku Tree**
* Changed subtype **skulls** from **0.5** to **1**
* Removed subtype **czl** (was **3**)

**Defeat Queen Gohma**
* Changed subtype **czl** from **1** to **0.5**
* Changed subtype **skulls** from **0.25** to **1**

**Open 3 Gold Rupee Chests**
* Added type **storms** with value **1**

**3 Swords & 3 Tunics**
* Added type **wallet** with value **1**
* Changed subtype **skulls** from **0.5** to **1.5**

**Blue Potion**
* Changed subtype **childchu** from **-2.5** to **-1.5**
* Added subtype **incmilkbottles** with value **100**

**Silver Scale**
* Changed type **cuccorba** from **-3** to **-6**
* Added subtype **softsoil** with value **0.75**

**All 3 Skulltulas in Bottom of the Well**
* Added subtype **incbotwspskulls** with value **100**
* Changed subtype **skulls** from **1.5** to **2.5**

**Ganon's Castle Boss Key**
* Changed subtype **skulls** from **0.25** to **0.5**

**3 Tunics**
* Changed subtype **skulls** from **0.5** to **1.5**

**2 Skulltulas in Lon Lon Ranch**
* Added subtype **childreset** with value **1**
* Changed subtype **skulls** from **1** to **1.5**

**Map & Compass in Dodongo's Cavern**
* Added subtype **skulls** with value **0.75**

**Zora Tunic**
* Changed subtype **skulls** from **0.25** to **1**

**Exactly 30 Deku Sticks**
* Added subtype **dc** with value **0.5**
* Changed rowtype **ms** from **2** to **0.5**

**Quiver (40)**
* Changed subtype **childchu** from **-2.5** to **-1.5**

**Minuet of Forest**
* Changed subtype **skulls** from **0.5** to **1.25**

**Giant's Knife**
* Added type **incknife** with value **100**
* Added type **wallet** with value **1**
* Removed type **incsword** (was **100**)

**Bomb Bag (30)**
* Added type **bbprize** with value **2.5**
* Changed subtype **childchu** from **-2.5** to **-1.5**

**Exactly 20 Deku Sticks**
* Added subtype **dc** with value **0.5**
* Changed rowtype **ms** from **1** to **0.5**

**Defeat a Skull Kid**
* Changed rowtype **ms** from **3.25** to **1**

**30 Deku Nuts**
* Added subtype **skulls** with value **0.5**

## v10.5 short (2024-12-27)

### Added goals
* Goal *20 Different Skulltulas* was added
* Goal *Clear 4 Silver Rupee Rooms* was added
* Goal *Defeat 3 Different Stalfos* was added
* Goal *Obtain 8 Different Heart Pieces* was added
* Goal *Obtain 12 Different Heart Pieces* was added

### Removed goals

_Note: These goals have always been long for short bingo and thus were unable to be generated, they are simply being moved out of the goal list._

* Goal *Spooky Mask* was removed
* Goal *Two Fairy Spells* was removed
* Goal *Nayru's Love* was removed
* Goal *Defeat 5 Different Stalfos* was removed
* Goal *4 Songs* was removed
* Goal *Both HPs in Lost Woods* was removed
* Goal *Silver Gauntlets* was removed
* Goal *9 Magic Beans* was removed
* Goal *Hookshot* was removed


### Renamed goals

* Goal *20 Deku Sticks* was renamed to *Exactly 20 Deku Sticks*
* Goal *30 Deku Sticks* was renamed to *Exactly 30 Deku Sticks*
* Goal *6 Unused Keys in Gerudo Training Grounds* was renamed to *6 Different Unused Keys in Gerudo Training Grounds*

### Changed goals

**Din's Fire**
* Changed **time** from **17.5** to **12.75**
* Removed type **selfsynergy** (was **0**)

**Farore's Wind**
* Changed **time** from **17.25** to **12.75**
* Removed type **selfsynergy** (was **0**)

**3 Songs**
* Changed **time** from **13.5** to **12.75**
* Removed type **selfsynergy** (was **0**)

**Goron Bracelet**
* Changed **time** from **13** to **12**
* Added type **incstrength** with value **100**
* Removed type **selfsynergy** (was **0**)
* Removed type **strength** (was **100**)

**4 Compasses**
* Changed **skill** from **0** to **-4**
* Removed type **selfsynergy** (was **-4**)

**Double Magic**
* Changed **time** from **12.75** to **11.75**
* Removed type **selfsynergy** (was **0**)

**Plant 7 Magic Beans**
* Changed **skill** from **0** to **-2**
* Removed type **selfsynergy** (was **-2**)

**Get Bombchu chest in Spirit Temple**
* Removed type **selfsynergy** (was **0**)

**4 Maps**
* Changed **skill** from **0** to **-3**
* Removed type **selfsynergy** (was **-3**)

**6 Hearts**
* Changed **skill** from **0** to **-2**
* Added type **inchearts** with value **100**
* Removed type **selfsynergy** (was **-2**)

**Magic Bar**
* Changed **time** from **11** to **10**

**Win Bombchu Bowling Prize**
* Removed type **selfsynergy** (was **0**)

**8 Magic Beans**
* Removed type **selfsynergy** (was **0**)

**Beat Dodongo's Cavern**
* Removed type **selfsynergy** (was **0**)

**Defeat a Skull Kid**
* Changed **time** from **10** to **2**
* Removed type **saria** (was **2.75**)
* Removed type **selfsynergy** (was **0**)
* Removed type **zl** (was **5.5**)
* Added subtype **saria** with value **1**

**Gerudo's Card**
* Removed type **selfsynergy** (was **0**)

**Skull Mask**
* Removed type **selfsynergy** (was **0**)

**Zora's Sapphire**
* Removed type **selfsynergy** (was **0**)

**1 Skulltula from each Child Dungeon**
* Changed **skill** from **0** to **-3.5**
* Removed type **selfsynergy** (was **-3.5**)

**Goron's Ruby**
* Removed type **selfsynergy** (was **0**)

**Plant 6 Magic Beans**
* Changed **skill** from **0** to **-0.5**
* Removed type **selfsynergy** (was **-0.5**)

**All 7 Child Kakariko area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Beat Jabu-Jabu's Belly**
* Changed **time** from **9.25** to **10.75**
* Removed type **selfsynergy** (was **0**)

**Both Child Wasteland/ Colossus area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Defeat Barinade**
* Changed **time** from **9.25** to **9.5**
* Removed type **selfsynergy** (was **0**)

**Saria's Song**
* Removed type **selfsynergy** (was **0**)

**All 5 Child Death Mountain area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Map & Compass in Jabu-Jabu**
* Changed **time** from **8.5** to **8.75**
* Removed type **selfsynergy** (was **0**)

**15 Different Skulltulas**
* Changed **skill** from **0** to **-2**
* Added type **incskulls** with value **100**
* Removed type **selfsynergy** (was **-2**)

**3 Compasses**
* Removed type **selfsynergy** (was **0**)

**All 4 Lon Lon Ranch area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**All 4 Skulltulas in Deku Tree**
* Removed type **selfsynergy** (was **0**)

**All 5 Skulltulas in Dodongo's Cavern**
* Removed type **selfsynergy** (was **0**)

**Beat the Deku Tree**
* Removed type **selfsynergy** (was **0**)

**Defeat King Dodongo**
* Removed type **fortress** (was **2**)
* Removed type **selfsynergy** (was **0**)
* Added subtype **fortress** with value **2**

**Keaton Mask**
* Removed type **selfsynergy** (was **0**)

**Kokiri's Emerald**
* Removed type **selfsynergy** (was **0**)

**7 Different Bottled Contents**
* Changed **jp** from **** to **ビンに詰めたアイテム7種類**
* Changed type **bottle** from **100** to **1.75**

**All 4 Skulltulas in Jabu-Jabu**
* Removed type **selfsynergy** (was **0**)

**7 Magic Beans**
* Removed type **selfsynergy** (was **0**)

**Both Hyrule Field area Skulltulas**
* Removed type **selfsynergy** (was **0**)
* Added subtype **dins** with value **0.5**

**Fill all 4 Bottle Slots**
* Changed type **bottle** from **100** to **1.75**
* Removed type **selfsynergy** (was **0**)

**5 Unused Keys in Gerudo Training Grounds**
* Changed **time** from **7** to **7.25**
* Removed type **selfsynergy** (was **0**)

**Epona's Song**
* Removed type **selfsynergy** (was **0**)

**Requiem of Spirit**
* Removed type **selfsynergy** (was **0**)

**3 Maps**
* Removed type **selfsynergy** (was **0**)

**All 3 Child Lake Hylia Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Boomerang**
* Changed **time** from **6.75** to **7.25**
* Removed type **selfsynergy** (was **0**)

**Ganon's Castle Boss Key**
* Removed type **selfsynergy** (was **0**)

**37th Heart Piece (Child Fortress)**
* Removed type **selfsynergy** (was **0**)

**4 Unused Keys in Gerudo Training Grounds**
* Removed type **selfsynergy** (was **0**)

**5 Hearts**
* Changed **skill** from **0** to **-2**
* Added type **inchearts** with value **100**
* Removed type **selfsynergy** (was **-2**)

**All 4 Child Zora's Domain area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**6 Magic Beans**
* Removed type **selfsynergy** (was **0**)

**Blue Fire**
* Removed type **selfsynergy** (was **0**)

**Bomb Bag (30)**
* Removed type **selfsynergy** (was **0**)

**Defeat Big Octo**
* Changed **time** from **6.25** to **6.75**
* Removed type **selfsynergy** (was **0**)

**Open 50 Rupee Chest in Wasteland**
* Changed **jp** from **** to **幻影の砂漠の50ルピーの宝箱を開ける**
* Changed **time** from **6** to **6.75**
* Removed type **dins** (was **3**)
* Added subtype **dins** with value **0.5**

**200 Rupees**
* Changed **skill** from **0** to **-2**
* Removed type **selfsynergy** (was **-2**)

**Defeat a White Wolfos**
* Removed type **selfsynergy** (was **0**)

**Defeat all Lizalfos in Dodongo's Cavern**
* Removed type **selfsynergy** (was **0**)

**2 Unused Keys in Gerudo Training Grounds**
* Changed **time** from **5.25** to **4.25**
* Removed type **selfsynergy** (was **0**)

**3 Unused Keys in Gerudo Training Grounds**
* Removed type **selfsynergy** (was **0**)

**Adult's Wallet**
* Changed **skill** from **0** to **-2**
* Removed type **selfsynergy** (was **-2**)

**Both Child Gerudo Valley area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Defeat Queen Gohma**
* Removed type **selfsynergy** (was **0**)

**Plant 5 Magic Beans**
* Changed **skill** from **0** to **-0.5**
* Removed type **selfsynergy** (was **-0.5**)

**Ice Arrows**
* Removed type **selfsynergy** (was **0**)

**Milk**
* Changed **time** from **4.75** to **6.5**
* Removed type **selfsynergy** (was **0**)

**Ruto's Letter**
* Removed type **selfsynergy** (was **0**)

**Both Child Kokiri Forest area Skulltulas**
* Removed type **selfsynergy** (was **0**)

**Both Gerudo Valley HPs**
* Removed type **selfsynergy** (was **0**)

**Bullet Bag (40)**
* Added type **incbulletbag** with value **100**
* Removed type **bulletbag** (was **100**)
* Removed type **selfsynergy** (was **0**)

**Golden Scale**
* Added type **incscale** with value **100**
* Removed type **scale** (was **100**)
* Removed type **selfsynergy** (was **0**)

**Map & Compass in Deku Tree**
* Removed type **selfsynergy** (was **0**)

**Map & Compass in Dodongo's Cavern**
* Removed type **selfsynergy** (was **0**)

**Silver Scale**
* Added type **incscale** with value **100**
* Removed type **scale** (was **100**)
* Removed type **selfsynergy** (was **0**)

**5 Magic Beans**
* Removed type **selfsynergy** (was **0**)

**Both Child Lost Woods area Skulltulas**
* Removed type **saria** (was **0.25**)
* Removed type **selfsynergy** (was **0**)
* Added subtype **saria** with value **0.25**

**Both HPs in Death Mountain Crater**
* Removed type **selfsynergy** (was **0**)

**Fairy Slingshot**
* Removed type **selfsynergy** (was **0**)
* Added subtype **incbulletbag** with value **100**
* Removed subtype **bulletbag** (was **100**)

**Plant bean in Death Mountain Crater**
* Removed type **selfsynergy** (was **0**)

**All 3 Skulltulas in Bottom of the Well**
* Removed type **selfsynergy** (was **0**)

**Bottled Poe**
* Changed **time** from **3** to **2.5**
* Removed type **selfsynergy** (was **0**)

**Lon Lon Ranch HP**
* Removed type **selfsynergy** (was **0**)

**Open 3 Gold Rupee Chests**
* Changed **jp** from **** to **金ルピーの宝箱を3つ開ける**

**Bottled Fairy**
* Removed type **selfsynergy** (was **0**)

**Green Potion**
* Removed type **selfsynergy** (was **0**)

**Plant 4 Magic Beans**
* Changed **skill** from **0** to **-0.5**
* Removed type **selfsynergy** (was **-0.5**)

**Red Potion**
* Removed type **selfsynergy** (was **0**)

**Plant 3 Magic Beans**
* Changed **skill** from **0** to **-0.5**
* Removed type **selfsynergy** (was **-0.5**)

**2 Skulltulas in Lon Lon Ranch**
* Changed **jp** from **** to **ロンロン牧場エリアの黄金のスタルチュラ2匹**

**30 Deku Nuts**
* Removed type **selfsynergy** (was **0**)

**Bullet Bag (50)**
* Added type **incbulletbag** with value **100**
* Removed type **bulletbag** (was **100**)
* Removed type **selfsynergy** (was **0**)

**Lost Dog HP**
* Removed type **selfsynergy** (was **0**)

**Map & Compass in Bottom of the Well**
* Removed type **selfsynergy** (was **0**)

**99 Rupees**
* Removed type **selfsynergy** (was **0**)

**Fairy Ocarina**
* Changed **time** from **0.5** to **1**
* Removed type **selfsynergy** (was **0**)

**2 Shields**
* Removed type **selfsynergy** (was **0**)

**Lens of Truth**
* Changed **time** from **0.25** to **1.25**
* Removed type **selfsynergy** (was **0**)

## v10.4 (2023-12-29)

### Added goals
* Goal *Defeat 10 Different Stalfos* was added

### Goals changed

**Fill 20 Item Inventory Slots**
* Changed type **jabu** from **3.75** to **1.5**
* Added type **rang** with value **2.75**       
* Added type **zfadult** with value **2**       
* Added type **zfchild** with value **2**       
* Removed type **fountain** (was **2**)
* Removed subtype **bulletbag** (was **0.5**)   

**Open All 6 Gold Rupee Chests**
* Changed rowtype **bottle** from **0** to **1**

**Both Rusty Switches in Spirit Temple**
* Changed type **fire** from **7** to **5**
* Added type **strength** with value **1**
* Added type **volv** with value **2**
* Removed subtype **incgorons** (was **100**)

**Clear 10 Silver Rupee Rooms**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**3 Swords, Tunics, Boots, and Shields**
* Changed type **gtunic** from **1** to **1.25**
* Changed type **swords** from **3** to **1.5**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **cuccorba** with value **1**
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**9 Hearts (no duping)**
* Changed subtype **poachers** from **2.5** to **3.5**
* Changed rowtype **ms** from **6.5** to **4**

**10 Songs**
* Changed **time** from **16.25** to **15.75**
* Changed subtype **hearts3** from **0.75** to **1.5**
* Changed subtype **hearts4** from **1** to **0.75**

**30 Different Skulltulas**
* Added subtype **rang** with value **2.75**
* Removed subtype **jabu** (was **3.75**)

**All 3 Elemental Arrows**
* Removed type **inclacs** (was **100**)
* Changed subtype **texttransfer** from **2.75** to **1.75**

**1 Skulltula from each Adult Dungeon**
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)
* Removed subtype **incminuet** (was **100**)

**Biggoron's Sword**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **15.5** to **14.5**
* Changed type **swords** from **3** to **1**

**Two Fairy Spells**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **incfairy** (was **100**)

**All 4 Market area Skulltulas**
* Removed type **incfboss** (was **100**)
* Removed subtype **incminuet** (was **100**)

**3 Shields & 3 Boots**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**
* Changed rowtype **bottle** from **0.5** to **1.5**

**Obtain 4 Different Heart Containers**
* Added type **bongo** with value **2.25**
* Added type **inchcs** with value **100**
* Added type **morpha** with value **2.25**
* Changed type **water** from **4.25** to **2**
* Removed type **inchearts** (was **100**)
* Removed type **shadow** (was **2.25**)
* Added subtype **inchearts** with value **100**
* Added subtype **rang** with value **2.25**
* Added subtype **volv** with value **4**
* Removed subtype **fire** (was **4**)
* Removed subtype **jabu** (was **4.25**)

**1 Unused Small Key in each Adult Dungeon**
* Removed subtype **incminuet** (was **100**)

**Open 3 Boss Key Doors**
* Added type **morpha** with value **1**

**7 Compasses**
* Added type **inccompass** with value **100**
* Removed type **incmc** (was **100**)

**7 Maps**
* Added type **incmap** with value **100**
* Removed type **incmc** (was **100**)
* Changed rowtype **bottle** from **0.5** to **100**

**Green Gauntlets**
* Added type **cuccorba** with value **100**
* Added type **incstrength** with value **100**
* Changed type **texttransfer** from **3** to **4.5**
* Changed subtype **bulletbag** from **100** to **-3**
* Added subtype **quiverrba** with value **-3**
* Added subtype **songs10** with value **-3**
* Removed subtype **bombbag** (was **100**)
* Removed subtype **songs4** (was **3**)

**All 5 Skulltulas in Water Temple**
* Removed type **ice** (was **1.5**)
* Changed subtype **bbprize** from **-6** to **-2**
* Removed subtype **claimcheck** (was **1**)

**Clear 8 Silver Rupee Rooms**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Din's Fire**
* Removed subtype **incfairy** (was **100**)
* Removed subtype **songs4** (was **1.75**)
* Changed rowtype **bottle** from **0** to **0.5**

**Goron Bracelet**
* Added type **incstrength** with value **100**
* Added subtype **quiverrba** with value **-3**
* Removed subtype **bombbag** (was **100**)
* Removed subtype **songs4** (was **3**)
* Removed subtype **strength** (was **100**)
* Changed rowtype **bottle** from **0** to **0.5**

**Fire Medallion**
* Changed type **fire** from **10** to **6**
* Added type **volv** with value **4**
* Changed rowtype **bottle** from **0.5** to **100**

**Free all 9 Gorons in Fire Temple**
* Changed type **fire** from **8** to **6**
* Added type **volv** with value **2**
* Removed type **incfirebk** (was **100**)
* Removed type **incflare** (was **100**)
* Removed type **incgorons** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1.5**

**Open the Final Door of Spirit Trial**
* Removed type **incmirror** (was **100**)

**Open the Final Door of Shadow Trial**
* Changed type **fire** from **7** to **5**
* Added type **shtrial** with value **2**
* Added type **volv** with value **2**
* Removed type **incshtrial** (was **100**)

**3 Shields & 3 Tunics**
* Changed type **gtunic** from **1** to **1.25**
* Added type **zfadult** with value **1.5**
* Removed type **fountain** (was **1.5**)
* Changed rowtype **bottle** from **0.5** to **1.5**

**8 Hearts (no duping)**
* Changed subtype **poachers** from **2.5** to **3**
* Changed rowtype **ms** from **5.25** to **3.25**

**Quiver (50)**
* Added type **quiverrba** with value **100**
* Removed type **bombbag** (was **100**)
* Removed type **spirit** (was **0.5**)

**Defeat Meg (Purple Poe)**
* Removed type **incforest** (was **100**)
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**Beat the Fire Temple**
* Changed type **fire** from **10** to **6**
* Added type **volv** with value **4**

**Obtain all 5 Small Keys in Shadow Temple**
* Changed rowtype **bottle** from **0** to **100**

**Open the Final Door of Water Trial**
* Changed type **fire** from **7** to **5**
* Added type **volv** with value **2**

**3 Swords & 3 Shields**
* Changed type **swords** from **3** to **1.5**
* Added subtype **cuccorba** with value **1**

**Obtain 16 Different Heart Pieces**
* Added type **inchps** with value **100**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **inchearts** (was **100**)
* Added subtype **inchearts** with value **100**
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Nayru's Love**
* Removed subtype **incfairy** (was **100**)

**All 5 Lake Hylia Skulltulas**
* Added type **zfadult** with value **2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **childreset** with value **1.25**
* Removed subtype **incirons** (was **100**)

**Defeat Volvagia**
* Changed type **fire** from **9** to **5**
* Added type **volv** with value **4**
* Changed rowtype **bottle** from **100** to **1.5**

**All 5 Skulltulas in Fire Temple**
* Changed rowtype **bottle** from **0** to **1.5**

**6 Compasses**
* Added type **inccompass** with value **100**
* Removed type **incmc** (was **100**)

**Frog's HP**
* Removed type **incfboss** (was **100**)
* Removed subtype **incminuet** (was **100**)

**Defeat both Flare Dancers**
* Changed type **fire** from **8** to **6**
* Added type **volv** with value **1**
* Removed type **incflare** (was **100**)
* Removed subtype **incgorons** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1.5**

**Blue Gauntlets**
* Added type **cuccorba** with value **100**
* Added type **incstrength** with value **100**
* Changed subtype **bulletbag** from **100** to **-3**
* Added subtype **quiverrba** with value **-1**
* Removed subtype **bombbag** (was **100**)

**Spirit Temple Boss Key**
* Removed type **inclacs** (was **100**)
* Removed type **legitlacs** (was **100**)

**9 Songs**
* Changed **time** from **10.25** to **9.75**
* Changed subtype **hearts3** from **0.75** to **1.5**

**3 Shields**
* Changed rowtype **bottle** from **0** to **1**

**6 Maps**
* Added type **incmap** with value **100**
* Removed type **incmc** (was **100**)
* Changed rowtype **bottle** from **0** to **1.5**

**Obtain 3 Different Heart Containers**
* Added type **bongo** with value **2.25**
* Added type **inchcs** with value **100**
* Removed type **inchearts** (was **100**)
* Removed type **shadow** (was **2.25**)
* Added subtype **inchearts** with value **100**
* Added subtype **morpha** with value **2.25**
* Added subtype **rang** with value **2.25**
* Added subtype **volv** with value **4**
* Changed subtype **water** from **4.25** to **2**
* Removed subtype **fire** (was **4**)
* Removed subtype **jabu** (was **4.25**)

**Light Arrows**
* Removed type **inclacs** (was **100**)

**Saria's Song**
* Removed subtype **songs4** (was **3**)

**5 Zora area HPs**
* Added type **zfadult** with value **2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Removed subtype **incirons** (was **100**)

**All 4 Wasteland/ Colossus area Skulltulas**
* Changed subtype **child2** from **1** to **2.5**

**8 Different Unused Keys in Gerudo Training Grounds**
* Removed subtype **bulletbag** (was **100**)

**Open Forest Temple Boss Key Door**
* Added type **dc** with value **2**
* Removed type **incforest** (was **100**)
* Added subtype **bbprize** with value **-2**

**Farore's Wind**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Removed subtype **incfairy** (was **100**)
* Changed rowtype **bottle** from **0** to **100**

**All 8 Zora's Domain area Skulltulas**
* Added type **zfadult** with value **2**
* Added type **zfchild** with value **2**
* Removed type **childchu** (was **0**)
* Removed type **fountain** (was **2**)
* Added subtype **rang** with value **0.5**
* Added subtype **strength** with value **0.5**
* Removed subtype **jabu** (was **0.5**)

**Forest Temple Boss Key**
* Added type **dc** with value **2**
* Removed type **incforest** (was **100**)
* Added subtype **bbprize** with value **-2**
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**Obtain all 5 Small Keys in Forest Temple**
* Removed type **incforest** (was **100**)
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**Map & Compass in Forest Temple**
* Removed type **incforest** (was **100**)
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**Obtain all 8 Small Keys in Fire Temple**
* Changed rowtype **bottle** from **0.5** to **1.5**

**Megaton Hammer**
* Changed type **fire** from **7** to **5**
* Added type **volv** with value **2**
* Removed subtype **incgorons** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1.5**

**3 Skulltulas in Water Temple**
* Removed type **ice** (was **1.5**)
* Changed subtype **bbprize** from **-4** to **-2**
* Added subtype **poachers** with value **0.75**

**Mirror Shield**
* Removed type **incmirror** (was **100**)
* Removed type **incshield** (was **100**)
* Removed type **incspboss** (was **100**)
* Changed rowtype **bottle** from **0** to **1**

**Silver Gauntlets**
* Added type **incstrength** with value **100**
* Removed subtype **bombbag** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**3 Tunics & 3 Boots**
* Changed type **gtunic** from **1** to **1.25**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**5 Compasses**
* Added type **inccompass** with value **100**
* Removed type **incmc** (was **100**)

**Beat Jabu-Jabu's Belly**
* Changed type **jabu** from **5.75** to **3.5**
* Added type **rang** with value **2.75**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)

**Defeat Amy (Green Poe)**
* Added type **hovers** with value **2.5**
* Removed type **incforest** (was **100**)
* Removed subtype **botw** (was **-1**)
* Removed subtype **childchu** (was **-2.5**)
* Removed subtype **hovers** (was **1**)
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**Map & Compass in Fire Temple**
* Changed rowtype **bottle** from **0.5** to **1.5**

**Desert Colossus HP**
* Changed rowtype **bottle** from **0** to **1**

**Defeat Nabooru-Knuckle**
* Removed type **incspboss** (was **100**)

**Open 2 Boss Key Doors**
* Added type **morpha** with value **1**
* Changed rowtype **bottle** from **0** to **100**

**3 Swords & 3 Boots**
* Changed type **swords** from **3** to **1.5**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **cuccorba** with value **1**
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**7 Hearts (no duping)**
* Changed rowtype **ms** from **4** to **2.5**

**Keaton Mask**
* Removed subtype **songs4** (was **1.75**)

**Defeat Barinade**
* Changed type **jabu** from **6.25** to **3.5**
* Added type **rang** with value **2.75**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)

**Fairy Bow**
* Removed type **incforest** (was **100**)
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **1**

**1 Skulltula from each Child Dungeon**
* Changed type **jabu** from **2** to **0.75**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **hovers** with value **0.75**

**8 Songs**
* Changed **time** from **7.75** to **7.5**
* Changed subtype **hearts3** from **0.75** to **1.5**

**3 Boss Keys**
* Added subtype **claimcheck** with value **1**
* Changed rowtype **bottle** from **0.5** to **100**

**3 Boots**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**All 4 Gerudo Valley area Skulltulas**
* Added subtype **rang** with value **0.5**
* Removed subtype **jabu** (was **0.5**)

**Gerudo's Card**
* Removed type **spirit** (was **0.5**)

**All 4 Skulltulas in Deku Tree**
* Added subtype **rang** with value **0.5**
* Removed subtype **jabu** (was **0.5**)

**Map & Compass in Jabu-Jabu**
* Changed type **jabu** from **3.75** to **2.5**
* Added type **rang** with value **2.75**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **incbarinade** (was **100**)

**7 Songs**
* Changed **time** from **6.5** to **6**
* Changed subtype **hearts3** from **0.75** to **1.5**

**5 Maps**
* Added type **incmap** with value **100**
* Removed type **incmc** (was **100**)
* Changed rowtype **bottle** from **0** to **0.5**

**Obtain 12 Different Heart Pieces**
* Added type **inchps** with value **100**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **inchearts** (was **100**)
* Added subtype **inchearts** with value **100**
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**All 4 Lon Lon Ranch area Skulltulas**
* Added subtype **rang** with value **2.5**
* Removed subtype **jabu** (was **3.75**)

**All 4 Child Zora's Domain area Skulltulas**
* Added type **zfchild** with value **2**
* Removed type **childchu** (was **0**)
* Removed type **fountain** (was **2**)
* Added subtype **rang** with value **0.5**
* Removed subtype **jabu** (was **0.5**)

**Win Bombchu Bowling Prize**
* Changed **time** from **7** to **10**
* Changed type **bbprize** from **100** to **10**
* Changed subtype **child2** from **1** to **4.5**

**Forest Medallion**
* Removed type **incfboss** (was **100**)
* Removed type **inclacs** (was **100**)

**All 5 Skulltulas in Forest Temple**
* Removed subtype **incminuet** (was **100**)

**Defeat Dark Link**
* Changed subtype **bbprize** from **-6** to **-2**

**Longshot**
* Changed subtype **bbprize** from **-6** to **-2**

**Bronze Gauntlets**
* Added type **cuccorba** with value **100**
* Added type **incstrength** with value **100**
* Added type **shtrial** with value **2**
* Removed type **incshtrial** (was **100**)
* Changed subtype **bulletbag** from **100** to **-3**
* Added subtype **quiverrba** with value **-1**
* Removed subtype **bombbag** (was **100**)

**Open the Final Door of Fire Trial**
* Changed rowtype **bottle** from **0** to **1**

**4 Compasses**
* Added type **inccompass** with value **100**
* Removed type **incmc** (was **100**)

**6 Hearts**
* Changed rowtype **ms** from **2** to **1.75**

**All 8 Kakariko area Skulltulas**
* Added subtype **rang** with value **0.5**
* Removed subtype **jabu** (was **0.5**)

**Epona's Song**
* Added subtype **songs10** with value **3**
* Removed subtype **poachers** (was **-100**)

**7 Magic Beans**
* Changed **time** from **6** to **7.25**
* Added type **botw** with value **0**

**37th Heart Piece (Child Fortress)**
* Added type **childchu** with value **0**

**Beat Dodongo's Cavern**
* Changed **time** from **5.75** to **4.25**
* Added type **endon** with value **-1**

**Defeat Big Octo**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **rang** with value **0.75**

**Boomerang**
* Changed type **jabu** from **3.75** to **1.5**
* Added type **rang** with value **2.75**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **incbarinade** (was **100**)

**4 Unused Keys in Forest Temple**
* Removed type **incforest** (was **100**)
* Removed subtype **incminuet** (was **100**)

**Beat the Water Temple**
* Added type **morpha** with value **5**
* Changed type **water** from **7** to **2**
* Changed rowtype **bottle** from **0** to **100**

**Beat the Shadow Temple**
* Added type **bongo** with value **3.5**
* Removed type **shadow** (was **3.5**)

**500 Rupees**
* Added type **cuccorba** with value **1**
* Changed type **skulls** from **100** to **4**
* Changed subtype **bulletbag** from **100** to **-3**
* Changed subtype **childchu** from **-2.5** to **-1**
* Added subtype **goldrupee** with value **0.5**
* Removed subtype **botw** (was **-1**)

**Stone of Agony**
* Added type **skulls** with value **6**
* Removed type **incskulls** (was **100**)

**3 Lake Hylia Skulltulas**
* Added type **zfchild** with value **2**
* Added subtype **childreset** with value **1.25**

**Beat the Forest Temple**
* Removed subtype **incminuet** (was **100**)
* Changed rowtype **bottle** from **0.5** to **100**

**Water Temple Boss Key**
* Removed subtype **incarrows** (was **100**)

**Water Medallion**
* Added type **morpha** with value **4.5**
* Changed type **water** from **6.5** to **2**
* Removed type **inclacs** (was **100**)

**Golden Gauntlets**
* Added type **incstrength** with value **100**
* Added type **shtrial** with value **2**
* Removed type **incshtrial** (was **100**)
* Removed subtype **bombbag** (was **100**)

**2 Boss Keys**
* Added subtype **claimcheck** with value **1**
* Changed rowtype **bottle** from **0.5** to **100**

**Clear 4 Silver Rupee Rooms**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Fill all 4 Bottle Slots**
* Added subtype **zfchild** with value **1.5**
* Removed subtype **jabu** (was **1.5**)

**Bullet Bag (40)**
* Added subtype **sling** with value **0.5**
* Removed subtype **strength** (was **-1**)

**All 3 Skulltulas in Ice Cavern**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Map & Compass in Ice Cavern**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Iron Boots**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Removed type **incboot** (was **100**)
* Removed type **incirons** (was **100**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Defeat a White Wolfos**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**All 4 Skulltulas in Jabu-Jabu**
* Changed type **jabu** from **2** to **1.5**
* Added type **zfadult** with value **2**
* Added type **zfboth** with value **-2**
* Added type **zfchild** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **rang** with value **0.5**

**Defeat Phantom Ganon**
* Removed subtype **incminuet** (was **100**)

**Defeat Morpha**
* Added type **morpha** with value **2.5**
* Changed type **water** from **4.5** to **2**

**Defeat Bongo-Bongo**
* Added type **bongo** with value **2.25**
* Removed type **shadow** (was **2.25**)

**3 Songs**
* Added subtype **bothzl** with value **-1.25**
* Changed subtype **czl** from **1** to **1.25**
* Changed subtype **saria** from **1.75** to **1.5**

**4 Songs**
* Added subtype **bothzl** with value **-1.5**
* Changed subtype **czl** from **1** to **1.5**

**Giant's Wallet**
* Added type **cuccorba** with value **1**
* Changed type **skulls** from **100** to **4**
* Removed type **incbeans** (was **100**)
* Changed subtype **bulletbag** from **100** to **-3**
* Changed subtype **childchu** from **-2.5** to **-1**
* Removed subtype **botw** (was **-1**)

**4 Maps**
* Added type **incmap** with value **100**
* Removed type **incmc** (was **100**)

**Blue Potion**
* Changed **time** from **3.75** to **3**
* Changed type **poachers** from **3.5** to **2.5**
* Added subtype **cuccorba** with value **0.25**

**Blue Fire**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Cow in House**
* Added subtype **fortress** with value **0.75**

**Ruto's Letter**
* Added type **zfchild** with value **2**
* Removed type **inclhskull** (was **2**)
* Removed subtype **jabu** (was **1.5**)

**All 4 Adult Zora's Domain area Skulltulas**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **strength** with value **0.5**

**Ice Cavern HP**
* Added type **zfadult** with value **2**
* Removed type **fountain** (was **2**)
* Added subtype **zfboth** with value **-1**
* Added subtype **zfchild** with value **1**

**Fairy Slingshot**
* Added type **sling** with value **3**
* Removed subtype **bulletbag** (was **0.5**)

**Defeat King Dodongo**
* Changed **time** from **4** to **3**
* Added type **endon** with value **-0.5**

**Open 3 Gold Rupee Chests**
* Removed type **botw** (was **0**)
* Removed subtype **ganonchu** (was **-0.5**)

**3 Swords & 3 Tunics**
* Changed type **gtunic** from **1** to **1.25**
* Changed type **swords** from **3** to **1.5**
* Added type **zfadult** with value **1.5**
* Removed type **fountain** (was **1.5**)
* Added subtype **cuccorba** with value **1**

**Silver Scale**
* Added type **cuccorba** with value **-3**
* Added type **zfchild** with value **2**
* Removed type **inclhskull** (was **2**)
* Removed subtype **strength** (was **100**)

**Fire Temple Boss Key**
* Removed type **incfirebk** (was **100**)

**3 Tunics**
* Changed type **gtunic** from **1** to **1.25**
* Added type **zfadult** with value **1.5**
* Removed type **fountain** (was **1.5**)

**5 Magic Beans**
* Changed **time** from **2.25** to **4.5**

**Goron Tunic**
* Changed type **gtunic** from **1** to **1.25**
* Removed type **inctunic** (was **100**)
* Added subtype **dmc** with value **0.25**
* Added subtype **inctunic** with value **100**

**Zora Tunic**
* Added type **zfadult** with value **1.5**
* Removed type **fountain** (was **1.5**)
* Removed type **inctunic** (was **100**)
* Added subtype **inctunic** with value **100**

**Exactly 30 Deku Sticks**
* Added type **incsticks** with value **100**
* Removed type **sticks** (was **100**)
* Changed subtype **bulletbag** from **100** to **-3**

**Quiver (40)**
* Added type **quiverrba** with value **100**
* Removed type **bombbag** (was **100**)

**Minuet of Forest**
* Changed **time** from **1.75** to **1.5**
* Removed type **incforest** (was **100**)
* Removed type **incminuet** (was **100**)

**Bolero of Fire**
* Changed **time** from **1.5** to **1.25**

**Giant's Knife**
* Changed type **swords** from **3** to **1**
* Added subtype **cuccorba** with value **1**

**Bomb Bag (30)**
* Removed type **bombbag** (was **100**)
* Added subtype **quiverrba** with value **-3**
* Removed subtype **bbprize** (was **100**)

**Exactly 20 Deku Sticks**
* Added type **incsticks** with value **100**
* Removed type **sticks** (was **100**)

**Bullet Bag (50)**
* Added subtype **sling** with value **-1**
* Removed subtype **strength** (was **-1**)


## v10.4 short (2023-12-29)

### Added goals
* Goal *Defeat 5 Different Stalfos* was added
* Goal *Hookshot* was added

### Removed goals
* Goal *Ocarina of Time* was removed

### Renamed goals
* Goal *Both heart pieces in Lost Woods* was renamed to *Both HPs in Lost Woods*
* Goal *Both heart pieces in Death Mountain Crater* was renamed to *Both HPs in Death Mountain Crater*


## v10.3.2 (2023-08-20)

### Goals changed

**Fill 20 Item Inventory Slots**
* Changed type **bothzl** from **-2** to **-4.5**
* Added type **itemslots** with value **20**     
* Removed type **lonlon** (was **3.5**)
* Changed subtype **compass** from **2** to **4**
* Changed subtype **czl** from **2** to **4.5**  
* Removed subtype **fire** (was **4**)
* Changed rowtype **ms** from **2** to **0**     

**Open All 6 Gold Rupee Chests**
* Added subtype **itemslots** with value **1.5** 

**Both Rusty Switches in Spirit Temple**
* Added subtype **itemslots** with value **4**   

**7 Compasses**
* Changed **time** from **17** to **14.5**       

**10 Songs**
* Changed subtype **child2** from **1.5** to **3**
* Added subtype **chuczl** with value **2**
* Added subtype **marketgs** with value **2**

**Beat the Spirit Temple**
* Changed **skill** from **1.75** to **1**
* Changed **time** from **16.5** to **15.75**
* Added type **rova** with value **5**

**1 Skulltula from each Adult Dungeon**
* Changed rowtype **ms** from **12** to **3.5**

**Biggoron's Sword**
* Added subtype **itemslots** with value **1.75**

**Two Fairy Spells**
* Added subtype **itemslots** with value **3.5**

**Obtain 4 Different Heart Containers**
* Removed type **incspboss** (was **100**)
* Added subtype **rova** with value **4.25**

**Green Gauntlets**
* Changed **time** from **15.25** to **14.25**
* Added subtype **itemslots** with value **1**

**Defeat Twinrova**
* Changed **skill** from **1.75** to **1**
* Changed **time** from **15.25** to **14.5**
* Added type **rova** with value **5**

**1 Unused Small Key in each Adult Dungeon**
* Changed rowtype **ms** from **10** to **3.5**

**Din's Fire**
* Added subtype **itemslots** with value **1.25**

**Goron Bracelet**
* Added subtype **itemslots** with value **1**
* Added subtype **songs10** with value **3**

**Fire Medallion**
* Added subtype **itemslots** with value **4**

**Free all 9 Gorons in Fire Temple**
* Added subtype **itemslots** with value **4**

**All 5 Skulltulas in Shadow Temple**
* Changed rowtype **ms** from **11.25** to **4.25**

**Open the Final Door of Shadow Trial**
* Added subtype **itemslots** with value **4**

**6 Compasses**
* Changed **time** from **13** to **11.5**

**Beat the Fire Temple**
* Added subtype **itemslots** with value **4**

**Obtain all 5 Small Keys in Shadow Temple**
* Changed rowtype **ms** from **7.75** to **4.25**

**Open the Final Door of Water Trial**
* Added subtype **itemslots** with value **4**

**Nayru's Love**
* Added subtype **itemslots** with value **2.25**

**Defeat Volvagia**
* Added subtype **itemslots** with value **4**

**All 5 Skulltulas in Fire Temple**
* Added subtype **itemslots** with value **1**

**Defeat both Flare Dancers**
* Added subtype **itemslots** with value **4**

**Open 5 Gold Rupee Chests**
* Added subtype **itemslots** with value **0.5**

**Obtain 3 Different Heart Containers**
* Removed type **incspboss** (was **100**)
* Added subtype **rova** with value **4.25**

**Saria's Song**
* Added subtype **songs10** with value **6**

**Farore's Wind**
* Added subtype **itemslots** with value **2.25**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **10** to **8.75**

**Obtain all 8 Small Keys in Fire Temple**
* Added subtype **itemslots** with value **2**

**Megaton Hammer**
* Added subtype **itemslots** with value **4**

**4 Skulltulas in Shadow Temple**
* Changed rowtype **ms** from **6** to **2**

**5 Compasses**
* Changed **time** from **9.25** to **8.75**

**Double Magic**
* Added subtype **itemslots** with value **1**

**Double Defense**
* Added subtype **itemslots** with value **1**

**Map & Compass in Fire Temple**
* Added subtype **itemslots** with value **2**

**Forest Medallion**
* Removed type **endon** (was **-1**)

**4 Compasses**
* Changed **time** from **6** to **5.75**

**Defeat Phantom Ganon**
* Changed **time** from **5.75** to **4.75**
* Changed type **endon** from **-0.5** to **-0.75**

**Beat the Forest Temple**
* Changed **time** from **6** to **5.5**

**Bullet Bag (40)**
* Added subtype **itemslots** with value **1**

**Fairy Slingshot**
* Added subtype **itemslots** with value **1**

**Lens of Truth**
* Added subtype **itemslots** with value **1.5**


## v10.3.1 (2023-08-05)

### Goals changed

**Open All 6 Gold Rupee Chests**
* Removed subtype **child2** (was **1.25**)

**Obtain 4 Different Heart Containers**
* Changed **skill** from **0.75** to **0.5**
* Changed **time** from **17.75** to **14.75**
* Changed type **shadow** from **1** to **2.25**
* Changed type **water** from **2** to **4.25**
* Changed subtype **jabu** from **5.75** to **4.25**
* Changed rowtype **ms** from **7.75** to **5.5**

**Fill 20 Item Inventory Slots**
* Added type **bothzl** with value **-2**
* Added type **fountain** with value **2**
* Added type **magic** with value **1.75**
* Added type **poachers** with value **3.5**
* Added type **spirit** with value **2**
* Changed subtype **hovers** from **0.75** to **0.25**
* Added subtype **meg** with value **4**
* Removed subtype **bothzl** (was **-2**)
* Removed subtype **magic** (was **1.75**)
* Removed subtype **poachers** (was **2**)

**Din's Fire**
* Added type **child2** with value **2.5**
* Added type **forest** with value **3**
* Removed subtype **child2** (was **5.5**)

**Obtain 3 Different Heart Containers**
* Changed **time** from **12** to **10.5**
* Changed type **shadow** from **1** to **2.25**
* Changed subtype **water** from **2** to **4.25**
* Changed rowtype **hookshot** from **100** to **0.5**

**Open 5 Gold Rupee Chests**
* Removed subtype **child2** (was **1.25**)

**1 Skulltula from each Child Dungeon**
* Added type **jabu** with value **2**
* Removed subtype **jabu** (was **2**)

**All 4 Skulltulas in Deku Tree**
* Added subtype **childreset** with value **1.25**
* Added subtype **jabu** with value **0.5**

**7 Songs**
* Removed subtype **child2** (was **2**)

**Win Bombchu Bowling Prize**
* Changed subtype **child2** from **3** to **1**

**Water Medallion**
* Changed **time** from **6.5** to **5.5**
* Changed subtype **hovers** from **0.5** to **0.25**

**Beat the Water Temple**
* Changed **skill** from **0.25** to **0.5**
* Changed **time** from **6.5** to **6.25**
* Changed subtype **hovers** from **1** to **0.25**

**Defeat Morpha**
* Changed **skill** from **0.25** to **0**
* Changed **time** from **5.75** to **4.5**
* Changed type **water** from **2** to **4.5**
* Changed subtype **hovers** from **1** to **0.25**

**Beat the Shadow Temple**
* Changed type **shadow** from **1** to **3.5**

**Defeat Queen Gohma**
* Changed **time** from **4.25** to **4**
* Changed subtype **hovers** from **0.5** to **0.75**

**Beat the Deku Tree**
* Changed type **endon** from **-2** to **-1**
* Changed subtype **hovers** from **0.5** to **0.75**

**Defeat Bongo-Bongo**
* Changed type **shadow** from **1** to **2.25**

**Map & Compass in Deku Tree**
* Changed **skill** from **0.25** to **0**
* Changed **time** from **3.75** to **3.5**

**Open 3 Gold Rupee Chests**
* Removed subtype **child2** (was **0.5**)
* Changed rowtype **ms** from **2** to **0**

**5 Magic Beans**
* Changed subtype **child2** from **3** to **1**

**Defeat a Skull Kid**
* Added subtype **saria** with value **0.25**

## v10.3 (2023-07-29)

### Added goals
* Goal *Obtain 4 Different Heart Containers* was added
* Goal *Fill 20 Item Inventory Slots* was added
* Goal *Biggoron's Sword* was added
* Goal *Obtain 16 Different Heart Pieces* was added
* Goal *Obtain 3 Different Heart Containers* was added
* Goal *Open Forest Temple Boss Key Door* was added
* Goal *Obtain 12 Different Heart Pieces* was added

### Goals changed

**3 Swords, Tunics, Boots, and Shields**
* Changed **time** from **17.75** to **17.25**
* Added subtype **goldrupee** with value **0.5**

**Beat the Spirit Temple**
* Changed **skill** from **1** to **1.75**
* Changed **time** from **18.25** to **16.5**

**10 Songs**
* Changed **time** from **17.25** to **16.25**
* Added type **dmc** with value **0.75**
* Added type **forest** with value **1.5**
* Changed subtype **child2** from **3** to **1.5**
* Changed subtype **hearts3** from **1.5** to **0.75**
* Changed subtype **hearts4** from **0.25** to **1**

**7 Compasses**
* Changed rowtype **ms** from **5** to **4**

**9 Hearts (no duping)**
* Added subtype **hovers** with value **1**
* Added subtype **poachers** with value **2.5**
* Changed rowtype **ms** from **100** to **6.5**

**Defeat Twinrova**
* Changed **skill** from **1** to **1.75**
* Changed **time** from **17** to **15.25**

**30 Different Skulltulas**
* Added type **childreset** with value **1.25**
* Added subtype **jabu** with value **3.75**
* Removed subtype **childreset** (was **1.25**)
* Changed rowtype **ms** from **4** to **0**

**Two Fairy Spells**
* Changed type **dmc** from **0.75** to **1**
* Changed type **dmcchild** from **0.75** to **1.25**
* Changed subtype **hearts3** from **2.25** to **1.5**
* Changed subtype **hearts4** from **0.5** to **0.75**

**Green Gauntlets**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **15** to **15.25**
* Changed subtype **hearts3** from **3** to **0.75**
* Removed subtype **hearts4** (was **1**)

**All 5 Skulltulas in Water Temple**
* Changed subtype **skulls** from **2.5** to **3.75**

**Free all 9 Gorons in Fire Temple**
* Added subtype **swords** with value **0.75**

**All 5 Skulltulas in Shadow Temple**
* Changed subtype **skulls** from **2.5** to **3.75**

**All 5 Skulltulas in Spirit Temple**
* Changed **time** from **13.75** to **13.25**
* Changed subtype **skulls** from **2.5** to **3.75**

**6 Compasses**
* Changed rowtype **ms** from **3** to **2.5**

**8 Hearts (no duping)**
* Added subtype **hovers** with value **1**
* Added subtype **poachers** with value **2.5**
* Changed rowtype **ms** from **9** to **5.25**

**Din's Fire**
* Changed **skill** from **0** to **0.5**
* Changed **time** from **12.75** to **13.75**
* Added type **bothzl** with value **-1.25**
* Added type **dmc** with value **1**
* Added type **endon** with value **-0.25**
* Changed subtype **hearts3** from **3.5** to **0.75**
* Added subtype **poachers** with value **1.25**

**Goron Bracelet**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **13** to **13.25**
* Changed subtype **hearts3** from **3** to **0.75**
* Changed subtype **skulls** from **100** to **0.5**
* Removed subtype **hearts4** (was **1**)

**3 Swords & 3 Shields**
* Added subtype **goldrupee** with value **0.5**

**Nayru's Love**
* Changed subtype **hearts3** from **1** to **0.75**
* Changed subtype **hearts4** from **0.25** to **0.75**

**All 5 Lake Hylia Skulltulas**
* Changed subtype **skulls** from **2.5** to **3.75**

**All 5 Skulltulas in Fire Temple**
* Changed subtype **skulls** from **2.5** to **3.75**

**Blue Gauntlets**
* Changed **skill** from **0.5** to **0.75**
* Changed **time** from **11.25** to **11.5**

**9 Songs**
* Changed **time** from **10.75** to **10.25**
* Added type **dmc** with value **0.75**
* Added type **endon** with value **-0.25**
* Added type **forest** with value **1.5**
* Changed subtype **hearts3** from **1.5** to **0.75**
* Added subtype **spirit** with value **1.25**

**3 Shields**
* Changed rowtype **ms** from **2.5** to **0**

**Farore's Wind**
* Changed **time** from **10.5** to **9.5**
* Added type **endon** with value **-0.25**
* Changed subtype **hearts3** from **2.5** to **1.5**
* Added subtype **hearts4** with value **0.25**

**Saria's Song**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **10.5** to **10.75**
* Changed subtype **hearts3** from **3** to **0.25**
* Removed subtype **hearts4** (was **1**)

**All 4 Wasteland/ Colossus area Skulltulas**
* Changed **skill** from **0.5** to **1**
* Changed **time** from **9.75** to **10.25**
* Added type **childchu** with value **0**

**7 Different Unused Keys in Gerudo Training Grounds**
* Changed type **endon** from **-0.5** to **-0.25**

**Mirror Shield**
* Changed rowtype **ms** from **2.25** to **0**

**Silver Gauntlets**
* Changed rowtype **ms** from **1.5** to **0**

**5 Compasses**
* Changed rowtype **ms** from **2** to **1.5**

**Double Magic**
* Added type **endon** with value **-0.25**
* Changed subtype **hearts3** from **1.5** to **0.75**

**Double Defense**
* Added type **endon** with value **-0.25**
* Changed subtype **hearts3** from **1.5** to **0.75**

**Defeat Amy (Green Poe)**
* Changed **jp** from **エイミー撃破(緑のポウ)ｴ** to **エイミー撃破(緑のポウ)**

**20 Different Skulltulas**
* Changed rowtype **ms** from **2** to **0**

**Open 2 Boss Key Doors**
* Changed **jp** from **スカギの扉を2つ開ける** to **ボスカギの扉を2つ開ける**

**3 Swords & 3 Boots**
* Added subtype **goldrupee** with value **0.5**

**7 Hearts (no duping)**
* Added subtype **hovers** with value **1**
* Added subtype **poachers** with value **2.5**

**Defeat Barinade**
* Changed rowtype **ms** from **2** to **1**

**Beat Jabu-Jabu's Belly**
* Changed **time** from **8.25** to **10**
* Changed rowtype **ms** from **3** to **1**

**Bronze Gauntlets**
* Changed **time** from **8.5** to **6.5**

**8 Songs**
* Added type **dmc** with value **0.75**
* Added type **forest** with value **1.5**
* Changed subtype **hearts3** from **1.5** to **0.75**

**Keaton Mask**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **7.75** to **8**
* Removed subtype **hearts3** (was **3**)
* Removed subtype **hearts4** (was **1**)

**Open the Final Door of Fire Trial**
* Changed **time** from **7.5** to **6.5**

**7 Songs**
* Added type **dmc** with value **0.75**
* Added subtype **forest** with value **0.75**
* Changed subtype **hearts3** from **0.5** to **0.75**

**Plant 5 Magic Beans**
* Changed **skill** from **0.5** to **0**
* Changed **time** from **6.75** to **6.25**

**All 4 Gerudo Valley area Skulltulas**
* Changed **skill** from **0.25** to **1**
* Changed **time** from **7** to **7.75**

**All 5 Skulltulas in Forest Temple**
* Changed subtype **skulls** from **2.5** to **3.75**

**4 Compasses**
* Changed rowtype **ms** from **0.75** to **0.5**

**All 4 Lon Lon Ranch area Skulltulas**
* Changed **jp** from **ロンロン牧場エリアの黄金のスタルチュラ4匹** to **ロンロン牧場エリアの黄金のスタルチュラ2匹**
* Changed **skill** from **0.75** to **1.75**
* Changed **time** from **5.75** to **6.75**
* Changed subtype **jabu** from **2.75** to **3.75**
* Changed rowtype **bottle** from **100** to **0**

**Epona's Song**
* Added subtype **child2** with value **1**

**Open 50 Rupee chest in Wasteland**
* Changed **skill** from **0.25** to **0.75**
* Changed **time** from **6.25** to **6.75**
* Added type **childchu** with value **0**

**Defeat Big Octo**
* Changed rowtype **ms** from **2** to **1**

**Defeat Morpha**
* Changed type **water** from **7** to **2**
* Added subtype **bossdoor** with value **0.5**

**Beat the Shadow Temple**
* Changed type **shadow** from **5** to **1**
* Removed type **deku** (was **2**)
* Changed rowtype **bottle** from **100** to **1**

**15 Different Skulltulas**
* Changed rowtype **ms** from **1.5** to **0**

**All 4 Lost Woods area Skulltulas**
* Removed type **saria** (was **0.25**)
* Added subtype **child2** with value **2**
* Added subtype **saria** with value **0.25**

**3 Lake Hylia Skulltulas**
* Changed subtype **skulls** from **1.5** to **2.25**

**Beat the Forest Temple**
* Changed **time** from **5** to **6**

**Forest Medallion**
* Changed **time** from **5.5** to **6.5**

**Both Hyrule Field area Skulltulas**
* Changed **jp** from **ハイラル平原エリアの黄金ノスタルチュラ2匹** to **ハイラル平原エリアの黄金のスタルチュラ2匹**

**All 3 Kokiri Forest area Skulltulas**
* Changed subtype **child2** from **1** to **2**

**Milk**
* Added subtype **child2** with value **1**
* Added subtype **marketgs** with value **2**
* Changed rowtype **bottle** from **100** to **0**

**Defeat Phantom Ganon**
* Changed **time** from **4.75** to **5.75**

**Defeat Bongo-Bongo**
* Changed type **shadow** from **5** to **1**
* Removed type **deku** (was **2**)
* Changed rowtype **bottle** from **100** to **0**

**3 Swords & 3 Tunics**
* Changed **time** from **3.75** to **3.25**
* Added subtype **goldrupee** with value **0.5**

**Silver Scale**
* Changed subtype **skulls** from **100** to **2.25**

**2 Skulltulas in Lon Lon Ranch**
* Changed **jp** from **ンロン牧場エリアの黄金のスタルチュラ2匹** to **ロンロン牧場エリアの黄金のスタルチュラ2匹**

**Giant's Knife**
* Added subtype **goldrupee** with value **0.5**

**Defeat a Skull Kid**
* Added subtype **poachers** with value **0.5**

**Lens of Truth**
* Changed **skill** from **0** to **0.25**
* Changed **time** from **0.25** to **1.5**
* Added subtype **goldrupee** with value **0.5**

## v10.2 (2022-07-14)

### Removed goals
* Goal *Both HPs in Lost Woods* was removed

### Renamed goals
* Goal *All 4 Adult Skulltulas in Zora's Domain Area* was renamed to *All 4 Adult Zora's Domain area Skulltulas*
* Goal *All 4 Child Skulltulas in Zora's Domain Area* was renamed to *All 4 Child Zora's Domain area Skulltulas*

### Changed goals

**Zora Tunic**
* Changed rowtype **ms** from **100** to **4**
                                              
**3 Songs**                                   
* Changed **time** from **4** to **3.75**     
                                              
**4 Songs**                                   
* Changed **time** from **4** to **3.75**     
                                              
**Blue Potion**                               
* Changed **time** from **4** to **3.75**     

**15 Different Skulltulas**
* Changed rowtype **ms** from **2** to **1.5**

**Forest Medallion**
* Added subtype **texttransfer** with value **3.75**

**Water Medallion**
* Added subtype **texttransfer** with value **4.5**

**20 Different Skulltulas**
* Changed rowtype **ms** from **3** to **2**

**Open 2 Boss Key Doors**
* Added type **fire** with value **0.5**
* Added type **water** with value **2**

**Open the Final Door of Forest Trial**
* Added subtype **poachers** with value **1**

**Light Arrows**
* Added subtype **chuczl** with value **2**
* Added subtype **texttransfer** with value **4.25**

**Saria's Song**
* Added type **texttransfer** with value **4.5**

**Spirit Temple Boss Key**
* Added subtype **texttransfer** with value **4.5**

**Goron Bracelet**
* Added type **texttransfer** with value **4.5**

**Defeat Meg (Purple Poe)**
* Changed **name** from **Defeat Meg (purple Poe)** to **Defeat Meg (Purple Poe)**

**Clear 8 Silver Rupee Rooms**
* Changed type **aganon** from **2** to **2.5**

**Open 3 Boss Key Doors**
* Added type **fire** with value **0.5**
* Added type **forest** with value **3**
* Added type **meg** with value **1**
* Added type **water** with value **2**

**Two Fairy Spells**
* Changed **time** from **15.25** to **15.75**
* Changed type **selfsynergy** from **-0.5** to **0**

**Green Gauntlets**
* Added type **texttransfer** with value **3**

**1 Unused Small Key in each Adult Dungeon**
* Changed **time** from **16** to **14.25**

**30 Different Skulltulas**
* Changed rowtype **ms** from **6** to **4**

**All 3 Elemental Arrows**
* Changed **time** from **16.25** to **16.75**
* Changed type **selfsynergy** from **-0.5** to **0**
* Added subtype **texttransfer** with value **2.75**

**Clear 10 Silver Rupee Rooms**
* Changed type **aganon** from **2** to **3**

**1 Skulltula from each Adult Dungeon**
* Changed **time** from **17.75** to **16**

**3 Swords, Tunics, Boots, and Shields**
* Changed type **fountain** from **1.5** to **2**

## v10.1 (2020-09-29)
* Added "no duping" to 7 hearts
* Added "different" to 6 keys in Gerudo Training Grounds 
* Renamed all "get to the end of X trial" goals to "open the final door of X trial"
* Clear 8 silver rupee rooms: skill decreased to 0.5
* Clear 10 silver rupee rooms: skill decreased to 0.5
* 4, 5, 6 and 7 compasses: removed childchu synergy, added botw synergy of 0 (type)
* Light arrows: changeRd endon synergy to -0.75
* All 3 elemental arrows: changed endon synergy to -0.75, increased map synergy to 8
* 7 different bottled contents: decreased time to 3.5, added -0.5 endon synergy, decreased ice synergy to 0.25, removed jabu, map, compass, hearts3 and skulls synergies 
* 37th heart piece: added songs10 synergy of -2.5 (subtype)
* 3 unused keys in gerudo training grounds: decreased time to 5.25
* 4 unused keys in gerudo training grounds: increased time to 6
* Lens of truth: removed childchu synergy, added botw synergy of 0 (type)
* Decreased time of defeat all lizalfos in dodongo's cavern, defeat king dodongo, beat dodongo's cavern and all 5 skulltulas in dodongo's cavern by 0.5
* Defeat phantom ganon: added child2 synergy of 2.5 (type)
* Beat the forest temple: added child2 synergy of 3 (type)
* Forest medallion: added child2 synergy of 3 (type)
* Forest temple boss key: added fortress synergy of 1 (type), added gtg synergy of 1 (type)
* Defeat volvagia: increased lightarrow synergy to 3.25, added child2 synergy of 1.5 (subtype)
* Beat the fire temple: increased lightarrow synergy to 2.75, added child2 synergy of 1.5 (subtype)
* Fire medallion: increased lightarrow synergy to 2.75, added child2 synergy of 1.5 (subtype)
* All 5 skulltulas in water temple: decreased time to 14.25
* Obtain all 5 small keys in shadow temple: decreased time to 12.75
* All 5 skulltulas in shadow temple: decreased time to 13.25, decreased skill to 0.25
* All 5 skulltulas in spirit temple: decreased time to 13.75
* Map and compass in spirit temple: removed selfsynergy, increased map synergy to 6
* Both rusty switches in spirit temple: changed time to 18.25, removed selfsynergy, increased poachers synergy to 1.5, added child2 synergy of 4 (subtype)
* Get to the end of water trial: decreased time to 13, added child2 synergy of 4 (subtype)
* Get to the end of shadow trial: decreased time to 13.75, added child2 synergy of 4 (subtype)
* Added new synergy "incminuet" with type 100 on minuet of forest and subtype 100 on 1 skulltula from each adult dungeon, 1 unused small key in each adult dungeon, frog's HP, all 4 market area skulltulas, defeat phantom ganon, beat the forest temple, 4 unused keys in forest temple, all 5 skulltulas in forest temple, fairy bow, defeat amy, forest temple boss key, obtain all 5 small keys in forest temple, map and compass in forest temple and defeat meg
* Increased hovers synergy on 5 gtg keys to 1.75
* Added 0.75 quiver synergy to 6 gtg keys (type)
* Added 2.75 quiver synergy to 7 gtg keys (type)
* Added 0.75 longshot synergy to 4 gtg keys (type)
* Added 1.5 longshot synergy to 5 gtg keys (type)
* Fairy bow: reduced time to 7.5, increased hovers synergy to 2.5
* Map and compass in forest: reduced time to 9.5, increased hovers synergy to 2.5
* Defeat meg: reduced time to 12.5, increased hovers synergy to 2.5
* Removed "childtrade" synergy and increased czl synergy on all child zl goals by 2
* Added claimcheck synergy of 1 to all 5 skulltuals in water temple

## v10.0 (2020-08-08)
* 1 skulltula from each adult dungeon: reduced songs5 synergy 0.5
* 1 unused small key in each adult dungeon: reduced songs5 synergy by 0.5
* 3 shields: added gtg synergy of 1.5 (type), added songs5 synergy of 0.75 (subtype)
* 3 shields and 3 boots: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* 3 shields and 3 tunics: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* 3 swords and 3 shields: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* 3 swords, tunics, boots and shields: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* 4 unused keys in forest temple: reduced songs5 synergy by 0.25
* 8 hearts: added skulls synergy of 0.75 (subtype)
* 9 hearts: corrected a typo in the skill factor (no actual change to the time), added skulls synergy of 1 (subtype)
* all 3 skulltulas in bottom of the well: reduced time by 0.5 (timey - 1, skill + 0.5)
* all 5 skulltulas in forest temple: reduced songs5 synergy by 0.25
* all 5 skulltulas in spirit temple: reduced songs5 synergy by 0.25
* beat the fire temple: increased songs5 synergy by 0.75
* beat the forest temple: reduced songs5 synergy by 0.25
* beat the spirit temple: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* blue gauntlets: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* both hps in death mountain crater: reduced songs5 synergy by 0.25
* defeat 4 different iron knuckles: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* defeat amy: reduced songs5 synergy by 0.25
* defeat meg: reduced songs5 synergy by 0.25, increased skulls synergy by 0.75
* defeat nabooru knuckle: removed gtg synergy, reduced songs5 synergy by 0.25
* defeat phantom ganon: reduced songs5 synergy by 0.25
* defeat twinrova: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* fairy bow: reduced songs5 synergy by 0.25
* fire medallion: reduced songs5 synergy by 0.5
* forest medallion: reduced songs5 synergy by 0.25
* forest temple boss key: reduced songs5 synergy by 0.25
* get to the end of spirit trial: increased gtg synergy by 0.5
* map and compass in forest temple: reduced songs5 synergy by 0.25
* map and compass in spirit temple: added gtg synergy of 1 (type), reduced songs5 synergy by 0.25
* mirror shield: reduced songs5 synergy by 0.25, increased gtg synergy by 0.5
* obtain all 5 small keys in forest temple: reduced songs5 synergy by 0.25
* quiver (50): added gtg synergy of 1 (type)
* requiem of spirit: reduced songs5 synergy by 0.25
* silver gauntlets: reduced songs5 synergy by 0.25
* water temple boss key: added gtg synergy of 1 (type)
* clear 4 silver rupee rooms: added skulls synergy of 1 (subtype)
* clear 8 silver rupee rooms: added synergies, songs5 0.75, hearts3 1, hearts4 0.25, skulls 2.25 (all subtypes). Removed childchu synergy
* clear 10 silver rupee rooms: added synergies, songs5 0.75, hearts3 1, hearts4 0.25, skulls 3.5 (all subtypes). Removed childchu synergy
* open 3 gold rupee chests: added songs5 synergy of 1 (subtype). Removed childchu synergy
* open 5 gold rupee chests: increased gtg synergy by 1, added synergies, sonsg5 1, hearts4 0.25, skulls 0.25 (all subtypes). Removed childchu synergy
* open all 6 gold rupee chests: increased gtg synergy by 1, added synergies, sonsg5 2.25, hearts3 0.25, hearts4 1.25, skulls 2 (all subtypes). Removed childchu synergy
* open 2 boss key doors: added synergies, songs5 1.25, hearts3 2.25, hearts4 0.25 (all subtypes)
* open 3 boss key doors: added synergies, songs5 1.25, hearts3 3.25, hearts4 1.25 (all subtypes)
* both rusty switches in spirit temple: increased songs5 synergy by 0.75
* desert colossus hp: added synergies, songs5 0.75, hearts3 0.75, hearts4 0.5, skulls 0.75 (all subtypes)
* 20 different skulltulas: added synergies, childreset 0.5, child2 0.5 (all subtypes)
* 30 different skulltulas: added synergies, childreset 1.25, child2 1.0 (all subtypes)
* 7 different bottled contents: added synergies, hearts3 1, skulls 0.75 (all subtypes)
* open 50 rupee chest in wasteland: added songs10 synergy of -3.5 (subtype)
* Added a new synergy "botwrupee" to give anti-synergy when a trip to botw for the silver rupee room or gold rupee chest is required in a row that also needs cojiro rba.  Gave it synfilter min 1
* Gave synfilter min 1 to ganonchu

## beta0.9.6.3-j
* increased skill factor for 10 songs by 0.25
* reduced time for 3 boots by 1
* reduced time for 3 boss keys by 0.5
* increased skill factor on 3 shields to 0.75, reduced it's ms time by 2.5
* reduced time for 3 shields & 3 boots by 0.5, reduced it's ms time by 2.5
* reduced time for 3 swords & 3 boots by 1
* reduced time for 3 swords & 3 shields by 0.25
* reduced time for 3 swords & 3 tunics by 0.75
* increased time for 3 Swords, Tunics, Boots, and Shields by 1.5
* reduced time for 3 tunics by 0.75
* reduced time for 3 tunics & 3 boots by 1
* reduced ms time on 7 gtg keys by 6
*  set ms time on 8 gtg keys to 7 (now possible as child)
* reduced skill factor for 8 songs by 1
* changed endon synergy for beat Jabu from -1.75 to -1.25
* reduced time for beat shadow temple by 0.75 and removed it's endon synergy
* For Hyrule field skulls: reduced time by 3. Removed synergies for hovers, poachers, magic, gtunic, dmc, fire arrow.  Added fortress synergy of 1
* increased childreset synergy on bullet bag (40) by 0.75
* set ms time on defeat Amy to 0 (now possible as child)
* reduced time for defeat Bongo by 1.25, and removed it's endon synergy
* set ms time on defeat Meg to 6 (now possible as child)
* reduced time for defeat Nabooru knuckle by 3.25, reduced it's hovers synergy by 0.5 and made it a subtype
* reduced time for Ganon's castle boss key by 1
* reduced time for get bombchu chest in spirit by 2.5, reduced it's hovers synergy by 0.5 and made it a subtype
* increased time for goron tunic by 0.25
* reduced time for iron boots by 0.75
* reduced time for light arrows by 0.25
* reduced ms time for map & compass in forest temple by 2
* reduced time for map & compass in spirit temple by 1.75, reduced it's ms time by 2.5, reduced it's hovers synergy by 0.5 and made it a subtype
* increased skill factor for mirror shield by 0.25, reduced it's ms time by 3.25
* reduced time for Nayru's love by 2.5, reduced it's hovers synergy by 1.75 and made it a subtype
* reduced ms time for 5 forest small keys by 1
* reduced ms time for silver gauntlets by 1.75
* reduced time for spirit temple boss key by 2, reduced it's ms time by 2, reduced it's hovers synergy by 1.75 and made it a subtype
* reduced time for two fairy spells by 2.75, reduced it's hovers synergy by 1.75 and made it a subtype
* reduced time for zora tunic by 0.5
* 4 silver rupee rooms: added compass synergy of 1 (subtype)
* 8 silver rupee rooms: added synergies map: 6, compass: 4, bosskey: 3 (all subtypes)
* 10 silver rupee rooms: added synergies map: 9, compass: 6.5, bosskey: 5 (all subtypes)
* open 5 gold rupee chests: added synergies map: 3, bosskey: 3 (subtypes)
* reduced skill factor for 6 gold rupee chests by 0.75, added synergies map: 6, compass: 2, bosskey: 5 (all subtypes)
* removed endon synergy from open 2 boss doors
* reduced time for open 3 boss doors by 0.5 and removed it's endon synergy
* reduced time for both rusty switches in spirit by 2, reduced it's ms time by 5, reduced it's hover synergy by 1 and made it a subtype
* reduced time for desert colussus hp by 0.25, reduced it's ms time by 5, added synergies map: 3, compass: 1, bosskey: 3 (all subtypes)
* 7 different bottled contents: added synergies map: 3, compass: 3 (subtypes)