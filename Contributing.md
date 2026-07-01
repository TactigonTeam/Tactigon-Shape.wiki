## Contributing

<img width="601" height="601" alt="shape_structure" src="https://github.com/user-attachments/assets/e477f23b-bc10-4da3-b544-3c60c40d66f5" />


We welcome contributions from the community! Tactigon Shapes runs inside a Docker container, which is a self-contained environment with everything the application needs to run (Python, libraries, configurations). By default, the project downloads a pre-built image from the cloud (`nextdeveloper/tactigon-shapes`) — this is convenient for end users, but as a contributor you need Docker to build the image from your local code instead, otherwise your changes won't be visible.

To contribute:

1. **Fork the repository.**

2. **Create a new branch** for your feature or bug fix.

3. **Configure Docker to build from your local code.** Since the container automatically pulls the image from `nextdeveloper/tactigon-shapes`, you need two small adjustments to test your changes locally:

   * Inside `docker-compose.yml`, under `tactigon-shapes`, comment out `image: nextdeveloper/tactigon-shapes` and add a `build` directive that points to the local Dockerfile:

```yaml
   tactigon-shapes:
       # image: nextdeveloper/tactigon-shapes
       build:
         context: .
         dockerfile: Dockerfile
```

   * In `start.sh`, add `--build` at the end of the `docker compose up -d` command. This forces Docker to rebuild the image from your local code every time you start the project.

   > **Note:** these two changes are only for your local development environment — don't include them in the final pull request, as they would break the standard configuration for other users.

4. **Submit a pull request** with a detailed description.

---

