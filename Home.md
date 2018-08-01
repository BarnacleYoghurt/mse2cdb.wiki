mse2cdb is a command line tool that imports cards from an .mse-set file directly into a .cdb database for YGOPro. Lua scripts can be used to configure how the cards are parsed, allowing the tool to be adapted to various templates and languages.

The import process works sort of like this:

![Import Process](https://i.imgur.com/ABB4gRx.png)

The textual card data in the .mse-set file is transformed into a tree structure of [[MSEDataNode]]s. Then, the subtrees corresponding to each individual card are one after another passed to [[user-specified Lua scripts|Lua Components]], which extract the various values and return them to the program. Finally, the card data obtained this way is written to the target .cdb file, where it can be used by YGOPro.