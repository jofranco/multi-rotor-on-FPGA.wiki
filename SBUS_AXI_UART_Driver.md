# Overview

Modern drone systems rely on high throughput and low latency for precision control. The old methods of interfacing with RC controllers (PWM) does not satisfy this requirement when the number of channels needing to be controlled starts to grow. To correct this issue, the introduction of a serial interface allows many channels (in our case 18 in total) to be transmitted and received on a single signal wire (as opposed to one wire per channel with PWM). This not only drastically reduces the number of physical connections to the hardware, but also increases throughput due to the nature of the interface. For our system we chose to use the FrSky open source RC system. There are many receivers available, we had a X8R on hand so we decided to use that for this project. Smaller equally capable receivers that are compatible with the FrSky system are also available and will also work with this driver (so long as SBUS is utilized). The FrSky X8R receiver utilizes a single wire serial interface leveraging the SBUS signal protocol. While the SBUS protocol does leverage some custom implementation, this interface largely mimics standard UART protocol.

# Interface

This IP core receives a single volatile int vector containing the UART byte data read from the Xilinx UART16550 IP core. 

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