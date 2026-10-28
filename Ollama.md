# Ollama
## What is Ollama

Ollama is a tool that allows artificial intelligence models to run locally. In this environment, it is used together with Tactigon Shape to enable users to interact with artificial intelligence.

The environment is based on two main components:

- **Ollama:** manages and runs the AI model locally, making it accessible to applications that need it.
- **Tactigon Shape:** provides the interface through which users can interact with the model by sending prompts and receiving generated responses.

Ollama offers several advantages when working with artificial intelligence models. It allows models to run locally, reducing the need to send prompts and data to external AI services and providing greater control over the information processed. Once a model has been downloaded, it can be used without relying on a remote AI provider, provided that the local environment is correctly configured. Ollama also supports integration with compatible applications through an API, allowing tools such as Tactigon Shape to communicate with AI models. Finally, it supports different models, giving users the flexibility to choose the one that best suits their needs and the available hardware resources.

## Ollama Configuration
### Prerequisites

Before proceeding, an Ollama instance must be running and accessible. Tactigon Shape must also be configured to connect to the Ollama instance.

For instructions on installing and starting Tactigon Shape, refer to the [Tactigon Shape Setup Guide](https://github.com/TactigonTeam/Tactigon-Shape/wiki/Prerequisites-and-installing#install-tactigon-shapes).

Once these prerequisites have been met, you can proceed with configuring and using Ollama within Tactigon Shape.

## Creating Shape

**1.** Click **Create Shape**.

<img width="200" alt="Screenshot 2026-10-28 102354" src="https://github.com/user-attachments/assets/947f8e5d-c585-4351-8312-6dde020717b7" />

**2.**  Enter the required information to create the new Shape.

<img width="600" alt="config_Ollama" src="https://github.com/user-attachments/assets/c8059052-7ed2-4688-801c-385dd5423bd0" />

**3.** click **Create Shape**.

##  Using the Ollama Block

Once Ollama has been configured correctly, the Ollama block will be available in Tactigon Shape and ready to be used.

<img width="337" height="177" alt="Screenshot 2026-10-28 104747" src="https://github.com/user-attachments/assets/1bed3955-b7f7-4ec2-add5-8a2d108626a2" />

### Practical Example

The following example shows how to use the Ollama block in Tactigon Shape by sending a simple prompt and receiving a response from the AI model.

<img width="578" height="107" alt="Screenshot 2026-10-28 110731" src="https://github.com/user-attachments/assets/521bfbcc-79df-407c-8fc7-6ba822f70b79" />

<img width="600" alt="Screenshot 2026-10-28 110819" src="https://github.com/user-attachments/assets/55e4f238-c39d-4313-9937-570c460db203" />


