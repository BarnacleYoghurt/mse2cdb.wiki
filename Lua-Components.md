To configure how cards should be converted from MSE to YGOPro data, several Lua scripts are employed that can and should be edited by users to suit individual needs. These scripts fall into three categories:

* General scripts: Loaded first. Have only one version that's used for all languages and templates.
  * [[YGOPro Constants]]
  * [[Utility Functions]]
* Language-specific scripts: Loaded second. These scripts are found in subdirectories of lua/lang and are selected based on the language parameter.
  * [[Dictionary]]
  * [[Archetype Dictionary]]
* [[Template Parser]]: Loaded last. This script is where the actual conversion work is done and is selected based on the template parameter. Being the final step in the load order means that all previously defined elements are immediately available, allowing you to, for instance, add template-specific information to the language dictionaries.