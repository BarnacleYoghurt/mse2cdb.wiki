**Location:** `lua/<template>.lua`

Defines a function for each column in YGOPro's cdb tables. These functions, with the MSE data of a single card as their parameter, are called by the program to generate the values that are written in the corresponding columns for that card.  

## Function Structure
All functions are organized inside the `CardData` table and receive a single parameter named `data`. Therefore, the full function signature is always `CardData.<name>(data)`.

The `data` parameter is an [[MSEDataNode]] representing a single card. Each function is called exactly once per card, but functions may also call each other to obtain any required values.

## Functions
This section lists each function used by the program with its expected return type. The function names, unless noted otherwise, also describe the cdb column in which this value will be written.
* `id`: unsigned integer
* `ot`: integer
* `alias`: unsigned integer
* `setcode`: unsigned long integer
* `type`: unsigned integer
* `atk`: integer
* `def`: integer
* `level`: unsigned long integer
* `race`: unsigned integer
* `attribute`: unsigned integer
* `category`: long integer
* `name`: string
* `desc`: string
* `str`: string array
  * Used for columns str1-str16
  * Array can contain less than 16 elements, the remaining ones are automatically assumed to be empty strings
  * Any strings after the 16th one are simply ignored
  * Strings must be in the correct (ascending) order inside the array, but the specific keys are irrelevant