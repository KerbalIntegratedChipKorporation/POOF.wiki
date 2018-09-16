For a seasoned programmer, a **Controller** can generally be thought of as an object, or more accurately, a pseudo-object. A pseudo-object, in this case, is an object that contains all of its own state variables, but from a programmer's standpoint, does not contain its own code. At the moment, controllers do not support inheritance.

The `loop` function of a controller is executed repeatedly by an `exec` controller, or an executive program. `exec` is a special controller that hosts other controllers, and handles all of the necessary controller operations, including garbage collection.

# Controller Template

The controller template is available in [usercode/ctrl.ks](../../blob/master/usercode/ctrl.ks). Copy and paste the content of the template into a new controller file. This file contains the controller code. All controller functions should use the controller name followed by underscore followed by the function name. As the controller template uses "CTRL" as its name, you can use your text editor (I use Notepad++) to replace "CTRL" with the name of your controller.

```
// ctrl.ks

Include("controller").

function CTRL_New
{
	// Add parameters here
	// parameter x.
	
	local this is NewController("CTRL", CTRL_setup@, CTRL_loop@, CTRL_Err@, CTRL_GetData@).
	
	// Add arguments to the controller
	// this:add("x", x).
	
	// Add state variables to the controller
	// this:add("bar", 0).
	
	// Add optional user functions to the controller
	// this:add("foo" foo@).
	
	return this.
}

// The setup function is called when the controller is added
// to the executive program, or when the controller has been
// started. This may also be called by the parent, if it is
// not attached to an executive program.
function CTRL_setup
{
	// DO NOT ADD ADDITIONAL PARAMETERS!
	parameter this.
	
	// Do your setup here
	
	return 0.
}

// The loop function is called when the controller's parent
// is going through its loop process and the controller is enabled.
function CTRL_loop
{
	// DO NOT ADD ADDITIONAL PARAMETERS!
	parameter this.
	
	// Do your control loop here
	
	return 0.
}

// This function is called when the controller raises an error 
// and it is caught by the executive program
function CTRL_Err
{
	// DO NOT ADD ADDITIONAL PARAMETERS!
	parameter this.
	parameter errorCode.
	parameter caller.
	
	// Do your error handling here
	
	return 0.
}

// This function is intended to return telemetry data.
function CTRL_GetData
{
	parameter this.
	
	local data is lexicon().
	
	// Add your data points here
	// data:add("key", value).
	
	return data.
}
```
# Under The Hood

_**From here on out, a generic controller of any name will be referred to as `CTRL`, and any members within it will be referenced accordingly. In your head, you can replace "CTRL" with whatever the name of your controller is.**_

A Controller is implemented as a [lexicon](http://ksp-kos.github.io/KOS_DOC/structures/collections/lexicon.html) with a variety of predefined attributes, functions, and fields. When a lexicon is empty, POOF considers it to be a `NULL` controller. Null controllers are, by default, marked for removal from their host executive program.

When a new controller is created using `CTRL_New()`, it calls the `NewController()` function in [core/controller.ks](../../blob/master/core/controller.ks). This function builds a basic controller lexicon and returns it, allowing the controller's function to add additional fields and functions to it.

## Controller Members

### Fields
There are a few fields that automatically come with a controller, and another that gets added when the controller is added to an executive program:

| Name    | Type       | Description                                                                                                                                  |
|---------|------------|----------------------------------------------------------------------------------------------------------------------------------------------|
| enabled | boolean    | Determines whether the controller is enabled. If the controller is enabled, the executive program will always execute the controller's loop. |
| type    | string     | The type name of the controller.                                                                                                             |
| exec    | controller | The controller's host executive program. This is added by `exec` during the `StartController()` call.                                        |

### Functions
All controller functions with the exception of `CTRL_New()` require that the first parameter be `this`, which expects a lexicon (i.e. a controller of the type CTRL) that it will operate on. The following functions are public functions that are available on all controllers.

| Controller | Parameters | Return Type | Description |
|------------|------------------------------------------------|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| setup | CTRL this | scalar | Called when the controller is added to an exec via `StartController()`. Initial setup for operating the controller is done here. Returns an integer indicating the error code. `0` is no error. |
| loop | CTRL this | scalar | Called by exec on each loop cycle if the controller is enabled. Do your controller processes here. Returns an integer indicating the error code. `0` is no error. |
| err | CTRL this, scalar errorCode, controller caller | scalar | Called when a controller raises an error. Returns an integer indicating the error code. `0` is no error. |
| getdata | CTRL this | lexicon | Called by `telemetry` when gathering data to transmit. Any telemetry data you want to send should be arranged here. If you return an empty lexicon, that is fine. |
| call | CTRL this, string funcName. | scalar | Allows a safe way to call controller functions. If an error occurs in that function, `err` will be called. Returns an integer indicating the error code specific to the call function. `0` is no error, `2` indicates that the function does not exist, and `3` indicates that `funcName` is not actually a function. |

## The Controller Object Lifecycle

Before you can create a controller object, you must import the core components and include `exec`.
```
// Import the poof loader and run it. We're renaming it in the process.
copypath("0:/poof/bin/poof.ksm", "1:/stdlib_ldr.ksm").
runpathonce("1:/stdlib_ldr.ksm").

// Import the core namespace.
stdlib_GetLibrary("core").

// Include the executive program.
Include("exec").
```
From here, you can create an `exec` object that will run your controller.

```
// Create exec
local exec is Exec_New().
```

`exec` is a controller like any other. However, you will use exec to control the execution of your other controllers.

From here, you can create your controller object and add it to exec. This is where things get interesting.

```
// Create controller
local ctrl is CTRL_New().

// Add to exec
// Remember, controllers like exec are lexicons. To call a function inside it, 
// you have to reference its key in square brackets.
// StartController() takes the exec in question, the name of the controller, and the controller.
exec["StartController"](exec, "ctrl", ctrl).
```
When you call `CTRL_New()`, the controller calls NewController(), which creates a lexicon with the core functions and fields. When you call `StartController()`, `exec` adds the controller to its internal controller list, then adds itself to the controller as a field. Then, `exec` enables the controller for execution and calls the controller's `setup()` routine.

Now you have to create the core loop.

```
// Core loop
until false
{
    exec["loop"](exec).
}
```

During each call of `exec["loop"]()`, the controllers inside get their own `loop()` functions called. The only time this does not happen is if A. the controller is disabled, or B. the controller is null. In the latter case, the controller is removed from the `exec` by the garbage collector.