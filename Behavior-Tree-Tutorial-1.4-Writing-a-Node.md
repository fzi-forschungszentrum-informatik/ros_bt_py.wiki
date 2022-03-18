In this tutorial you will learn how to write your own specialized behavior tree nodes and how to integrate them into your environment.

## The *Node* class ##
This is the base class for Behavior Tree nodes. It handles the general BT Behavior. Each node has a set of inputs, outputs and options. These are the data edges that go in, come out ad the parameters that can be set.  The `tick()` method is called on every *tick*. The *tick* is the fundamental organizational method of the behavior tree. Each cycle a *tick* is sent down the tree from the root node. The tree is then traversed based on the control flow. A node in the BT can either be a pure "node" be of one of the subclasses: *Leaf*, *Decorator* and *FlowControl*.

Any node that subclasses *Node* or one of the *_Leaf_*, *_Decorator_* and *_FlowControl_* subclasses must implement the following methods:
* The *define_bt_node* decorator
* _do_setup(self)
* _do_tick(self):
* _do_shutdown(self):
* _do_reset(self):
* _do_untick(self):

Optionally you _should_ provide a way to calculate a utility cost for the operation the node performs by implementing
* _do_calculate_utility(self):

## Create your first stump ##
**NOTE!**: Please also refer to the in package documentation that is basically telling you how to do this. This is just the "please tell me everything walkthrough"

Move to your previously created tutorial folder and create a new node within the nodes folder. It can be named however you like:

```BASH
$ roscd tutorial_behaviors
$ nano src/tutorial_behaviors/nodes/my_node.py
```
replace nano with editor of your choice obviously.

Now we need to provide the basic structure. For this you can copy this basic layout:

```python
import rospy

# Import the ROS message class under a different name
# to avoid confusion. We need it for the node state names.
from ros_bt_py_msgs.msg import Node as NodeMsg

# We need these to define a Node.
from ros_bt_py.node import Node, define_bt_node
from ros_bt_py.node_config import NodeConfig, OptionRef

@define_bt_node(NodeConfig(
    options={},
    inputs={},
    outputs={},
    max_children=None))
class MyAwesomeNode(Node):
    """This Node makes everything so much easier!"""
    def _do_setup(self):
        pass

    def _do_tick(self):
        return NodeMsg.FAILED

    def _do_shutdown(self):
        pass

    def _do_reset(self):
        return NodeMsg.IDLE

    def _do_untick(self):
        return NodeMsg.IDLE

    # Uncomment this if your node provides a utility calculation
    #
    # def _do_calculate_utility(self):
    #     pass
```

## Load your node ##

While your node does literally nothing you can now go ahead and use it in a behavior tree with the editor.
- Start the editor as described in the first tutorial
- Search for "MyAwesomeNode" you should get no result
![importing_nodes_1](uploads/ff9031ca81bc530c13bc057bec7a7db4/importing_nodes_1.png)
- Now extend the "Package Loader" tab if it is not already
- Insert the name of your node, in my case "tutorial_behaviors.nodes.georgs_node" if you used the code above the name should be "tutorial_behaviors.nodes.my_node" and press "Load package"
- You should now find the node if you search for "Awesome
- You can use it in the tree and tick it but it will not do anything
![importing_nodes_2](uploads/a98a3d5b2747a98299933d779657fa8c/importing_nodes_2.png)

## Using multiple Nodes ##

As the package loader is referring to your file name, you can of course put multiple nodes in a single file. This is useful if you have a complete group of nodes that are either similar or act together. For example, you might want to have a number of calculation node for basic arithmetic operations. These could all be grouped in a single file like arithmetics.py.

Currently there is no option to load ALL files of a package. This might change in the future

## The NodeConfig ##

The node config which is set in the decorator defines the names and types of Options (the parameters of the node), Inputs and Outputs (the data edges), the maximum amount of children and other parameters such as tags to search for.

For Parameters, the name must be unique within the Parameters of the same kind within a Node instance. That is, it is allowed (but not encouraged) for a Node instance to have both an Input and an Output with the name _value_, but not for two Outputs to share the name _out_.

There are two options to define the Type and parameters of Nodes. The first is to simply specify them, the second is to use optionRefs which we will look at in the next section.

Let’s say we want to create a Node that has at most four children, and you decide which one to tick using an Input: 
```python
@define_bt_node(NodeConfig(
    options={},
    inputs={'run_child_index': int},
    outputs={},
    max_children=4))
class MyAwesomeNode(Node):
```
If we didn’t want to limit the number of children, we’d leave max_children at None. To tell the decorator your node cannot have any children, set max_children=0.

