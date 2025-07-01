## Creating Custom Blocks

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
Contains trained model files and metadata (e.g., for gesture).

### speech
Contains speech recognition models and scorer files.

### tactigon_speech
Main Python package for the project.

### Main file (Python)

This is the main entry point for your application. It parses command-line arguments for the server address and port, then creates and starts a Server instance from the tactigon_shapes package. Running this file will launch the Tactigon Shapes server.

![image](https://github.com/user-attachments/assets/42c5637b-7e1a-4b11-9490-8269c6a5b297)

# Module Structure

In the project, there is a folder called tactigon_shapes, which contains all the code. Inside this folder, there is another folder called modules, which includes our modules integrated with Tactigon Shapes.

Typically, each module should contain the following files.

![image](https://github.com/user-attachments/assets/769ffe25-9a5d-4342-97c4-9503f34bfa16)

* blueprint.py - Flask Blueprint for routing and web endpoints.
* extension.py - Interfaces/integration logic for the module.
* manager.py:  - Business logic and state management.
* models.py:   - Data models specific to the module.
* templates/, static/: HTML templates and static files (JS, CSS) for the module’s web UI (Here we use Jinja files for UI).

# How to create a Module ?

Shapes is an open-source environment; therefore, it’s possible to add both custom modules and custom blocks. This guide will walk you through the steps to create a module.

1. First, as we mentioned above, create a new folder inside the modules folder. (You can choose any name.)

![image](https://github.com/user-attachments/assets/a9efc003-9583-40f5-b82a-ec8b30fe0ca3)

2. Add empty or template files 

- __ init __.py, 
- blueprint.py
- extension.py 
- manager.py 
- models.py, 
- folders for templates/ and static/ if needed.

3. Whenever you want to add Jinja files (pages) for UI, you can add them to the templates folder.

![image](https://github.com/user-attachments/assets/9bbebbab-dc01-4dcc-aaa0-3776c2976dbf)

4. In models.py define the data structures (classes) needed for your module (e.g., device configs, states).

![image](https://github.com/user-attachments/assets/51371194-5dba-4c12-8737-4d13ca3b189c)

5. In manager.py, write the business logic or functions

![image](https://github.com/user-attachments/assets/62e5d3eb-29c6-46b1-9acc-b14d315d1d22)

6. In extension.py, add integration logic or interfaces for external systems/devices.

![image](https://github.com/user-attachments/assets/54c36264-1f20-49ad-85c6-9d92e2ed01d8)

7. In blueprint.py, set up Flask routes for your module's web UI and API. Create HTML templates and static files for the UI if needed.

![image](https://github.com/user-attachments/assets/d5eb019d-2f06-4a55-b76a-425215bb8c8e)

Make sure that when you create Jinja files (HTML, CSS), you specify them within the blueprint.py file. In this case, when the user visits /zion on the URL, we configure it to return the index.jinja file to the user.

![image](https://github.com/user-attachments/assets/d1ae68e7-0643-4951-a9c5-296d84e2cf17)

Therefore, when users go to /zion, users will see this page, which is index.jinja file inside zion folder.

![image](https://github.com/user-attachments/assets/a5b0b543-31cb-4879-8512-b96c04939454)


Also, if you need to create custom blocks for your module, we've created a separate guide on how to do so. You can visit by clicking this [link](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Contributing#creating-custom-blocks).

![image](https://github.com/user-attachments/assets/b134b3d4-da85-4f7e-bddb-3787a8db7744)

8 First, import both extension and manager from the folder that you created (module).

![image](https://github.com/user-attachments/assets/6f23fe94-70dc-436f-bd4d-d3a8c8c3bf89)

9 Then you need to configure your module in the main app, which is tactigon_shapes/__init__.py

![image](https://github.com/user-attachments/assets/f6fb7531-de82-4473-89e7-90192cb69baf)

10 Register your blueprint in the main app (tactigon_shapes/__init__.py).

![image](https://github.com/user-attachments/assets/4fcf9723-a6fa-451a-9e1d-cdab9b4ecf06)

11. Now you can create a link on the navbar. This makes it easier to go to your custom module and interact with it.

![image](https://github.com/user-attachments/assets/90540388-0af3-44e3-81f4-6531e7cbf810)

You can add your own icon to connect with our template by modifying this file. (tactigon_shapes/templates/base.jinja)

![image](https://github.com/user-attachments/assets/534bfb81-14f0-43ca-9aae-49574021b992)

12. Whenever your application needs to push live data or status updates from the server to the client automatically and instantly you can use our SocketApp inside the (tactigon_shapes/modules/socketio/extension.py)

This class is a bridge between your Flask backend and the frontend, sending live updates about the system’s state to the web clients.

![image](https://github.com/user-attachments/assets/eb5a2429-f62b-4796-9b03-947dfe315f77)