We appreciate your interest in Tactigon Shapes! If you encounter any issues or have feedback, feel free to [open an issue](https://github.com/TactigonTeam/Tactigon-Shape/issues).

---

## Creating Custom Blocks

Tactigon Shapes is a visual programming system based on [Blockly](https://developers.google.com/blockly), Google's open-source library for block-based programming. Users build their programs by dragging and connecting colored blocks, which the system then translates into Python code that runs on the device.

Sometimes the standard set of blocks isn't enough and you need to create something specific to your use case. Creating a custom block means working at three levels:

1. **Design the block visually** — define its shape, inputs, color, and behavior using [Blockly Developer Tools](https://developers.google.com/blockly/guides/create-custom-blocks/blockly-developer-tools), an online editor that lets you build blocks without writing code manually.
2. **Register the block in the project** — paste the auto-generated JSON into Tactigon Shapes so the system knows the block exists.
3. **Write the Python logic** — define the actual function that runs when the block is executed, and the generator that translates the visual block into a Python call.

In this guide we'll walk through all three levels, using two reference examples (`to_uppercase` and `quadratic_equation`) and a simpler exercise (`example_block`) for first-time users.

---

### Designing a Block in Blockly Developer Tools

[Blockly Developer Tools](https://developers.google.com/blockly/guides/create-custom-blocks/blockly-developer-tools) is a web interface where you design your block visually. You drag the properties you need, see a real-time preview, and copy the generated JSON when you're done.

![](images/blockly_overview.png)

Here's an overview of all the options available, so you can configure your block without confusion.

#### Name

The internal identifier of the block — the string the code uses to recognize it. **Users never see this name**; it only matters for the code that registers and uses the block.

#### Input

Defines the slots where other blocks or values can be connected. There are three types:

* **Value** — a slot where the user attaches another block that returns a value (a number, a string, etc.). The most common type. For example, in a "square root" block, you'd use a value input where the user plugs in the number to be rooted.
* **Statement** — a slot where the user attaches a sequence of instruction blocks. Used when your block executes other blocks inside it (like the body of an `if` or a `for` loop).
* **Dummy** — no slot at all. Used purely for layout, to add a line break and organize elements visually across multiple rows.

Each input has a **name** (the internal identifier) used by the code to retrieve the value placed in that slot. If your block has multiple inputs, each one needs a unique name.

> **Important — visible label vs. internal name:** the name of an input is *not* what the user sees. To show a label next to an input, you add a `field` of type `label` inside it. For example, in a square block: the field label "n²" is what the user reads on the block, while the input name `number_to_be_squared` is what the code uses to retrieve the value.

#### Fields

Fields are the visual and interactive elements that live inside an input. Available types:

* **Label** — static text, only visual. The user reads it but cannot edit it (e.g., "Number" or "n²").
* **Text input** — an editable text box where the user can type.
* **Numeric input** — a numeric box with optional `min`, `max`, and `precision` (use `0` for integers only, `0.1` for one decimal, etc.).
* **Dropdown** — a menu with predefined options. Each option has two values: the one shown to the user and the internal one used by the code (e.g., `["+", "PLUS"]`).
* **Checkbox** — a true/false toggle.
* **Variable** — a field to select or create a variable.
* **Image** — displays an image inside the block.
* **Angle** — an angle picker, returns degrees.

When you add a field inside an input, you can position it `left`, `right`, or `centre` relative to the slot.

#### Connection Checks

A connection check filters what data type can connect to a slot or be returned as output. If the types don't match, Blockly physically prevents the user from attaching the block — a built-in form of validation that catches errors before runtime.

Available types:

* **any** — accepts any type of data
* **Boolean** — only true/false
* **Number** — only numbers
* **String** — only text
* **Array** — only lists/arrays
* **Custom** — you can define your own type name (useful for blocks that should only connect to each other)

For example, in a square block, setting the input's connection check to `Number` ensures the user can only attach blocks that produce a number.

#### Connections

Defines how the block connects to others around it:

* **No connections** — the block stands completely alone, doesn't attach to anything.
* **Left output** — the block returns a value and snaps horizontally inside another block as an argument. Used when your block computes something and the result feeds another block (e.g., a math operation).
* **Top + Bottom** — a normal instruction block, snaps vertically with others above and below.
* **Top connection only** — attaches under another block but has nothing below it (typical of final blocks in a sequence).
* **Bottom connection only** — only blocks below can attach to it (typical of starter blocks).

When you choose **left output**, you'll also see an **output connection check** to specify the data type returned.

#### Tooltip, Help URL, Colour

* **Tooltip** — text shown when the user hovers over the block. Use it to briefly describe what the block does.
* **Help URL** — optional link to external documentation, opened from the right-click menu.
* **Colour** — the block's colour, expressed as an HSL hue from 0 to 360.

#### Output Configuration

Once your block is designed, the right panel of Blockly Developer Tools generates everything you need:

* **Block Definition format**: choose **JSON** (this is what Tactigon Shapes expects).
* **Code generator language**: choose **Python**.
* **Block Definition** — the JSON describing your block, ready to be copied.
* **Generator Stub** — the skeleton of the JavaScript function that will translate the block into Python code, with TODO markers where you'll add your logic.

> **Note:** you don't need to copy the **Code Headers** — Blockly imports are already handled by Tactigon Shapes.

---

### Steps to Create Custom Blocks

In this guide we'll create two example blocks — `to_uppercase` (converts a string to uppercase) and `quadratic_equation` (solves a second-degree equation) — and add them to a new custom category.

#### Step 1 — Create a Category (Optional)

If you want to organize your blocks, you can create a new category in the toolbox or add your block to an existing one. To create a new category, go to the [edit.jinja](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/templates/shapes/edit.jinja) file in the **Shapes** module — this file defines the entire toolbox structure (the sidebar panel where users pick blocks).

At the bottom of the existing categories, add your new one:

```xml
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

> **Important:** all block, field, and value names inside a category must be unique — duplicates cause registration errors.

![<!-- IMG-NEW-3: screenshot of edit.jinja showing the new Custom Math category -->](images/edit_jinja_category.png)

#### Step 2 — Design Your Block

Open [Blockly Developer Tools](https://developers.google.com/blockly/guides/create-custom-blocks/blockly-developer-tools) and design your block using the options described in the [previous section](#designing-a-block-in-blockly-developer-tools). When you're done, copy the JSON from the **Block Definition** panel.

Here's the JSON for the `to_uppercase` block:

```json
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
    "colour": "#f1c40f"
}
```

#### Step 3 — Register the Block in Tactigon Shapes

Now we move to the [custom_blocks.js](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/static/js/custom_blocks.js) file in the **Shapes** module. This is where the project registers all the visual blocks.

Inside `loadCustomBlocks` (which already exists and contains calls for all existing block groups), add a new call for your custom group at the end of the list:

```javascript
// other functions call
loadCustomMathBlocks();     // <- New category load function call
```

![](images/20260430135113.png)

Then, further down in the same file, define the `loadCustomMathBlocks` function and paste your JSON definitions inside it:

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
            "colour": "#f1c40f"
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
            "colour": "#ff00f7",
            "tooltip": "Calculates the solutions (roots) of a quadratic equation. Returns a list containing 0, 1, or 2 real numbers."
        }
    ]);

    Blockly.common.defineBlocks(blocksDefinitions);
}
```

After saving, restart the project — you'll see the new category and the new blocks in the workspace.

<img width="745" height="540" alt="immagine_1" src="https://github.com/user-attachments/assets/88637bd1-7d87-47d5-aa88-7c7b3e99c951" />

#### Step 4 — Write the Python Logic

A visual block is just a graphic shape until you tell the system what Python code it should produce. This step has two parts: defining the actual Python helper function (the one that does the work), and writing the generator (the function that translates the block into a string of Python code).

Tactigon Shapes can generate code in JavaScript, Python, PHP, or Dart, but we recommend **Python** because almost all our projects use it.

**4a — Add the Python helper function.** In the same `custom_blocks.js` file, locate `defineImportsAndLibraries` and add your Python function inside the returned string. For the quadratic equation:

```javascript
function defineImportsAndLibraries() {
    return `
# Shapes by Next Industries

# imports and functions
def quad_equation(a, b, c):
    import math
    if a == 0:
        return [-c/b] if b != 0 else []
    delta = b**2 - 4*a*c
    if delta < 0:
        return []
    elif delta == 0:
        return [-b / (2*a)]
    else:
        return [(-b + math.sqrt(delta)) / (2*a), (-b - math.sqrt(delta)) / (2*a)]

# ---------- Generated code ---------------

`;
}
```

This function handles all cases: linear degenerate (a=0), no real solutions (negative delta), one solution (zero delta), or two solutions.

**4b — Register the generator.** Inside `defineCustomGenerators`, add a call to your new generator function at the end of the list:

```javascript
// other functions define
defineCustomMathGenerators();     // <- New category define function
```

**4c — Define the generator function.** Below `defineCustomGenerators`, add the actual generators:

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

> **Important — generator vs Python function:** the generator does *not* compute the result. It produces a string of Python code (e.g., `"quad_equation(1, -3, 2)"`) that gets executed when the user runs the shape. The actual computation happens in the Python helper function defined in step 4a.

![<!-- IMG-NEW-5: screenshot of defineCustomMathGenerators function in custom_blocks.js -->](images/define_generators.png)

#### Step 5 — Run and Test

Restart the project, drag your new blocks into the workspace, attach values, and run the shape to verify everything works.

---

### Demo Video

Here's a video walkthrough showing the full process of creating a custom block in Tactigon Shapes:

- [Part 1 — Setup, fork, and Docker configuration](videos/Creazione%20dei%20blocchi%20con%20sottotitoli%20def%20parte%201_1.mp4)
- [Part 2 — Designing the block in Blockly and registering it](videos/Creazione%20dei%20blocchi%20con%20sottotitoli%20def%20parte%201_2.mp4)
- [Part 3 — Writing the Python logic and testing](videos/Creazione%20dei%20blocchi%20con%20sottotitoli%20def%20parte%201_3.mp4)

> Click each link to download or view the video in your browser.

---

## Exercises

Now it's your turn. Below are three exercises in increasing order of complexity. For each one, follow the same flow described in the previous sections: design the block in Blockly Developer Tools, register it in `custom_blocks.js`, write the Python helper, and define the generator. Test by running a shape that uses your new block.

We recommend starting with **Exercise 1** if this is your first custom block — it's the simplest and lets you get familiar with the full workflow before tackling more complex blocks.

---

### Exercise 1 — Square a Number (`example_block`)

**Goal:** create a block that takes a number and returns its square (n²).

**Specifications:**

* **Name:** `example_block`
* **Input:** one value input named `number_to_be_squared`, accepting only `Number`
* **Visible label:** `n²` (or `number`, as in the screenshot below)
* **Output:** `Number` (left output, since the block returns a value)
* **Tooltip:** "Please insert a number to be squared"
* **Colour:** hue 330 (pink)

**Block design reference:**

![Reference: example_block in Blockly Developer Tools](images/blockly_overview.png)

**What you need to write:**

1. Add the block to the `Custom Math` category in `edit.jinja`
2. Paste the JSON definition inside `loadCustomMathBlocks` in `custom_blocks.js`
3. Add a Python helper function `power(x)` inside `defineImportsAndLibraries` that returns `x**2`
4. Define the generator inside `defineCustomMathGenerators` so the block produces the string `power(<value>)`

**How to test:** drag the block into the workspace, attach a number block (e.g., `5`), connect the output to a Debug block, and run the shape. Expected result: `25`.

---

### Exercise 2 — Uppercase Converter (`to_uppercase`)

**Goal:** create a block that takes a string and prints it in uppercase.

**Specifications:**

* **Name:** `to_uppercase`
* **Input:** one value input named `TEXT`, accepting only `String`
* **Visible label:** `To Uppercase`
* **Connections:** top + bottom (this is an instruction block, not a value-returning one)
* **Colour:** `#f1c40f` (yellow)

**What you need to write:**

1. Add the block to the `Custom Math` category in `edit.jinja`
2. Paste the JSON definition inside `loadCustomMathBlocks`
3. Define the generator so the block produces the Python string `debug(logging_queue, <value>.upper())`

> **Hint:** for this exercise no extra Python helper is needed — Python's built-in `.upper()` method does the work.

**How to test:** drag the block into the workspace, attach a string block (e.g., `"hello world"`), and run the shape. Expected result printed in the console: `HELLO WORLD`.

You can find the full reference solution in the [Steps to Create Custom Blocks](#steps-to-create-custom-blocks) section above.

---

### Exercise 3 — Quadratic Equation Solver (`quadratic_equation`)

**Goal:** create a block that solves a quadratic equation in the form `±ax² ±bx ±c = 0` and returns the list of real solutions.

**Specifications:**

* **Name:** `quadratic_equation`
* **Inputs:** three value inputs (`a_coeff`, `b_coeff`, `c_coeff`), accepting only `Number`
* **Fields:** three dropdowns (`op_1`, `op_2`, `op_3`) with options `+` and `-` for the sign of each coefficient
* **Visible label:** displays the equation visually as `± a x² ± b x ± c = 0`
* **Output:** `Array` (the block returns a list of 0, 1, or 2 real solutions)
* **Colour:** `#ff00f7` (magenta)

**What you need to write:**

1. Add the block to the `Custom Math` category in `edit.jinja`, including default coefficient values via `<shadow type="math_number">` blocks
2. Paste the JSON definition inside `loadCustomMathBlocks` (note `inputsInline: true` to keep all elements on one row)
3. Add a Python helper function `quad_equation(a, b, c)` inside `defineImportsAndLibraries` that handles all cases (delta negative, zero, positive, or `a = 0`)
4. Define the generator inside `defineCustomMathGenerators`. The tricky part: read the three dropdowns, and prepend a `-` to each coefficient when the dropdown value is `MINUS`

**How to test:** drag the block into the workspace, set coefficients to solve a known equation (e.g., `x² − 3x + 2 = 0`, which has solutions `1` and `2`), connect the output to a Debug block, and run the shape.

You can find the full reference solution in the [Steps to Create Custom Blocks](#steps-to-create-custom-blocks) section above.

---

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