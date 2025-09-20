from machine import Pin
from time import sleep
irs=Pin(1,Pin.IN)
buzzer=Pin(2,Pin.OUT)
while True:
    a=irs.value()
    print(a)
    if a==0:
        buzzer.value(1)
    else:
        buzzer.value(0)
        
