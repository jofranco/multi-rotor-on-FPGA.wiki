add QSPI to IMU interface details and description here

# Overview
The IP AXI Quad Serial Peripheral Interface (SPI) core connects the AXI4 interface to SPI devices. For our project we used the Digilent Pmod Nav with LSM9DS1 chip which provides 9DOF for accelerometer, gyroscope, and magnetometer. We instantiated and communicated with the Pmod Nav through SPI which naturally led us to leverage the AXI Quad SPI in our vivado project which is synthesized and implemented in the Programmable Logic (PL). For our project we used 4-wire SPI communication setting up the AXI Quad SPI as a master and the Pmod Nav as a slave. The AXI Quad SPI is able to support up to 32 slaves and provides the interface to automatically enable/disable slave devices or manually perform the slave selection.

# Interface

**add text here**

# Function

**add text here**

# Additional Notes

**add text here**

# References

**add text here**