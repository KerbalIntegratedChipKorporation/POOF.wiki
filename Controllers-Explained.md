For a seasoned programmer, a **Controller** can generally be thought of as an object, or more accurately, a pseudo-object. A pseudo-object, in this case, is an object that contains all of its own state variables, but from a programmer's standpoint, does not contain its own code. At the moment, controllers do not support inheritance.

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

A Controller is implemented as a [lexicon](http://ksp-kos.github.io/KOS_DOC/structures/collections/lexicon.html) with a variety of predefined attributes, functions, and fields. When a lexicon is empty, POOF considers it to be `NULL`. Null controllers are, by default, marked for removal from their host executive program.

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