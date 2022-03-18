So you know how to create a tree and nodes. You can reuse the node functionality and quickly build new trees. But what if you want to reuse a whole section of the tree? Then **Subtrees** are the way to go.

Support for using pre-defined Subtrees as part of a larger BT is essential to the idea of
modularity and reusability of components. Additionally, combining a number of BT nodes
into a black box can make a complex system easier to understand, similar to the zooming
concept of RAFCON.
The Subtree Node in ros_bt_py takes as an Option the path of a saved ros_bt_py_msgs/
Tree Message, which it loads when it is created and executes when it is ticked. Like the
ROS connections, the Subtree Node is implemented as a regular Node class using the same
interface any developer would use to create a new BT Node. Its implementation uses a
private instance of the TreeManager class to load a subtree from the provided path, which
can be either relative to a package or an absolute file system path. The format of the paths
follows the Uniform Resource Identifier (URI) format of filenames in ROS’ Unified Robot
Description Format (URDF) files: Paths starting with file:// are interpreted as regular
file system paths, while those starting with package://<package_name> are resolved to be
local to the directory of the ROS package <package_name>.
The Subtree Node is unusual in that it implements a custom __init__() method. This is
only necessary in very rare cases, and Subtrees are one of them. Since the Node loads the
actual Subtree at run time (reading its location from an Option value), it is not possible to
define its Inputs and Outputs using the @define_bt_node decorator. They are unknown at
that point.
Instead, the Subtree Node loads the Subtree in its __init__() method (and not in
_do_setup() , as one might expect) to ensure all of its Inputs and Outputs are properly
registered before any other Node can attempt to create any Wirings to or from them. By
default, only unconnected Inputs and Outputs of the Subtree are registered by the Subtree
constructor, but it is possible to list specific data keys in a Subtree’s ros_bt_py_msgs/Tree
Message to force them to be visible to the outside.
However, it is not possible to suppress Inputs and Outputs from being forwarded. This
is because a Node with unset Inputs will always have the State running, so not registering
unconnected inputs would condemn those Nodes to never reach any other state, and never
execute their actual tick behavior.

## Creating a Subtree ##
- A Subtree is created like any other tree
- Start with an empty tree
- add An operator node, a converter from fields to message and ta topic publisher to create a multiplication pipeline
![subtree_notworking_yet](uploads/2f11b040daf41063b3d67e16f14fed27/subtree_notworking_yet.png)
- Nice!
- But when we try to activate this tree we get an error that the inputs are not set. However, we want to set them later... we dont know the values at the moment
- To mitigate this there are the IO nodes, which act as specific IOs that can be defined
![subtree_with_io](uploads/2eea5875baca7aad0ea85cde9d9aa4c0/subtree_with_io.png)
- safe the tree , for example in your tutorial folder
- Then create a new Tree
- Add two Constants (floats) then add the subtree node
- insert the path to your previously created tree as either file:// or package:// uri:
![subtree_inserted](uploads/c9a2762ada18928202799edde753e750/subtree_inserted.png)
- nice!
- Notice the flag "Use IONodes"
-- If you subtree does not use the IO nodes you will need to uncheck this. By default only the unset inputs will then be available.
