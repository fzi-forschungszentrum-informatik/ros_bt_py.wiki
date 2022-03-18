Now you know how to write a basic Node. But as you have seen there are nodes like the constant node that can change the types of their Parameters (Options, Inputs and Outputs are collectively called Parameters). The ROS BT Library uses only strongly typed parameters. 

For understandig this, it is helpful to take a look at the formal definition:
![Parameters_1](uploads/a46973d391e2eea3717a2c2db4e99887/Parameters_1.png)

The Type t of a Parameter can be either a set from T that contains the legal values for
the Parameter to take (like N or the set of all valid Python str objects), or a Reference to
an Option, written _optionRef(pref)_.
In the latter case, pref is required to have the form _(n, option, **T**)_, where **T** is, again, the set of all the sets that can be used as values for the Type t. In particular, as **T** only contains sets, it does not include References, so cyclic References are not possible.

So a paramter can either be defined with a given Type (as we did in the previous example) or by providing a reference to an option. Thee parameter value is defined in the referenced parameter type:

![Parameters_2](uploads/b7fe32aac30f3d0a37b8d055d4c404b4/Parameters_2.png)

The Values of Options are static, so their initial Values are their only Values and are
defined separately. In practice, Option Values are supplied as a dictionary to the constructor
of a Node. 
Static, in this case, does not mean that it can not be changed in the overall behavior Tree, but not during runtime. So while the "constant" Node can be paramterized with various constants during construction of the tree in the editor, it will not change this value during runtime. 


## Defining OptionRefs in the NodeConfig ##

Lets look at an example:

```Python
@define_bt_node(NodeConfig(
    options ={ ' passthrough_type ': type },
    inputs ={ ' in ': OptionRef ( ' passthrough_type ')} ,
    outputs ={ ' out ': OptionRef ( ' passthrough_type ')} ,
    max_children =0))
class PassthroughNode ( Leaf ):
””” Pass through a piece of data
Useful for testing , and to mark the inputs of
a BT that is meant to be loaded as a subtree .
”””
# implementation ...
```
The passthrough node defines option "passthrough_type" which is set by the user while instantiating the node. Its inputs ("in") and outputs ("out") respectively are defined as _OptionRef('passthrough_type')_ which will be resolved to the given type at runtime. Here is what this looks like:

![OptionRefExample](uploads/c94ec354a7f857bb832e897906278185/OptionRefExample.png)

Note that you need to update the node and then reload the paramter view by closing and opening it aggain for the changes to show. By default the Passthrough Node initializes to int. Change this to string by enterig "str" as type and then select "update node"
