# Regular Commands:

## message_print(text)
### Prints a message or variable
### Usage:
    ros.message_print('text')
### or
    ros.message_print(variable)
___
## add_print(firstnum,secondnum)
### Adds the 2 numbers provided and prints it.
### Usage:
    ros.add_print(firstnumber,secondnumber)
___
## subtract_print(firstnum,secondnum)
### Subtracts the 2 numbers provided and prints it.
### Usage:
    ros.add_print(firstnumber,secondnumber)
___
## multiply_print(firstnum,secondnum)
### Multiplys the 2 numbers provided and prints it
### Usage:
    ros.add_print(firstnumber,secondnumber)
___
## divide_print(firstnum,secondnum)
### Divides the 2 numbers provided and prints it
### Usage:
    ros.add_print(firstnumber,secondnumber)
___
## add_write(firstnum,secondnum)
### Adds the 2 numbers provided and writes them to the variable ros_output
### Usage:
    ros.add_write(firstnumber,secondnumber)
___
## subtract_write(firstnum,secondnum)
### Subtracts the 2 numbers provided and writes them to the variable ros_output
### Usage:
    ros.add_write(firstnumber,secondnumber)
___
## multiply_write(firstnum,secondnum)
### Multiplys the 2 numbers provided and writes them to the variable ros_output
### Usage:
    ros.add_write(firstnumber,secondnumber)
___
## divide_write(firstnum,secondnum)
### Divides the 2 numbers provided and writes them to the variable ros_output
### Usage:
    ros.add_write(firstnumber,secondnumber)
___
## error(text)
### Manually triggers an error at runtime
### Usage:
    ros.error('error')
___
## store(value)
### Stores the specified value in the variable ros_stored
### Usage:
    ros.store(value)
___
## wait_time(time)
### Pauses the shell when executed for the amount in seconds provided
### Usage:
    ros.wait_time(seconds)
___
## wait_enter(time)
### Pauses the shell when executed until the enter key has been pressed
### Usage:
    ros.wait_time(seconds)
___
___
# Debug Commands:
## debug_varglobal()
Makes the variables ros_output and ros_stored global
___
## debug_supresswarnings()
Ignore warnings upon execution