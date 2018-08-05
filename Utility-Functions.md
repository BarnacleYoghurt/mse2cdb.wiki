**Location:** `lua/utility.lua`

Defines various helper functions that can be used by template scripts, mostly concerned with string manipulation and non-trivial calculations. Like in YGOPro, these functions can be accessed with `aux.<Function Name>`. To extend this, simply add your function to the Auxiliary table directly in this file.

## Functions
### AddSetCode
`aux.AddSetCode(existing,new)`

Merges a new archetype id into an existing setcode value. If `existing` already contains `new` or a parent archetype id, that id is replaced. If `new` is the parent of an archetype id already contained in `existing`, it is ignored and the setcode remains unchanged. Otherwise, `new` is added to `existing` as an additional archetype. The result of the merge can be found in the function's return value.
### PendulumLevel
`aux.PendulumLevel(level,lscale,rscale)`

Builds and returns a value for the level column of the database from an actual level as well as the left and right pendulum scales.
### SymEscape
`aux.SymEscape(text, dict)`

Returns `text` with all MSE tags (e.g `<sym-auto>...</sym-auto>`) replaced with their content.  
Additionally, you can use the `dict` parameter to pass a table with custom replacements to the function. The keys of this table are regular expressionS describing the text you want to replace, while the values are the replacements themselves. For example, to replace `<sym-auto>*<\sym-auto>` with `●`, the table should contain `["<sym%-auto>%*</sym%-auto>"]="●"`.
### ToLines
`aux.ToLines(text)`

Returns an array of lines in `text`.
### BuildCardDescription
`aux.BuildCardDescription(type, ruleText, pendulumText, pendulumScale)`

Generates a full card description string in the format used by YGOPro, including not only the effect/flavor text, but also Pendulum Scale and Pendulum Effect where applicable. The card type is passed in with the parameter `type` and used to decide whether or not the pendulum portions should be included.