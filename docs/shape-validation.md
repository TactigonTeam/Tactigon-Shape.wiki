# SHAPE VALIDATION
While building your Shape the system checks for errors that could create issues within the created program. these are the errors you may see during editing. The validation occurs when pressing the “save Shape” button, error messages will appear on the top right corner, preventing the saving of the shape.

## Floating Blocks
Any block that is not a function block or a variable setting block (e.g. any block with a left connection, Debug, keyboard Press…) must be connected to another block inside the Main app or a function block. The blocks that CAN stay on top (the most external ones) are:
- The main Tactigon APP
- all function blocks
- "set variable" blocks, connected to the relative value (these blocks will specify the set value only once, before the main program starts)

## Reserved Names
a list of words is forbidden to use as variable or function name in order to avoid conflicts

- the forbidden words are: "zion","code","logging_queue","debug","data","main","tskin","tspeech","gesture","ironBoy","touch","braccio"

![image](https://github.com/user-attachments/assets/c0646a5b-d5a2-421a-bc98-f53c0224e117)
