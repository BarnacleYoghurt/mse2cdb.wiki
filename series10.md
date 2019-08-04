**For template:** https://www.deviantart.com/serenade87/art/Series-10-MSE-Template-2017-Link-LQ-Edition-671826063

## Notes
* Default **ot** is 3 (TCG+OCG), which means imported cards will receive no special marking in YGOPro.
* Default **alias** and **category** are 0.
* **str1-str16** are read from MSE's **notes** field. Each line enclosed in {{}} (double curly braces) is used for one of the str fields, in order from top to bottom. All other lines are ignored.
* Additional options for the **notes** field (can go anywhere):
  * **\[\[SummonAs:\<Stats\>\]\]**: Specifies stats for trap monsters (or similar mechanics), with \<Stats\> being a block in the same format of (<Type>/<Attribute>/Level <Level>/ATK <ATK>/DEF <DEF>) you'd find in a trap monster's description. The description itself is also searched if you don't specify this, so you only need it if the program can't find the stats there for some reason. Making \<Stats\> simply the word "No" instead disables the search in the description.