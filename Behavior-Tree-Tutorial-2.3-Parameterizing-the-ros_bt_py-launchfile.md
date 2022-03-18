The `ros_bt_py.launch` launchfile can be parameterized in a few ways to enable easy integration in you behavior tree based project. One example is [the launchfile of the bt_capabilities project](https://ids-git.fzi.de/ros/bt_capabilities/-/blob/master/bt_capabilities/launch/bt_capabilities.launch).

The following contains a complete example of the available parameters. The only required parameter is `additional_node_modules`, which can be set to `""` if no custom node modules are added. When you [add custom node modules](Behavior-Tree-Tutorial-1.4-Writing-a-Node), please make sure that you do not forget the comma `,` at the end of the `additional_node_modules` list!
```xml
<launch>
  <include file="$(find ros_bt_py)/launch/ros_bt_py.launch">
  <!-- additional node_modules from other packages that are loaded into the editor
       this must be a list of modules, for example:
  
       <arg name="additional_node_modules" value="future_advanced_nodes.learning, future_advanced_nodes.doing," />
  -->
  <arg name="additional_node_modules" value="your_custom_nodes.very_advanced_node," />

  <arg name="load_default_tree" value="true" />
  <!-- loads the default tree in permissive mode which can mitigate some errors in the saved tree -->
  <arg name="load_default_tree_permissive" value="false" />
  <arg name="default_tree_path" value="package://ros_bt_py/etc/trees/examples/file_example.yaml" />
  <arg name="default_tree_tick_frequency_hz" value="1" />
  <!-- available commands are:
    DO_NOTHING = 0
    TICK_ONCE = 1
    TICK_PERIODICALLY = 2
    TICK_UNTIL_RESULT = 3
  -->
  <arg name="default_tree_control_command" value="0" />
  </include>
</launch>
```