Also nite that the Name used for the class 

## Implement the _do_ methods ##

After the definition we now need to tell the node what it is supposed to actually DO. Each Node can perform Various actions:

- setup()<br>
Prepare the Node to be ticked for the first time.
This is called after all the Input, Output and Option values have been registered
(and in the case of Options, populated), so they can be used during setup.
Following this, the instance’s state will be idle.
- tick()<br>
This method is called on every tick (ticks usually happen at a frequency between
10 Hz and 20 Hz). This method **should not block**, and return the state of the Node
after ticking, which can be any of the state constants from ros_bt_py_msgs/Node.
- untick()<br>
Calling this method signals to a Node that it should stop any background tasks.
That is, a tick has passed and did not reach this Node. The Node’s state should be
idle or paused after calling this.
- reset()<br>
This is used to reset a Node completely.
Whereas untick() only pauses execution, ready to be resumed, reset() should return
the instance to the same state it was in right after calling setup(). However, just as
with untick(), background tasks must be stopped.
The state of the instance after resetting it should be idle.
-shutdown()<br>
This is called before deleting a Node, giving it a chance to clean up any resources it
might be holding before getting deleted.
The state after shutting down is always shutdown.

Now, the purpose of the setup() Action should be clear: Taking inspiration from py_trees,
the creation of a Node instance and the act of acquiring the resources needed to actually run
it are decoupled. This provides several advantages, like allowing a Node to be instantiated
on a computer other than the on-board system of the target robot, and ensuring that no
unexpected side effects are triggered simply by instantiating a Node. In a similar vein, the
shutdown() Action ensures that a Node has released all of its resources, allowing it to be
deleted, replaced or moved to another place in the BT.
Because the initialization is done in the setup() Action, a custom Node class will usually
not need to define its own constructor. Since it is easy to forget calling the superclass
constructor, which in the case of the Node class does the critical work of registering Inputs,
Outputs and Options, having users regularly override it would be a source of many, possibly
hard to trace, errors.
In fact, in the great majority of cases, custom Node classes should not override any existing
functionality. Instead, the Action methods listed above internally call other methods. These
internal methods are prefixed with the characters _do_, i.e. _do_setup. They are defined in
the Node class to raise a NotImplementedException, and the @define_bt_node decorator will
log a warning and not register the class as an available BT Node if any of them are not
overridden.

Transferring this to our example: As we are creating a flow control node, we want to manage the status of our children by setting them up, shutting them down. The Input is used to define which of the childen to Tick:

```python
import rospy

# Import the ROS message class under a different name
# to avoid confusion. We need it for the node state names.
from ros_bt_py_msgs.msg import Node as NodeMsg

# We need these to define a Node.
from ros_bt_py.node import Node, define_bt_node
from ros_bt_py.node_config import NodeConfig, OptionRef

@define_bt_node(NodeConfig(
    options={},
    inputs={'run_child_index': int},
    outputs={},
    max_children=4))
class ChildSelector(Node):
    """This Node makes everything so much easier!"""
    def _do_setup(self):
        for child in self.children:
            child.setup()

    def _do_tick(self):
        return self.children[self.inputs['run_child_index']].tick()

    def _do_shutdown(self):
        for child in self.children:
            child.shutdown()

    def _do_reset(self):
        for child in self.children:
            child.reset()
        return NodeMsg.IDLE

    def _do_untick(self):
        for child in self.children:
            child.untick()
        return NodeMsg.IDLE

    # Uncomment this if your node provides a utility calculation
    #
    # def _do_calculate_utility(self):
    #     pass
```


## Using your own node ##

- Create a file with the code above and a proper Class name
- Load the node as described above
- Build upon the last example of hello world with the random selection but without the fallback node to randomly print one of four messages
- Here is what the final result should look like:
![ChildSelector](uploads/10a8d98e4a675efb24ce2bf0ca3c9239/ChildSelector.png)
- You can also find the tree in the example trees as 04_string_selector
- Please note that the tree assumed the presence of a tutorial package with the child selector node at  "tutorial_behaviors.nodes.ChildSelector"

## Loading the Node automatically
You can use the [launch file](Behavior-Tree-Tutorial-2.3-Parameterizing-the-ros_bt_py-launchfile) to load nodes automatically during startup

## Use ROS ##
Now that you have nodes in packages and a whole tree, you will want to start [writing a Tree that uses ROS](Behavior-Tree-Tutorial-1.5-Writing-a-Tree-that-uses-ROS)