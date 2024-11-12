How to use class pin to control a GPIO pin (on, off, toggle; value).

the class accepts two args:  
* Pin Number  
    * The Broadcom GPIO pin number  
* Pin Mode  
    * Input: 'IN', GPIO.IN  
    * Output: 'OUT', GPIO.OUT  


***
```Python
pin1 = pin(17, 'IN')
pin2 = pin(12, GPIO.IN)

pin3 = pin(5, 'OUT')
pin4 = pin(23, GPIO.OUT)
```
***

Here is a quick example:  
```Python
from RpiL import pin #import the 'pin' class from RpiL library
import time

pin1 = pin(24, 'IN') #set up a new pin

pin1.on()
