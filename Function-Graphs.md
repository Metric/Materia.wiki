Function graphs have gone through quite a few changes.

In the latest revision, not available on git yet, function graph nodes now have execute pins. As well as being able to create custom functions that can be called in any other function graph.

What are Execute Pins?
-----------------------
The execute pins tell the function graph in what order the nodes should be executed. This not only helps build the shader more efficiently, but also allows for more complex features such as for loops and calls to other custom functions. Execute pins are the red pin on every node. 

The following nodes do not require execute pins:
* Get Variable
* Constants

Every other node requires an execute pin in order to establish flow. The numbers you see next to the execute pin graph line is the order it will execute in. You can have multiple connections going from the out pin, but you can only have one connection going to the in execute pin. The out execute pin is always on the right side of the node and the in execute pin is on the left side of the node.