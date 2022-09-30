
Download the latest version of Circuitpython for the RPi Pico at [https://circuitpython.org/board/raspberry_pi_pico/](https://circuitpython.org/board/raspberry_pi_pico/)  

Download all of the Circuitpython libraries from [https://circuitpython.org/libraries](https://circuitpython.org/libraries)  

Download the Mu editor from [https://codewith.mu/](https://codewith.mu/)  

Open Mu is Circuitpython mode and try the following code:  

```py
import board
import time
import digitalio
import analogio
import neopixel
import pwmio
from adafruit_motor import servo
some_led = digitalio.DigitalInOut(board.GP15)
some_led.direction = digitalio.Direction.OUTPUT
some_button = digitalio.DigitalInOut(board.GP16)
some_button.direction = digitalio.Direction.INPUT
built_in_led = digitalio.DigitalInOut(board.LED)
built_in_led.direction = digitalio.Direction.OUTPUT
adc_pin_a0 = analogio.AnalogIn(board.A0)
pixel_pin = board.GP14
num_pixels = 1
pixels = neopixel.NeoPixel(pixel_pin, num_pixels, brightness=0.3, auto_write=False)
pwm = pwmio.PWMOut(board.GP17, duty_cycle=2 ** 15, frequency=50)
my_servo = servo.Servo(pwm)
lastbutton = 1
while 1:
    #print("("+str(adc_pin_a0.value)+",)") # print with plotting format
    pixels.fill((adc_pin_a0.value*255/65000,0,0))
    pixels.show()
    my_servo.angle = 10+adc_pin_a0.value*160/65000
    if (adc_pin_a0.value > 32000):
        some_led.value = 1
    else:
        some_led.value = 0
    if (some_button.value == 0):
        built_in_led.value = 1
        if lastbutton == 1:
            print("a")
    else:
        built_in_led.value = 0
    lastbutton = some_button.value
    time.sleep(.05) # delay in seconds
```

For this code, there is:  
* a button on pin GP16  
* a potentiometer on pin A0  
* a servo on pin GP17  
* a neopixel on pin GP14  
* an LED on pin GP15  

![](https://github.com/ndm736/DesigningProductInteractions/blob/main/img/pico_pinout.png)

Test the code in the Serial tool, when the button is pressed the letter 'a' is printed to the computer.  

