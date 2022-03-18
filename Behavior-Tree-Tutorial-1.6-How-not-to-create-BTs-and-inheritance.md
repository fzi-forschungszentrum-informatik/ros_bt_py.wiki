## How NOT to Write A Behavior Tree ##

So you see that using behavior Trees is quite simple and cool. You can reuse nodes that you have created and can reuse them easily. **BUT** there are some systematic shortcommings that you will run into. One of them is desperately trying to NOT touch the Code and instread building very large trees. It is of course nice to see that this is possible, but you will have to keep in mind that this will reduce the performance of a tree and also produce many problems.

Lets look at an example :<br>
- So you want to stay informed about what is happening during an action call and have seen tools to do that
1. You select the Action, give it the type Fibonacci and a constant input. 
1. Nice.
1. You can run  to create an endpoint the action can talk to (or run a fibonnacy test server yourself)
1. You have also just learned that you can log messages or publish topics and want to use that now.
1. So you take a look at the Outputs of the action node. These are the actions Goal, Feedback and Result type, no problem there are "MessageToField" converters. 
1. Okay but now you have integers .. you want to build a string ...
1. Lets use the "Convert" node to make them into strings!
1. Then use StringConcatenator to combine them
1. And finally a Log  to send this out
1. Phuuuuuh. That was exhausting... This is wat you "simple" tree looks like (08_overly_complicated_action.yaml).
<picture>
You can test it by running a simple actionserver in the command line:

```Bash
$ roslaunch ros_bt_py ros_leaves.test
```

- And then run the tree either with tickonce or another option
- This is a mess...
-- If you are not careful the inputs are not set before they are executed which will result in an error
-- You will only get one of the elements of the list...
-- What if you want to output the Feedback ? A Parallel node will only tick the output once...
-- There are many many nodes involved, increasing the complexity by a lot
-- ....
- So for a fairly simple issue of Outputting the results you used many nodes and are still not happy.
_Please note that currently the output of the action node is nod used but replaced by a constant as there seems to be a bug. See iusse https://ids-git.fzi.de/ros/ros_bt_py/-/issues/142 about this_

![overly_complicated_action](uploads/3c99df1d53f78a3c830289580ffb73fc/overly_complicated_action.png)

**What you should have done is writing a new node that actually performs the tasks for you**

## Using Inheritance to customize nodes ## 
The functionality you want to achieve is rather simple when done in code, so use that! 
- Start by creating a new node file. The proper place would be in you created package, but if it is a useful standard node you could also consider adding it in the package itself.
- A good way to start is always with the default template
- Give the node a proper name and Description

```Python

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
class ActionWithDebug(Node):
    """Connects to a ROS action and sends the supplied goal.

    Will always return RUNNING on the tick a new goal is sent, even if
    the server replies really quickly!

    On every tick, outputs['feedback'] and outputs['result'] (if
    available) are updated.

    On untick, reset or shutdown, the goal is cancelled and will be
    re-sent on the next tick.

    Additionally, this node outputs the Current Goal, Feedback and Result it is putting out as a formatted String"""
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
- Nice!
- But we dont want to re implement a node, we want to use the existing Action node!
- So change inherited type to "Action"
-- **Important** You will need to keep the NodeConfig present, but keep it empty! As your node will inherit all the interfaces, you would otherwise have them defined twice.
- Also, we don't really want to change the behavior, except for when ticked, so remove all the other functions
- Finally, we want to add an output to our node, which we will define as usuall in the NodeConfig
- Your result should look like this:

```Python
# Import the ROS message class under a different name
# to avoid confusion. We need it for the node state names.
from ros_bt_py_msgs.msg import Node as NodeMsg

# We need these to define a Node.
from ros_bt_py.node import Node, define_bt_node
from ros_bt_py.node_config import NodeConfig, OptionRef
# Node we want to inherit from
from ros_bt_py.nodes.action import Action

@define_bt_node(NodeConfig(
    version='0.9.0',
    options={},
    inputs={},
    outputs={
	'debugOutput' : str},
    max_children=0,
    optional_options=[]))
class ActionWithDebug(Action):
    """Connects to a ROS action and sends the supplied goal.

    Will always return RUNNING on the tick a new goal is sent, even if
    the server replies really quickly!

    On every tick, outputs['feedback'] and outputs['result'] (if
    available) are updated.

    On untick, reset or shutdown, the goal is cancelled and will be
    re-sent on the next tick.

    Additionally, this node outputs the Current Goal, Feedback and Result it is putting out as a formatted String
    """
	    
    def _do_tick(self):
        self.outputs['debugOutput'] = "Action at tick - Goal status: {goal} , Feedback: {feedback}, Result: {result}".format(goal=self.outputs['goal_status'] ,feedback=self.outputs['feedback'], result= self.outputs['result'])
        return = Action._do_tick(self)
```
- Nice!
- Now you have a node that will actually perform exactly the same as the action node but generate an output with the current goal values.
- The return value is important to the control flow of the tree!
- Your tree looks much nicer now:
![easier_action](uploads/a098c32ca8dd3f052eb0a8c908b9ee83/easier_action.png)

### Getting the Ticking right ###
- Unfortunately there are still problems.
- The first is the code itself. By setting the debugOutput before actually performing the tick call to the action, the result will most likely not be set when  running this tree.
- A way to fix this is to put the execution in the right order:

```Python
def _do_tick(self):
        returnvalue = Action._do_tick(self)
        self.outputs['debugOutput'] = "Action at tick - Goal status: {goal} , Feedback: {feedback}, Result: {result}".format(goal=self.outputs['goal_status'] ,feedback=self.outputs['feedback'], result= self.outputs['result'])
        return returnvalue
```
- This way you get the values in the action first and then propagate them.
- So you should get a lot of output in you logging right? .. Why is there only one message? And it might even miss the result?
- This is due to the Behavior Tree control flow!
- As the action will be in the state RUNNING while waiting for the result (by the way, you might want to increase the timeout for the action!) the sequence will not tick the nodes that come after, and therefore your output gets only ticked once the action has finished
- Uh... that's not cool.
- You can try to move the log output in front of the action call. In this way you will constantly call the logging function even if the action is not finished. This should give you the proper input.
![easier_action_reversed_Order](uploads/13c5a445883655472704a87e246c81fc/easier_action_reversed_Order.png)
- Nice! 
- Or is it?
- If you followed the tutorial step by step this should have worked. If not, you might have encountered the error that by calling Log first, the tree has to operate on an unset input. This will result in an error.
- You have two to three options now. 
-- The first is to not use the Log Node but instead modify your node to output what you want directly (which is a very clean option)
-- Or by using a Logging node that can handle uninitialized input
-- Finally you could think about parallelization, however, this would also lead to the uninitialized input problem.
