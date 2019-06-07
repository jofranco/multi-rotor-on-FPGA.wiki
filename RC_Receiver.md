# Overview

The RC Receiver core is powered by a FrSKY X8R Receiver using the SBUS protocol. This core is responsible for parsing the raw serial UART data from the UART16550 IP core. This is accomplished by some bit masking that allows us to grab only the bits of interest with each transaction. Once the data is parsed into channels, the IP core scales the active channels for use in the PID controllers. 

# Interface

The RC_Receiver IP core 

# Function

* 11 bits per channel
* channels color separated for effect
* channel bit mapping
  * number format -> [channel #].[bit #]

![](https://github.com/jofranco/multi-rotor-on-FPGA/blob/master/Repo_Content/Pictures/SBUS_channel_bit_map.jpg)

# Additional Notes



# Additional References

https://www.xilinx.com/support/documentation/sw_manuals/xilinx2017_1/ug902-vivado-high-level-synthesis.pdf