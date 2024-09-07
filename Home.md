On this page you can find documentation on how to use the flow nodes (provided that you have replaced your execution.py with the custom version [here](https://github.com/SirVeggie/comfyui-flow-control))

This wiki is out of date. :)

## Blocking

`Simple Block` will block all nodes after it from executing. However, it will not block the nodes before it from executing. In the following images, nodes circled with red are blocked.

A block node also causes the following node to stop executing in the middle, whenever its input has been processed. In the following image, the `Do Something Here` nodes below the block node are also blocked, because their inputs into the switch node come after the block node's input. In other words, the switch node enters a blocked state after `any_01` input, and stop executing.

![blocking](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/blocking.png?raw=true)

Here, the block node is connected to the second input, so the first input of the switch node is still executed.

![blocking2](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/blocking2.png?raw=true)

The `Block Signal` and `Flow Block` combination can also prevent upstream nodes from executing. This is essentially the same as using a `Simple Block` in place of the `Block Signal`, and any node with two or more inputs in place of the `Flow Block` node, and still block upstream nodes. With the `Block Signal`, the blocking node has no inputs, so it's easier to not accidentally execute upstream nodes, and the intent is clearer.

It would be nice if these could be combined into a single `Block` node, but preventing upstream node execution with only one node would have required more significant changes to the `execution.py` file.

![blocking3](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/blocking3.png?raw=true)

Upstream nodes are not always blocked even with `Block Signal` and `Flow Block` or equivalent setup. Nodes with other consumers (marked blue) aside from the blocked branch will still be executed.

![blocking4](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/blocking4.png?raw=true)

This image combines points from previous explanations. Additionally, you can use a multi-reroute like this to block multiple downstream and upstream branches at once. As before, upstream nodes with other consumers are still executed.

![blocking5](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/blocking5.png?raw=true)

Simple example of disabling/enabling saving the image.

![save_toggle](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/save_toggle.png?raw=true)

This example conditionally saves the output image, if its dimensions are higher than `1024` per side. You could add this to an upscaling/hires workflow, where it will automatically only save the images you generated with hires/upscaling enabled. This is just a toy example.

![conditional_save](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/conditional_save.png?raw=true)

## Recover From Block

Continue nodes can resume a blocked branch further downstream. The `Simple Continue` will return `None`, if the branch was blocked, and the given input value otherwise. `Flow Continue` will similarly continue the execution, and choose the first non-None input, aka. first non-blocked branch. Note that all non-blocked branches connected to `Flow Continue` will still run (it does not stop after finding the first non-blocked branch).

The `Flow Continue` is identical to using `Simple Block` and rgthree's `Switch` node in tandem. In some corner cases, for some reason using the `Simple Continue` and `Switch` combination is more reliable (a bug). For example, while using [subnodes](https://github.com/vivax3794/ComfyUI-Sub-Nodes), some workflows inside a subgraph only worked correctly with the combination of the two nodes. However, it will always consistently either not work, or always work in that specific workflow.

![flow_example_equivalency](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/flow_example_equivalency.png?raw=true)

Here is a conditional side branch that upscales the image. If upscale is turned off, `Flow Continue` will choose input _2_, and the entire upscale branch is not executed, saving resources.

![conditional_branch](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/conditional_branch.png?raw=true)

## Caching

`Cache Shield` is a caching node that hijacks ComfyUI's existing caching mechanism. Normally, if an upstream node has changed, all downstream nodes from it are also recalculated, even if their inputs would remain the same. It can be a waste of resources to re-execute nodes whose inputs don't change, as it would return the same output. `Cache Shield` will act as if it was "cached", if its input remains the same. All downstream nodes will respect this and also not execute, unless they have other "dirty" inputs.

Here, the positive and negative prompts are used in the same node, causing both clip text encodes to recalculate. However, using the `Cache Shield` prevents the negative CLIP from executing, since the negative prompt did not change (marked red).

Note: `Cache Shield` mainly supports primitives [boolean, string, int, float, None] and list/tuple of those, but will try to hash other objects it sees if the input is not a primitive. No guarantees.

![cache_shield](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/cache_shield.png?raw=true)

You can use the `Manual Cache` node to force a cached state on a node. Making use of this will require a more complex combination of nodes, unfortunately, but it can achieve an interesting effect. Once again it would have required significantly more changes to implement it in only one node.

Here, the manual cache is used to generate different variations of the hires fix image. You can first generate an image normally, then lock the lowres image in-place, and keep generating new hires images using different prompts. Due to the block/cache combination, the lowres image does not change even if you change the prompt connected to it. This way you don't need to use a different prompt box if you want to experiment in the hires fix part of the workflow.

Two equivalent workflows:

![value_reuse](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/value_reuse.png?raw=true)
![manual_cache2](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/manual_cache2.png?raw=true)

## More

With the [subnodes](https://github.com/vivax3794/ComfyUI-Sub-Nodes) extension and this repo, you can make recursive subgraphs.

![recursion](https://github.com/SirVeggie/comfyui-sv-nodes/blob/master/flow_examples/recursion.png?raw=true)