**For template:** http://www.mediafire.com/download/n7seu904xqat9tn/yugioh-ygopro-anime.mse-installer

## Notes
* Default **ot** is 3 (TCG+OCG), which means imported cards will receive no special marking in YGOPro.
* Default **alias** and **category** are 0.
* **desc** is read from MSE's **notes** field. Everything up to the first occurence of "---" (can also be more, but not fewer "-") is used as the card text, other notes can go after that marking. Also, tab characters at the start of each line are automatically removed by the script to deal with some weird indenting in the notes field that occured during my tests.
* **str1-str16** are read from MSE's **notes** field. Each line enclosed in {{}} (double curly braces) is used for one of the str fields, in order from top to bottom. All other lines are ignored.