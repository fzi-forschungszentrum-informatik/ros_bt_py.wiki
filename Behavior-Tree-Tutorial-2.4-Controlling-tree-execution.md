You can control tree execution [via the GUI](/Behavior-Tree-Tutorial-1-Setup-and-Overview#setting-things-up), but you can also use the underlying service calls - [directly](#service-calls) or [indirectly via launch file arguments](#launchfile-arguments-and-parameters).

## Service calls ##
To load a tree from a file you can use the `load_tree_from_path` service:
```bash
rosservice call \
/tree_node/load_tree_from_path \
"{path: 'package://ros_bt_py/test/testdata/trees/with_name.yaml', permissive: false}"
```

You can now control this tree via the `control_tree_execution` service:
```bash
rosservice call \
/tree_node/control_tree_execution \
"{command: 0, tick_frequency_hz: 0}"
```

`command` can be any of the following values:
```yaml
uint8 DO_NOTHING = 0
uint8 TICK_ONCE = 1
uint8 TICK_PERIODICALLY = 2
uint8 TICK_UNTIL_RESULT = 3
uint8 STOP = 4
uint8 RESET = 5
uint8 SHUTDOWN = 6
uint8 SETUP_AND_SHUTDOWN = 7
```


## Launchfile arguments and parameters ##
The [`ros_bt_py.launch` launchfile can be parameterized](Behavior-Tree-Tutorial-2.3-Parameterizing-the-ros_bt_py-launchfile) to load a default tree at startup.
This can be accomplished by setting the following arguments:
```xml
<arg name="load_default_tree" value="true" />
<arg name="default_tree_path" value="package://your_package_name/and/path/to/a/tree.yaml" />
<arg name="default_tree_tick_frequency_hz" value="1" /> <!-- any frequency you like -->

<!-- available commands are:
    DO_NOTHING = 0
    TICK_ONCE = 1
    TICK_PERIODICALLY = 2
    TICK_UNTIL_RESULT = 3
  -->
<arg name="default_tree_control_command" value="0" />
```

Take not of the `default_tree_control_command` argument, here you can control if the tree should only be loaded (`DO_NOTHING`) or ticked in some way.