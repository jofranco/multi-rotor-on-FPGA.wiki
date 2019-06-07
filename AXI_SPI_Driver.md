# Overview
We used SPI communication protocol to talk with our Navigation Sensor. The SPI communication protocol requires one master and can support many slaves. In order to communicate with an external SPI sensor, we leveraged the Xilinx AXI Quad SPI, this provides us with an intermediary component to talk with the Navigation sensor without worrying about the AXI Lite interface used to move data around in the programmable logic of the FPGA. We built a custom driver that controls the Quad SPI through an SPI Bus which in turn allowed us to write/read to the Nav sensor. This is a custom driver that we developed.

# Interface
This IP has an integer data type bus that is connected directly to the AXI Quad SPI. The bus is able to communicate with registers on the Quad SPI which are 32 bit addressable. The output of this core is an integer data type array of size 4032. The size of the array is the minimum address size setting for a HLS bundle.

 # Function
The overall function of this core is to grab raw data from the Nav Sensor and move it to another core that converted that raw data into useable data i.e. roll, pitch, and yaw with filtering to reduce noise. This core configures the AXI Quad SPI through the control register (SPICR) and allowed us to perform SPI transactions using the Quad SPI's SPI slave select register (SPISSR), SPI data transmit register (SPIDTR), SPI data receive register (SPIDRR). Leveraging the set of registers allowed us to communicate directly with the accelerometer and gyroscope like turning the accelerometer and gyroscope on/off, configuring precision of data measurements, and capturing measurements. In order to efficiently talk with the Nav sensor we created a State Machine to ensure the appropriate configuration sequence is set to determine validity of the data. The driver grabs 16 signed bits of data for accelerometer x,y,z and gyroscope x, y, z. 

![](Repo_Content/Pictures/SPI Driver State Machine.jpg)
# Additional Notes

**Hex Example (delete when done):**

Before arriving at this core, the inputs from the RC should go through a synchronizer to ensure they are clean. If you do not synchronize the results, the inputs from the RC may not form a true square wave. It is very important that this has an interval of 1. Any higher and you may miss important rising or falling edges. Ensure teh RC Radio matches FLU conventions for corrections. Positive yaw is CCW, positive roll is to the right, positive pitch is forward.

# Additional References

https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf