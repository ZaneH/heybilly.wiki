# Developer Guide for Integrating New Nodes

Welcome to the development guide for integrating new nodes into the system. This document provides a step-by-step process for developers to add new functionalities, ensuring a smooth integration with the existing infrastructure.

**⭐️ The first step** is to think about what you'll call it. The convention is `service.action` for example `twitter.post` or `volume.set` so think about what your node interacts with and what it does. Simple nodes are easier for the model to work with, it also allows more flexibility.

## Overview

Integrating a new node involves three primary steps:

1. Adding fine-tuning examples.
2. Creating a new node class.
3. Registering the node in the node map.

Follow the detailed steps below to successfully integrate your new node.

## Step 1: Adding Fine-Tuning Examples

Fine-tuning examples help the AI understand how to use the new node. Add your fine-tuning examples to `./fine_tune_data/builder.openai.jsonl`.

1. **Format Examples**: Each example should be in JSON Lines format. Here's the structure:

```json
{"messages":[
    {"role":"system","content":""},
    {"role":"user","content":"Your user input"},
    {"role":"assistant","content":"Your expected AI response"}
]}
```

Unfortunately, for now, you'll need to craft your first few examples from scratch. But you can ask ChatGPT to create more examples. Omit the system prompt for faster results. Aim for *at least* 7 high quality examples to train the model thoroughly.

## Example

```json
{"messages":[{"role":"system","content":"SYSTEM_PROMPT"},{"role":"user","content":"Billy, please increase the volume."},{"role":"assistant","content":"{\"nodes\": {\"1\": {\"type\": \"input.voice\",\"text\": \"Billy, please increase the volume.\",\"outputs\": [\"2\"]},\"2\": {\"type\": \"volume.set\",\"value\": \"+1\",\"outputs\": [\"3\"]},\"3\": {\"type\": \"done\"}}}"}]}
```

2. **Be Descriptive**: Ensure that the examples cover various scenarios and use cases for the new node.

3. **Review**: Double-check your examples for correctness and clarity.

## Step 2: Creating a New Node Class

Create a new class for your node in `./src/graph/nodes`. Use the code below as a starting point.

1. **Class Name**: The class name should match the node's name (e.g., `VolumeSetNode` for `volume.set`).

2. **Inherit from `ActionNode`**: Ensure your class inherits from the base `ActionNode`.

3. **Implement `execute` Method**:
    - The `execute` method contains the core logic of the node.
    - Use `input_data` to handle inputs from previous nodes.
    - The method should return the node's output value.
    - Use `self.data['...'] = '...'` to add info for the model. Can be used to add the result of a real-time query for example.

4. **Implement `validate_inputs` Method**:
    - This method validates the inputs required for the node's operation.
    - Return `True` if the validation passes, otherwise `False`.

5. **`create_queue` Attribute** (Optional):
    - If your node interacts with external systems (like a Discord bot), set `create_queue` to `True`.
    - A RabbitMQ queue matching your node type will be created for external consumers that you may create.
    - Nodes that are handled internally don't usually need a queue.

## Step 3: Registering the Node in the Node Map

Register your node in the node map located at `./src/graph/builder`.

1. **Import Your Node**: At the top of `builder`, import your node class.

```python
from src.graph.nodes.your_own import YourOwnNode
```

2. **Add to Node Map**:
- Add an entry to the node map associating your node type with your node class.
```python
NODE_MAP = {
    # ... existing nodes ...
    "your.node": YourOwnNode,
}
```

## Tips for a Smooth Integration

1. **Testing**: Thoroughly test your node in isolation and as part of the graph.
2. **Documentation**: Document any external dependencies or environment requirements.
3. **Error Handling**: Implement robust error handling within your node.

By following these steps, you can seamlessly integrate new nodes into the system, enhancing its capabilities and maintaining its robustness.