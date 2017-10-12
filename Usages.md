# Examples Of User Commands
### Examples Of User Commands And How To Use Them
___
## message_print(text)
### ros.message_print('Hello World') or ros.message_print(answer)
___
## equation(operation, firstnum, secondnum, argument)
### Example: ros.equation(plus, 1, 3, print)
## Note:
### Possible Values For "operation:"
- plus: +
- minus: −
- multiply: ×
- divide: ÷
### Possible Values For "argument"
- print: Print The Answer
- return: Return The Answer
- write: Write The Answer To ros_stored
___
## throwerror(errortext)
### Example: ros.throwerror('An Error Has Ocurred')
___
## store(value)
### Example: ros.store('Hello World')
___
## delay(Seconds)
### Example: ros.delay(10)
___
## wait_enter()
___
## isdecimal(Value)
### Check If A Number Is A Decimal
### Example: ros.isdecimal(hello) | Output = False
### Example: ros.isdecimal(10.5) | Output = True
___
## isinteger(Value)
### Example: ros.isdecimal(hello) | Output = False
### Example: ros.isdecimal(10) | Output = True
___
## isnumber(Value)
### Check If A Value Is Convertable To A Number (Decimal And Integer)
### Example: ros.isdecimal(hello) | Output = False
### Example: ros.isdecimal(10.5) | Output = True
### Example: ros.isdecimal(10) | Output = True