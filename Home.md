Welcome to the ELM_Bring_up_Petalinux wiki!

# GEM Project

# EEPROM Tests
## Vivado Project
-  Creating project in Vivado by sourcing given .tcl file and enabling i2c0 with MIO 10-11

- Then running synthesis, implementation and generating bitstream as EEPROM is directly connected to PS through MIO. Then exporting the hardware.
## Petalinux Project
- Then creating Petalinux project following the steps given below:
- In step where command petalinux-config -c kernel is executed; we have to make following kernel configurations to get inbuilt i2c petalinux driver
- 


# Clock Synthesizers