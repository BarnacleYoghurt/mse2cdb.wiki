The MSE set data read by the program is converted to a tree structure consisting of nested MSEDataNodes, with each line becoming exactly one node. These nodes are also what is passed to the Lua functions that do the actual parsing.

Consider the following (shortened) content of the MSE set file:
```
game: yugioh
stylesheet: standard
set info:
	title: My Set
card:
	name: My monster
	card type: effect monster
	attribute: fire
	rule text: something something
	attack: 1000
	defense: 1000
card:
	name: My spell
	card type: spell card
	attribute: spell
	level: <sym-auto>^</sym-auto>
	rule text:
		oh wow
           	it has multiple lines
```
This would be converted into a tree that looks like this, with each rectangle being one node:

![MSEDataNode Example](https://i.imgur.com/KHFaqpY.png)

## Node properties
Each node is defined by three properties: A string value, a string-indexed list of children, and the original text its children were generated from.
### Value
The content of the first line of the text used to generate the node. If the line contains a colon, the value is only the portion after it (with no leading space) while the portion before is used as the key of this node in the parent's list of children.

In the example image above, the labels inside the nodes represent the values.
### Children
All lines in the original text with an indent greater than the first one are transformed into child nodes, which are generated the same way as the parent node. The portion of the line before the colon is used as the key if there is any, otherwise the key is simply a blank string (`""`). Multiple child nodes can have the same key.

In the example image above, the children of a node are those it points to and the labels that interrupt the edges represent the keys.
### Original Text
In order to allow unobstructed access to values that span multiple lines and therefore nodes, the text used as a basis for all of its children is also stored. This way, the complete multiline value can simply be accessed from the parent node.

The original text is not represented in the example image to save space, but can be easily imagined by looking at the given MSE set file content. The root node's original text is the entire file and the original text of leaf nodes like "game: yugioh" is empty. For the first "card" node, the original text would be:
```
name: My monster
card type: effect monster
attribute: fire
rule text: something something
attack: 1000
defense: 1000
```
And, to highlight the practical applications, the original text of the "rule text" node in the second "card" node would be:
```
oh wow
it has multiple lines
```
### Functions
To access the above properties, three functions are provided. All of them take a string key and return something from the first node with that key (keys are usually unique within individual cards, which is why the possibility of multiple child nodes with the same key is ignored here). The functions are:

* `data:GetChildNode(key)`: Get an entire child node. Due to technical limitations, the return value of this function is currently overwritten with every call, meaning you can only store a node obtained this way until you get another. If the key does not match any children, this returns a node with no data or children.
* `data:GetChildValue(key)`: Get the value of a child node. If the key does not match any children, this returns an empty string.
* `data:GetChildFullContent(key)`: If the child node has a non-empty value, this does the same as GetChildValue. If it doesn't, it returns the original text of that child instead. Basically, use this if there's a chance the value you're looking for spans multiple lines. If the key does not match any children, this returns an empty string.

