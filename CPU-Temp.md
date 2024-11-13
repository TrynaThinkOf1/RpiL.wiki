# How to use CPU Temperature.

the class accepts no args:   

***

Here is a quick example:  
```Python
from RpiL import CPU, pin #import the 'CPU' and 'LED' classes from RpiL library

led1 = LED(19) #set up a new LED
cpu = CPU.CPU()

if cpu.temperature('F') > 95 and cpu.temperature('F') < 120: # cpu.temperature() accepts one arg, measure mode: 'C'-celsius (default), 'F'-Fahrenheit, 'K'-Kelvin
    led1.on() # if the temp of the cpu exceeds 95º Fahrenheit, turn the LED on
elif cpu.temperature('F') > 120:
    led.blink(10) # if the temp of the cpu exceeds 120º Fahrenheit, blink the LED for 10 seconds
else:
    led1.off()
        
```

That example would set up an LED in GPIO #19, and set up a CPU internal device. Then it will check if the temperature of the CPU is greater than 95º Fahrenheit, but less than 120º Fahrenheit; if it is, it will turn the LED on. Then it will check if the temperature of the CPU is greater than 120º Fahrenheit; if it is, it will make the LED blink for 10 seconds. 
