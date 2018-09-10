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
A Controller is implemented as a (lexicon)[http://ksp-kos.github.io/KOS_DOC/structures/collections/lexicon.html] with a variety of predefined attributes, functions, and fields.