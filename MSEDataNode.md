The MSE set data read by the program is converted to a tree structure consisting of nested MSEDataNodes. These nodes are also what is passed to the Lua functions that do the actual parsing.

Consider the following content of the MSE set file:
```mse version: 0.3.8
game: yugioh
stylesheet: standard
set info:
	title: My Set
card:
	has styling: false
	notes: 
	time created: 2018-07-28 08:20:30
	time modified: 2018-07-28 08:20:30
	card type: effect monster
	name: My monster
	attribute: fire
	level: <sym-auto>*</sym-auto><sym-auto>*</sym-auto><sym-auto>*</sym-auto>
	image: 
	type 1: <word-list-ENrace>Warrior</word-list-ENrace>
	type 2: <word-list-ENeffect>Effect</word-list-ENeffect>
	type 3: <word-list-ENeffect></word-list-ENeffect>
	type 4: <word-list-ENeffect></word-list-ENeffect>
	monster type: <prefix>[</prefix><word-list-ENrace>Warrior</word-list-ENrace><sep> / </sep><word-list-ENeffect>Effect</word-list-ENeffect><sep-soft></sep-soft><word-list-ENeffect></word-list-ENeffect><sep-soft></sep-soft><word-list-ENeffect></word-list-ENeffect><sep>]<soft></soft></sep>
	rule text: something something
	attack: 1000
	defense: 1000
card:
	has styling: false
	notes: 
	time created: 2016-02-26 08:32:20
	time modified: 2016-02-26 08:33:48
	card type: spell card
	name: My spell
	attribute: spell
	level: <sym-auto>^</sym-auto>
	image: 
	rule text:
		oh wow
           	it has multiple lines
```
This would be converted into a tree that looks like this:
(image here)

## Node properties
Each node is defined by three properties: A string value, a string-indexed list of children, and the original text its children were generated from.
### Value
The content of the first line of the text used to generate the node. If the line contains a colon, the value is only the portion after it (with no leading space) while the portion before is used as the key of this node in the parent's list of children.
### Children
All lines in the original text with an indent greater than the first one are transformed into child nodes, which are generated the same way as the parent node. The portion of the line before the colon is used as the key if there is any, otherwise the key is simply a blank string (`""`). Multiple child nodes can have the same key.
### Original Text
In order to allow unobstructed access to values that span multiple lines and therefore nodes, the text used as a basis for all of its children is also stored. This way, the complete multiline value can simply be accessed from the parent node.
### Functions
To access the above properties, three functions are provided. All of them take a string key and return something from the first node with that key (keys are usually unique within individual cards, which is why the possibility of multiple child nodes with the same key is ignored here). The functions are:

* `data:GetChildNode(key)`: Get an entire child node. Due to technical limitations, the return value of this function is currently overwritten with every call, meaning you can only store a node obtained this way until you get another.
* `data:GetChildValue(key)`: Get the value of a child node.
* `data:GetChildFullContent(key)`: Get the original text of a child node.

