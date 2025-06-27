# Creating Custom Blocks

We'll walk you through how to create the block and handle the Python code generation. The easiest step is to create your custom blocks on the Blockly Developer website:  [Blockly Developer Tools](https://developers.google.com/blockly/guides/create-custom-blocks/blockly-developer-tools). This platform provides an intuitive interface for defining block shapes, fields, and behavior without needing to write code manually. You can customize the block's appearance, input types, and logic connections. Once your block is designed, the tool generates the corresponding JSON, which can be easily integrated into Tactigon Shapes project.

### Steps to Create Custom Blocks:

1. **Create a Category (Optional)**  
   - If you want to organize your blocks, you can create a new category or assign your block to an existing category.  
   - To create a new category, go to the [Edit](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/templates/shapes/edit.jinja) page in the **Shape** module.

```Html
  <category name="To Uppercase" colour="#f1c40f ">
      <block type="to_uppercase">
      </block>
  </category>
```

2. **Design Your Block**  
   - Use the Blockly Developer Tools to create your new block by customizing its inputs, logic, and appearance.  
   - Once done, copy the generated JSON code for your block.
```javascript
 Blockly.Blocks['to_uppercase'] = {
        init: function () {
            this.jsonInit({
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
              });
        }
};
```

3. **Add the Block to Tactigon Shapes**  
   - Paste the JSON code into the [Custom blocks file](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/static/js/custom_blocks.js) page in the **Shapes** module.  
   - After adding it, you will see both the new category (if created) and the new block in the Tactigon Shapes workspace.

![chrome_innQ8Zb8cg](https://github.com/user-attachments/assets/f993507d-b862-45f8-9bb3-c88f60cf46b7)

4. **Write Custom Code for the Block**  
   - You can write custom Python code for your block in the [Custom blocks file](https://github.com/TactigonTeam/Tactigon-Shape/blob/master/tactigon_shapes/modules/shapes/static/js/custom_blocks.js) page in the **Shapes** module.
   - From Tactigon Shapes, you can generate code in JavaScript, Python, PHP, or Dart based on the visual blocks. But we recommend using Python because almost all of our projects speak Python. 
```python
    python.pythonGenerator.forBlock['to_uppercase'] = function(block) {
        var text_to_print = Blockly.Python.valueToCode(block, 'TEXT', Blockly.Python.ORDER_ATOMIC) || "''";
        var code = `debug(logging_queue, ${text_to_print}.upper())\n`;
        return code;
    };  
```

5. **Run and Test**  
   - After creating your block, rerun the project and test your block by running your shape.

![chrome_32A8gvnK5J](https://github.com/user-attachments/assets/3af28103-b8f7-4981-96a6-72fb9a97ff3a)

Here, we have attached a demo video about how to create your own block in the Tactigon Shapes project.

https://github.com/user-attachments/assets/d420dd2d-30e9-48e7-b07b-90c5ae0e3bd6

---

## Contributing
We welcome contributions from the community! To contribute:
1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Submit a pull request with a detailed description.

---

We appreciate your interest in Tactigon Shapes! If you encounter any issues or have feedback, feel free to [open an issue](https://github.com/TactigonTeam/Tactigon-Shape/issues).


# Creating Custom Module

In this guide, we will show you how to add a new module to our Tactigon Shape ecosystem.

First, let's take a high-level look at the project structure.

### config
Contains configuration files for the application and its modules.

### Models
Contains trained model files and metadata (e.g., for gesture or speech recognition).

### speech
Contains speech recognition models and scorer files.

# How to create a new module

In the project, there is a folder called tactigon_shapes, which contains all the code. Inside this folder, there is another folder called modules, which includes our modules integrated with Tactigon Shapes.

Typically, each module should contain the following files.

* blueprint.py - Flask Blueprint for routing and web endpoints.
* extension.py - Interfaces/integration logic for the module.
* manager.py:  - Business logic and state management.
* models.py:   - Data models specific to the module.
* templates/, static/: HTML templates and static files (JS, CSS) for the module’s web UI.


