Welcome to the DP83848-Controller wiki!

This is my second LogiPi project and a little more ambitious.  Building on the I2C interface I designed for the I2CMatrix project,  this project provides a bi-directional interface to the [DP83848I Ethernet Board](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848-ep.pdf).  I have also added 'clock stretching' to the I2C Interface (which allows I2C slaves to place the I2C master in idle when they are not ready to receive or send data).

![](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848.jpg)

The Python program creates a GUI to allow users to setup and monitor registers and provides LEDs for Ethernet link status.

I did look at the standard PMOD Ethernet controller from [Digilent](https://github.com/JasonMur/DP83848-Controller/blob/master/dp83848.jpg), but it does not provide access to the line Tx and Rx signals via the PMOD (go figure), so although this project would have been OK, future full MAC instantiation would not have been possible.

![](https://github.com/JasonMur/DP83848-Controller/blob/master/pmodnic.png)



