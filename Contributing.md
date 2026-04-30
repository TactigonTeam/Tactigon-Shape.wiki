---

## Contributing
We welcome contributions from the community! To contribute:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Since the container will automatically pull the image from `nextdeveloper/tactigon-shapes`, to test in local you'll need to:
  - Inside `docker-compose.yml` under `tactigon-shapes` comment `image: nextdeveloper/tactigon-shapes` and add:
```YAML
tactigon-shapes:
    # image: nextdeveloper/tactigon-shapes
    build:
      context: .
      dockerfile: Dockerfile
```
  - In `start.sh` add `--build` at the end of `docker compose up -d`
4. Submit a pull request with a detailed description.

---

We appreciate your interest in Tactigon Shapes! If you encounter any issues or have feedback, feel free to [open an issue](https://github.com/TactigonTeam/Tactigon-Shape/issues).

## Creating Custom Blocks

We'll walk you through how to create the block and handle the Python code generation. The easiest step is to create your custom blocks on the Blockly Developer website:  [Blockly Developer Tools](https://developers.google.com/blockly/guides/create-custom-blocks/blockly-developer-tools). This platform provides an intuitive interface for defining block shapes, fields, and behavior without needing to write code manually. You can customize the block's appearance, input types, and logic connections. Once your block is designed, the tool generates the corresponding JSON, which can be easily integrated into Tactigon Shapes project. In this guide we'll create two different blocks, an uppercase and a quadratic equation block, we will add these new blocks into a new custom category.

### Steps to Create Custom Blocks:

1. **Create a Category (Optional)**  
   - If you want to organize your blocks, you can create a new category or assign your block to an existing category.  
   - To create a new category, go to the [Edit](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/templates/shapes/edit.jinja) page in the **Shape** module.
   - Be careful while picking the block/filed/value names, the must be all different.

```Html
<category name="Custom Math" colour="#ff00f7">  {# <- New category #}
  <block type="to_uppercase">     {# <- uppercase block #}
  </block>
  <block type="quadratic_equation">   {# <- quadratic equation block #}
    <field name="op_1">PLUS</field>
    <value name="a_coeff">
      <shadow type="math_number">
        <field name="NUM">1</field>
      </shadow>
    </value>
    <field name="op_2">MINUS</field>
    <value name="b_coeff">
      <shadow type="math_number">
        <field name="NUM">3</field>
      </shadow>
    </value>
    <field name="op_3">PLUS</field>
    <value name="c_coeff">
      <shadow type="math_number">
        <field name="NUM">2</field>
      </shadow>
    </value>
  </block>
</category>
```

2. **Design Your Block**  
   - Use the Blockly Developer Tools to create your new block by customizing its inputs, logic, and appearance.  
   - Once done, copy the generated JSON code for your block.
```JSON
{
    "type": "to_uppercase",
    "tooltip": "",
    "helpUrl": "",
    "message0": "To Uppercase %1",
    "args0": [
        {
        "type": "input_value",
        "name": "TEXT",
        "check": "String"
        }
    ],
    "previousStatement": null,
    "nextStatement": null,
    "colour": '#f1c40f'
}
```

3. **Add the Block to Tactigon Shapes**
  - First go into the [Custom blocks file](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/static/js/custom_blocks.js) page in the **Shapes** module.
  - Inside `loadCustomBlocks`, below the other function calls, add the new one.
```javascript
 // other functions call
 loadCustomMathBlocks();     // <- New category load function call
```
  - Then paste the generated JSON code inside the load function.
```javascript
function loadCustomMathBlocks() {
    const blocksDefinitions = Blockly.common.createBlockDefinitionsFromJsonArray([
        // uppercase JSON block definition
        {
            "type": "to_uppercase",
            "tooltip": "",
            "helpUrl": "",
            "message0": "To Uppercase %1",
            "args0": [
                {
                "type": "input_value",
                "name": "TEXT",
                "check": "String"
                }
            ],
            "previousStatement": null,
            "nextStatement": null,
            "colour": '#f1c40f'
        },
        // quadratic equation JSON block definition
        {
            "type": "quadratic_equation",
            "message0": "%1 %2 x² %3 %4 x %5 %6 = 0",
            "args0":[
                { "type": "field_dropdown", "name": "op_1", "options": [ ["+", "PLUS"], ["-", "MINUS"] ] },
                { "type": "input_value", "name": "a_coeff", "check": "Number" },
                { "type": "field_dropdown", "name": "op_2", "options": [ ["+", "PLUS"], ["-", "MINUS"] ] },
                { "type": "input_value", "name": "b_coeff", "check": "Number" },
                { "type": "field_dropdown", "name": "op_3", "options": [ ["+", "PLUS"],["-", "MINUS"] ] },
                { "type": "input_value", "name": "c_coeff", "check": "Number" }
            ],
            "inputsInline": true,
            "output": "Array",
            "colour": '#ff00f7',
            "tooltip": "Calculates the solutions (roots) of a quadratic equation. Returns a list containing 0, 1, or 2 real numbers."
        }
    ]);

    Blockly.common.defineBlocks(blocksDefinitions);
}
```
 
  - After adding it, you will see both the new category (if created) and the new blocks in the Tactigon Shapes workspace.

---- immagine_1 ----

<img width="745" height="540" alt="immagine_1" src="https://github.com/user-attachments/assets/5cda54cc-bdac-4974-a5a6-ba367ce2a5d0" />



4. **Write Custom Code for the Block**  
  - You can write custom Python code for your block in the [Custom blocks file](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/static/js/custom_blocks.js) page in the **Shapes** module.
  - From Tactigon Shapes, you can generate code in JavaScript, Python, PHP, or Dart based on the visual blocks. But we recommend using Python because almost all of our projects speak Python.
  - Paste your actual Python function inside the return of `defineImportsAndLibraries`
```javascript
function defineImportsAndLibraries() {
    return `
# Shapes by Next Industries

# imports and functions
def quad_equation(a, b, c):
    import math
    if a == 0:
        return [-c/b] if b != 0 else[]
    delta = b**2 - 4*a*c
    if delta < 0:
        return[]
    elif delta == 0:
        return [-b / (2*a)]
    else:
        return[(-b + math.sqrt(delta)) / (2*a), (-b - math.sqrt(delta)) / (2*a)]

# ---------- Generated code ---------------

`;
}
```
  - Inside `defineCustomGenerators`, below the other function defines add the new one.
```javascript
 // other functions define
 defineCustomMathGenerators();     // <- New category define function
```
  - Then paste the generated Javascript code inside the define function.
```javascript
function defineCustomMathGenerators() {
    // uppercase function
    python.pythonGenerator.forBlock['to_uppercase'] = function(block) {
        const text_to_print = Blockly.Python.valueToCode(block, 'TEXT', Blockly.Python.ORDER_ATOMIC) || "''";
        const code = `debug(logging_queue, ${text_to_print}.upper())\n`;
        return code;
    };
    // quadratic equation function
    python.pythonGenerator.forBlock['quadratic_equation'] = function (block, generator) {
        const value_a = generator.valueToCode(block, 'a_coeff', generator.ORDER_ATOMIC) || '0';
        const value_b = generator.valueToCode(block, 'b_coeff', generator.ORDER_ATOMIC) || '0';
        const value_c = generator.valueToCode(block, 'c_coeff', generator.ORDER_ATOMIC) || '0';

        const op_1 = block.getFieldValue('op_1');
        const op_2 = block.getFieldValue('op_2');
        const op_3 = block.getFieldValue('op_3');

        const a_finale = (op_1 === 'MINUS') ? '-' + value_a : value_a;
        const b_finale = (op_2 === 'MINUS') ? '-' + value_b : value_b;
        const c_finale = (op_3 === 'MINUS') ? '-' + value_c : value_c;

        const code = `quad_equation(${a_finale}, ${b_finale}, ${c_finale})`;
        return [code, Blockly.Python.ORDER_ATOMIC];
    };
} 
```

5. **Run and Test**  
   - After creating your block, rerun the project and test your block by running your shape.

---- immagine_2 ----
<img width="1599" height="870" alt="immagine_2" src="https://github.com/user-attachments/assets/ae075b95-e3af-48d0-89c9-bb4f904e436f" />


Here, we have attached a demo video about how to create your own block in the Tactigon Shapes project.

https://github.com/user-attachments/assets/d420dd2d-30e9-48e7-b07b-90c5ae0e3bd6

# Creating a Custom Module in Tactigon Shape

This guide will walk you through how to **add your own module** to the Tactigon Shape system.

---

## Project Structure Overview

Here's what each main folder does:

### `config`
Stores all config files for the app and its modules.

### `Models`
Holds trained machine learning models and related info.

### `speech`
Includes speech recognition models and files.

### `tactigon_speech`
The main Python package where everything connects.

### Main Python File
This file is where everything starts. It handles command-line options and runs the Tactigon server.

![image](https://github.com/user-attachments/assets/42c5637b-7e1a-4b11-9490-8269c6a5b297)

---

## Module Structure

Inside the project folder `tactigon_shapes`, you’ll find a folder named `modules`. This is where all modules live.

Each module should have:

![image](https://github.com/user-attachments/assets/769ffe25-9a5d-4342-97c4-9503f34bfa16)

- `blueprint.py`: Flask routes and web APIs.
- `extension.py`: Connects your module to other systems/devices.
- `manager.py`: Business logic and how your module works.
- `models.py`: Data structures for your module.
- `templates/`, `static/`: For web UI (Jinja HTML, CSS, JS).

---

## How to Create a Module

1. Inside `modules/`, create a new folder with your module’s name.

![image](https://github.com/user-attachments/assets/a9efc003-9583-40f5-b82a-ec8b30fe0ca3)

2. Inside that folder, add these files (empty or with templates):

- `__init__.py`  
- `blueprint.py`  
- `extension.py`  
- `manager.py`  
- `models.py`  
- `templates/` and `static/` folders if needed  

3. If you're building a web page, put your Jinja templates in the `templates/` folder.

![image](https://github.com/user-attachments/assets/9bbebbab-dc01-4dcc-aaa0-3776c2976dbf)

4. In `models.py`, define your module's data (like configs or status).

![image](https://github.com/user-attachments/assets/51371194-5dba-4c12-8737-4d13ca3b189c)

5. In `manager.py`, write your core logic (how it behaves or reacts).

![image](https://github.com/user-attachments/assets/62e5d3eb-29c6-46b1-9acc-b14d315d1d22)

6. In `extension.py`, connect to external devices or other modules.

![image](https://github.com/user-attachments/assets/54c36264-1f20-49ad-85c6-9d92e2ed01d8)

7. In `blueprint.py`, create Flask routes and link your Jinja UI files.

![image](https://github.com/user-attachments/assets/d5eb019d-2f06-4a55-b76a-425215bb8c8e)

Example:  
When users go to `/zion`, they'll see `index.jinja` from the `zion` module.

![image](https://github.com/user-attachments/assets/d1ae68e7-0643-4951-a9c5-296d84e2cf17)

This is what that page would look like:

![image](https://github.com/user-attachments/assets/a5b0b543-31cb-4879-8512-b96c04939454)

 Want to create **custom blocks**? Use [this link](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Contributing#creating-custom-blocks)

![image](https://github.com/user-attachments/assets/b134b3d4-da85-4f7e-bddb-3787a8db7744)

8. Import your module’s `extension` and `manager` where needed.

![image](https://github.com/user-attachments/assets/6f23fe94-70dc-436f-bd4d-d3a8c8c3bf89)

9. Register your module in `tactigon_shapes/__init__.py`.

![image](https://github.com/user-attachments/assets/f6fb7531-de82-4473-89e7-90192cb69baf)

10. Register the blueprint in the same file.

![image](https://github.com/user-attachments/assets/4fcf9723-a6fa-451a-9e1d-cdab9b4ecf06)

11. Add your module to the navigation bar (optional, but useful!).

![image](https://github.com/user-attachments/assets/90540388-0af3-44e3-81f4-6531e7cbf810)

To do this, update `tactigon_shapes/templates/base.jinja` to include your link and icon:

![image](https://github.com/user-attachments/assets/534bfb81-14f0-43ca-9aae-49574021b992)

12. Need real-time updates from server to browser?

Use `SocketApp` from `tactigon_shapes/modules/socketio/extension.py`. It pushes live data from your backend to the UI.

![image](https://github.com/user-attachments/assets/eb5a2429-f62b-4796-9b03-947dfe315f77)

---

That’s it! Now you know how to build a new module in the Tactigon Shapes system 🎉  

test by giova