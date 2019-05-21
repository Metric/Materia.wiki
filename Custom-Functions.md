*These features are not available on git yet.

A custom function is a function graph that can be called from any other function graph.

To create a custom function, make sure you are viewing the root graph. Select Edit-> Graph Settings. On the right parameters bar you will see a section called Custom Functions. Below it there is an add button. Click the add button to add a custom function to the graph. If you do not see an add button, then you are not on the root graph. Make sure the bread crumbs in the graph window only contains: Root. 

Function Naming Rules:
* The function name must start with a letter from a-z
* You can have spaces, as these will automatically be taken out
* You cannot have dashes - as that is not permitted in shader code
* You can have underscores _
* You can have numbers but only after an initial a-z character or underscore

The size variable will always be 0 in a custom function, since it is not attached to a node. To have a size, you will need to pass one in as an input from a node parameter function or a pixel processor node function.

Arguments (aka Inputs)
-------------
To have inputs in your function graph, simply drag and drop the Argument Node into your custom function graph. Give the argument node an input name and select an input type. The inputs will be listed on the node in the order they are dropped into the custom function graph.

Accessing an argument is done through a Get Float etc. Just give the name of the argument for the variable name to retrieve.

Argument Input Naming Rules:
* Must start with an letter a-z
* You can have numbers but only after an a-z letter or underscore.
* You cannot have dashes -
* You can have underscores _
* You cannot have spaces

Calling a Custom Function
-----------------------
To call a custom function in a function graph, just drag and drop a Call Function Node. Then select which function you would like to call. The inputs and output will be updated accordingly.

Examples
---------
To see a working example of all of the above + a for loop. Please open the Perlin Noise.mtg from the examples folder, or from the Patterns folder in the shelf.