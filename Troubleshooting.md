# ROS Code Error Code Explanations:
### View The Explanations For All Error Codes Given By ROS Code.
___
### Error Code: 0001
Causing Functions: throwerror(errortext) \
What Happened: An error was forced by the user. \
How To Fix: Nothing. This error code (0001) must be provided so people know it was a custom-defined error
___
### Error Code: 0002
Causing Functions: equation(operation, firstnum, secondnum, argument) \
What Happened: Either the first number (firstnum) or the second number (secondnum) is not a number. \
How To Fix: Ensure you are providing an actual number to the firstnum and secondnum variables
___
### Error Code: 0003
Causing Functions: equation(operation, firstnum, secondnum, argument) \
What Happened: The operation (operation) that you specified does not exist. \
How To Fix: Ensure you use *plus*, *minus*, *multiply* or *divide* in the operation variable
___
### Error Code: 0004
Causing Functions: equation(operation, firstnum, secondnum, argument) \
What Happened: You entered an invalid output method. \
How To Fix: Ensure you use *write*, *print* or *return* in the argument variable
___
### Error Code: 0005
Causing Functions: debugstate(State) \
What Happened: You entered an invalid debug state. \
How To Fix: Ensure you use *Enable* or *Disable* in the state variable
___
### Error Code: 0006
Causing Functions: debug_varglobal() or debug_supresswarnings() \
What Happened: You tried to use a debug command when debug mode was disabled \
How To Fix: Enable debug mode by typing *ros.debugstate('Enable')*