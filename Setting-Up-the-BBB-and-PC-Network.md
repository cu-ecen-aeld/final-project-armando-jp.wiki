This project was implemented and tested using a Beaglebone Black Rev C and a PC running Windows 10 + Virtual Box instance of Ubuntu 20.04.1.

# Creating a network between the Beaglebone Black and PC
1. In Windows 10 navigate to **Settings** > **Change adapter options*** > **[Right-click on your ethernet device]** > **Properties** > **Internet Protocol Version 4 (TCP/IPv4)** > **Properties**
2. Select **Use the following IP address** and use **192.168.3.1** and **255.255.255.0** for the IP address and Subnet mask respectively.
3. Open Virtual Box and select the Ubuntu virtual machine.
4. Navigate to Settings > Network > Adapter 2 
5. Select **Bridged Adapter** and for name select your ethernet device. 
6. The Beaglebone static IP address has already been set by the Yocto image. The IP on the Beaglebone black has been set to **192.168.3.80**

# Undoing changes to PC
Remember to undo the changes made to the ethernet port of your PC, otherwise the port will not work properly.