# Overview

The HC SR04 Ultrasonic sensor requires a GPIO for trigger and echo pins. The intention of this core was to drive the ultrasonic via AXI GPIO interface. This interface will issue a write high to trigger pin and sleep for a short amount of time. It will then issue a write low to trigger pin and then poll the echo pin for a response from the ultrasonic ping. This core would return the distance to the object via some mathematical procedures outlined in the Additional References below. 

# Interface

This IP would not need an input. The results would be passed along to the Object Detect core. 

This IP takes a single ap_uint<6> that encodes the channels. Bit 0 is the status of channel 1 and so up the line. The output of this IP is 6 channels of unsigned int (uint32_t). These results are passed along to a normalization core.

 # Function

**Hex Example (delete when done):**

This core takes the six input channels and counts the number of ticks that each channel is high per cycle. It passes these accumulator values on to a normalization core which should scale these values to the minimum and maximum to be expected.

# Additional References

https://www.xilinx.com/products/intellectual-property/axi_gpio.html#documentation

https://cdn.sparkfun.com/datasheets/Sensors/Proximity/HCSR04.pdf