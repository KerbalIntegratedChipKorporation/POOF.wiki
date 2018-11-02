# EXEC - The Executive Program
The executive program is a special controller that executes other controllers within a specific set of rules.

An EXEC controller should be initialized in the encapsulating program, such as your boot program.

## Fields
The executive program contains only a few fields which it uses internally to drive operations.

* `controllers` - A `lexicon` containing a list of controllers keyed by name.
* `controllerList` - A `list` of the names of controllers to be executed by EXEC.
* `currentController` - A number containing the index of the currently executing controller.

## Internal Functions

### exec_loop()
The `exec_loop` function is the most complicated function in the program. It is responsible for executing the encompassed controllers quickly and correctly.

#### Initialize currentController
First, the program sets the index of the current controller by incrementing `currentController`. If the value of `currentController` exceeds the maximum index, the value is reset to -1. This will change to 0 on the next loop. In this case, `exec_loop()` [returns 4](https://github.com/KerbalIntegratedChipKorporation/POOF/wiki/Error-Codes "Reached end of controller list").

> **CONSIDERATIONS:**  
> Controllers are added one at a time and their loops are executed in the order that they are placed into the EXEC program before looping around to the beginning. A future version of this software will allow higher-priority programs to be executed first with a priority queue, but for now, everyone gets equal treatment (not considering execution time) and if order matters, you should take that into account.

#### Get the current controller
The current controller name is grabbed from the `controllerList` by index. The controller is then grabbed from the `controllers` lexicon using that name. It is stored in the local variable, `ctrl`.

#### Take out the garbage
Before the program can continue, it needs to be determined whether or not the controller is flagged for garbage collection (GC). If it is flagged, the controller is removed from the list and not executed. In this case, the `currentController` index field is reset to -1 and the loop sequence starts again from the beginning on the next loop, and `exec_loop` [returns 5](https://github.com/KerbalIntegratedChipKorporation/POOF/wiki/Error-Codes "Encountered null controller and removed it (garbage collection)").

> **CONSIDERATIONS:**  
> To flag a controller for GC, you should set it to `null` (empty) by using `this:clear().` Since each controller is a lexicon, this will clear the lexicon of all children, rendering it inoperable as a controller. This is the functional equivalent of `null` within POOF.

#### Enabled?
The next step is to check whether the controller is enabled. Each controller has an `enabled` boolean field. If true, the controller's `ctrl_loop()` function executed and the `exec_loop` [returns 0](https://github.com/KerbalIntegratedChipKorporation/POOF/wiki/Error-Codes "Nominal"). Otherwise, the controller is ignored and `exec_loop` [returns 6](https://github.com/KerbalIntegratedChipKorporation/POOF/wiki/Error-Codes "Controller is disabled").

