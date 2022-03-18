# Setting things up 
Start by following the install instructions given in the repo readme.

You can also use the [behavior_tree environment config](https://ids-git.fzi.de/core/robot_folders_environments/-/blob/master/behavior_tree/behavior_tree.yaml) or the [capabilities environment config](https://ids-git.fzi.de/core/robot_folders_environments/-/blob/master/behavior_tree/capabilities.yaml) to play with [bt_capabilities](https://ids-git.fzi.de/ros/bt_capabilities). There is also a [legacy simulation config](https://ids-git.fzi.de/core/robot_folders_environments/-/blob/master/behavior_tree/behavior_tree_simul_legacy.yaml) that checks out the kobuki and simple robot simulator as well - however it uses a legacy branch of ros_bt_py that is not actively developed anymore.

# Getting things started
To Quote NBs Thesis:
> To start using the editor, three requirements must be met: First, a tree_node must be
> running. Second, a web server hosting the JavaScript, CSS and HTML files for the editor
> must be running. And third, a rosbridge_server node must be running so the two can
> communicate.

You can start all of this by running
```bash
$ roslaunch ros_bt_py ros_bt_py.launch
```
Then you can open a browser and go to http://localhost:8085/ros_bt_py/editor.html to open the BT Editor which should look like this:

![Screenshot_from_2020-06-26_15-42-03](uploads/a0ae22f8447de531113a40038a4037e8/Screenshot_from_2020-06-26_15-42-03.png)

Its interface consists of four major parts:
**On top**, a menu bar contains (from left to right) 
* an indicator to show that the editor is connected to a behavior tree instance
* a dropdown menu to select which ROS namespace to monitor (you can run multiple behavior trees in different namespaces)
* A refresh button
* A special config button to change the address of the rosbridge server
* Options to enable debug mode and publishing of subtree data
* Buttons to control the execution of the currently loaded BT.
* Buttons to load a BT from, or save it to, a ROS package.
* Buttons to upload a BT YAML to the editor or download the YAML of the currently loaded BT

**On the left side** of the window (from top to bottom):
* The package loader to load additional Node Classes for use
  * To load a new package enter the qualified path of the Python module that contains them and clicking the Load Package button 
* A search window to restrict the list of available nodes. The search is applied to the node name and package name
* A list of available Node classes along with the Python module they are defined in, their maximum number of children. Left-clicking on a Node class selects it for insertion into the BT. 
 * By expanding the list, their Options, Inputs and Outputs are shown
 * By hovering over the question mark their descriptions can be seen

**On the right**:
The editor canvas shows the currently loaded BT. Note that the editor
always shows the state of a tree_node – there is no buffering of editing actions.

**Below the editor canvas**:
There are two spaces that display data on the currently selected
Node and Data Wiring.

Well done! The Editor is running. Continue by [creating your first behavior tree](../Behavior-Tree-Tutorial-1.2-Creating-your-first-behavior-tree)
