# Overview
We used SPI communication protocol to talk with our Navigation Sensor. The SPI communication protocol requires one master and can support many slaves. In order to communicate with an external SPI sensor, we leveraged the Xilinx AXI Quad SPI, this provides us with an intermediary component to talk with the sensor. We built a custom driver that controls the Quad SPI through an SPI Bus which in turn allowed us to write/read to the Nav sensor. This is a custom driver that we developed.

# Interface

**Hex Example (delete when done):**

This IP takes a single ap_uint<6> that encodes the channels. Bit 0 is the status of channel 1 and so up the line. The output of this IP is 6 channels of unsigned int (uint32_t). These results are passed along to a normalization core.

 # Function

**Hex Example (delete when done):**

This core takes the six input channels and counts the number of ticks that each channel is high per cycle. It passes these accumulator values on to a normalization core which should scale these values to the minimum and maximum to be expected.

# Additional Notes

**Hex Example (delete when done):**

Before arriving at this core, the inputs from the RC should go through a synchronizer to ensure they are clean. If you do not synchronize the results, the inputs from the RC may not form a true square wave. It is very important that this has an interval of 1. Any higher and you may miss important rising or falling edges. Ensure teh RC Radio matches FLU conventions for corrections. Positive yaw is CCW, positive roll is to the right, positive pitch is forward.

# Additional References

https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf