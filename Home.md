Welcome to the DP83848-Controller wiki!

This is my second LogiPi project and a little more ambitious.  Building on the I2C interface I designed for the I2CMatrix project,  this project provides a bi-directional interface to the [DP83848I Ethernet Board](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848-ep.pdf).  I have also added 'clock stretching' to the I2C Interface (which allows I2C slaves to place the I2C master in idle when they are not ready to receive or send data).

![](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848.jpg)

I also needed to make a couple of minor mods to the Ethernet Board.  I removed R1 which links the on-board 50Mhz Crystal Osc to the Osc input to the chip, so that I can use the LogiPi on-board 50Mhz reference clock.  I also added a 22K pull up resistor to the MDIO input.  Otherwise the interface is good to go.

![](https://github.com/JasonMur/DP83848-Controller/blob/master/DP83848mod.png)

Connecting the board is very straightforward, basiclly it plugs directly into PMOD 1 so that the GND and Vcc pins line up with PMOD1 Pins 5 & 11 (GND) and PMOD1 Pins 6 & 12 (Vcc).  You can also see the pull up resistor here.

![](https://github.com/JasonMur/DP83848-Controller/blob/master/IMG_0013.JPG)

![](https://github.com/JasonMur/DP83848-Controller/blob/master/IMG_0014.JPG)

The Python program creates a GUI to allow users to setup and monitor registers and provides LEDs for Ethernet link status.

![](https://github.com/JasonMur/DP83848-Controller/blob/master/IMG_0017.JPG)

I did look at the standard PMOD Ethernet controller from [Digilent](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848.jpg), but it does not provide access to the line Tx and Rx signals via the PMOD (go figure), so although this project would have been OK, future full MAC implementation would not have been possible.

![](https://github.com/JasonMur/DP83848-Controller/blob/master/pmodnic.png)



