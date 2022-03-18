Hello and welcome to the world of tomorrow. Behavior trees are loved by everybody and solve many problems.

### Origin and Reason for the Library
This implementation of Behavior trees was primarily done by *Nils Berg* in his thesis *Distributed Execution of Behavior Trees using Heterogeneous Robot Teams*. It was then improved and heavily upgraded by *Kai-Uwe Hermann* with his thesis *On-Line task allocation in an ad-hoc network of complex robots* and with ongoing fixes and upgraded. These works and the capability concept are part of *Georg Heppner*s ongoing PhD Thesis *Capability based Cooperation of Heterogeneous Robot Teams*.

The Library was created to fulfill some requirements that other Libraries could not offer (at the time of creation). In particular the Library was created with the following goals in mind:
- Fully ROS compatible
- Mission control for Robots, meaning long runing processes
- Possiblity to distribute it among multiple robots to enable cooperation in robot Teams
- Extendible, understandable and typesafe implementation

It is meant as a high level control option similar to SMACH or FlexBE

### HOW TO USE
Behavior Trees are awesome and can make your life so much easier. Especially with this Library.
But how to use this BT Lib to do amazing things?  Follow the Tutorial in this Wiki to learn about the BTs potential:

#### Basics
1. [Setup and Overview](../Behavior-Tree-Tutorial-1.1-Setup-and-Overview#setting-things-up)
2. [Creating your first behavior tree](../Behavior-Tree-Tutorial-1.2-Creating-your-first-behavior-tree)
3. [Create a Package for your behaviors](../Behavior-Tree-Tutorial-1.3-Create-a-Package-for-your-Behaviors)
4. [Writing a Node](../Behavior-Tree-Tutorial-1.4-Writing-a-Node)
5. [Writing a Tree that uses ROS](../Behavior-Tree-Tutorial-1.5-Writing-a-Tree-that-uses-ROS)
6. [How not to create BTs and inheritance](../Behavior-Tree-Tutorial-1.6-How-not-to-create-BTs-and-inheritance)

### Advanced usage
1. [Using OptionRefs](../Behavior-Tree-Tutorial-2.1-Using-OptionRefs)
2. [OptionWirings](../Behavior-Tree-Tutorial-2.2-OptionWirings)
3. [Parameterizing the ros_bt_py launchfile](../Behavior-Tree-Tutorial-2.3-Parameterizing-the-ros_bt_py-launchfile)
4. [Controlling tree execution via service calls / launch file](../Behavior-Tree-Tutorial-2.4-Controlling-tree-execution)
5. [Migrations](../Behavior-Tree-Tutorial-2.4-Migrations)
6. [Subtrees](../Behavior-Tree-Tutorial-2.4-Migrations)


## Examples and best practices ##
Work in Progress. If you want to contribute: A set of common "Design Patterns" and best practices would be very Welcome


## Projects and extensions
The ros_bt_py library is used in various FZI Projects but also more and more external users.Please list possible forks, extensions or simply projects you want to make public here:

- [AuRorA](https://projekt-aurora.de/projekt/)
- [CyberProtect](https://www.cyberprotect-bw.de/)
- [intelliRISK](http://intellirisk-project.de/)
- FZI NavPi 
- [SHOP4CF](https://shop4cf.eu/)
- ... and hopefully YOUR next project ;)
