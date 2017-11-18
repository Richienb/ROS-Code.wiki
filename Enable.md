## Enable ROS Code In Python
To Enable ROS Code, Type The Following In Your Python Shell Or Code Editor (IDLE) At The Top Of The Code
___
### Normal Method:
- Type in the IDLE or Shell: `import ros`
- To execute a command, type `ros.[the_command]`
- Usage Example:

```python
ros.message_print('Hello World')
```
___
### Don't use the *ros* prefix:
- Type in the IDLE or Shell: `from ros import *`
- To execute a command, just type the command
- Usage Example:
```python
message_print('Hello World')
```
___
### Enable only a *specific* command:
- You can enable as many and any of the commands at once. Just repeat the step below
- Type in the IDLE or Shell: `from ros import [specific_command]`
- Usage Example:
```python
from ros import message_print
message_print('Hello World')
```
___
### Use a *different* command prefix other than *ros*
- Type in the IDLE or Shell: `import ros as [new_prefix]`
- Usage Example:
```python
import ros as tools
tools.message_print('Hello World')
```
___
### Enable only a specific command and *rename* it:
- Type in The IDLE or Shell: `from ros import [command] as [name]`
- Usage Example:
```python
from ros import message_print as message
message('Hello World')
```