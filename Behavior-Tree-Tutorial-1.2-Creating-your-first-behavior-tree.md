# Creating your first behavior tree
1.  Make sure the Tree is not running <br>
To compose a BT, the tree_node must not currently be running the BT. It is easiest to ensure this by clicking the Shutdown button on the top.

1. Add a control flow node  <br>
To start building the BT, you will have to add nodes from the Node list on the left. It is common to start by adding a Sequence or Fallback Node as the root of the BT. 
   - Type sequence into the search box and click the "Sequence" node.
   - Customize the Node’s name, parent (empty in case of the root Node) and any Options. Set the name to "HelloSequeunce"
   - Add it to the BT by clicking the Add to Tree button
![Screenshot_from_2020-06-26_16-43-49](uploads/811dc0cd0618868678c02bf14900badf/Screenshot_from_2020-06-26_16-43-49.png)

1. Add a leaf node to the tree <br>
Now let us add leaf nodes that actually do anything.
   - Type "const" into the search box
   - Drag "Constant" from the node list and drag it below the "HelloSequence"
![Screenshot_from_2020-06-26_16-48-29](uploads/ffebab10208a5d1853825470d8f7cfd2/Screenshot_from_2020-06-26_16-48-29.png)

1. Modify the Constant node
   - Click on the constant node in on the canvas
   - Change the Name to Constant 1 
   - change the constant_type to "str" (this will automatically be expanded to "__builtin__.str"
   - change the constant_value to "hello"
![Screenshot_from_2020-06-26_16-51-14](uploads/7dd608a37464af2ddc89e5cc4489fb50/Screenshot_from_2020-06-26_16-51-14.png)
   - Press update node to commit the changes
   - The canvas and properties will be updated
![Screenshot_from_2020-06-26_16-51-25](uploads/5b6eb00df0faae916204f8ea093ae135/Screenshot_from_2020-06-26_16-51-25.png)


1. Add a secod constant and a processing step
   - Add another constant node by dragging it to the right of the first one
   - Change its type and name, and set the value to "World"
   - Search for "Concat" in the box and select "StringConcatenation" by dragging it to the right of the constants

1. If drawing of the Data Graph is enabled, small squares on the left and right sides of a
Node indicate Inputs and Outputs, respectively. The names and types of Inputs and Outputs are
displayed when hovering the mouse cursor over these squares
   - When hovering over the little dot on the constant you should see the output type
![Screenshot_from_2020-06-26_16-57-41](uploads/1571ba9af655ea793a8cc58b0912e3bb/Screenshot_from_2020-06-26_16-57-41.png)

1. Data Wirings are created by simply clicking and dragging from an Input to an Output of
the same type or vice versa. Compatible Inputs or Outputs are highlighted while dragging,
as shown in the picturere
   - Connect the Constanst to the processing node
![Screenshot_from_2020-06-26_17-00-09](uploads/33c2945fa0100ec77ff6a88fb2580def/Screenshot_from_2020-06-26_17-00-09.png)

1. Add a Logger node to output the string
   - add a "Log" node and place it right of the StringConcatenation node
   - Set the option logger_level to INFO
   - Connect the data wiring from the StringConcatenation to the Log
   - Finished tree:
![Screenshot_from_2020-06-26_17-06-14](uploads/b894bdb648f6804e0579edd1458c9c72/Screenshot_from_2020-06-26_17-06-14.png)

1. Run the Tree by pressing "Tick Periodically"
   - Open an RQT console by calling:
   - ```bash
     $ rqt_console
     ```
   - Run the tree by clicking on "Run until Result" (the Play button)
   - In this case, tick once or tick periodically also work
![Screenshot_from_2020-06-26_17-12-07](uploads/195d3f90129b9a31f7705a113e44af58/Screenshot_from_2020-06-26_17-12-07.png)
![Screenshot_from_2020-06-26_17-12-12](uploads/7e96c3d77bee65c746b29f467d302905/Screenshot_from_2020-06-26_17-12-12.png)


As soon as there is more than one Node in the BT, Nodes can be moved via drag &
drop. While dragging a Node, translucent drop targets appear at the positions it can be moved to.
The canvas can be scrolled freely, either by clicking and dragging on the background or by moving the cursor close to one of its corners while dragging a Node or Wiring. Test out what influence different positions might have of try to extend the tree

You can load the finished tree from the example folders: 02_hello_world.yaml

10. A tree with a fallback

Play a little bit with the available nodes. While the sequence is always executing from left to right until one of the node fails, the fallback can be used for alternatives. Try using the node "RandomInt", "Fallback" and  the ones you already know to create a hello world example that randomly changes the output.

You can load the finished tree form the example folders 03_hello_fallback.yaml

![fallback_example](uploads/d34227a469dac0ef2b1856395a05465d/fallback_example.png)

Well done! Now that you have created your first trees, lets see how to create your own nodes by first [creating a package](../Behavior-Tree-Tutorial-1.3-Create-a-Package-for-your-Behaviors)