Welcome to the Xinu 3.0 Alpha wiki!

### **4th Sept 2018:**
>
Makefile was adjusted to build to a single build directory to speed up the clean process which was frustrating. I hopefully added linux support at the same time but it is untested.

### **1st Sept 2018:**
>
LAN78xx driver of the Pi3B+ is working nicely but enumeration of the USB is slow. It is actually the USB code enumeration nothing to do with the LAN78xx. It is no faster if you leave the LAN driver out. There is two onboard hubs on the Pi3B+ and it is possible something to do with that I will leave it as a note to look at if I am in the DWC code again.

I now have drivers for the SD Card and USB drives working but no point in worrying about them at the moment until I sort out what I am going to do with block devices in terms of management. I have got a rough VC4 driver working so I might animate a logo on the screen at startup just as a show off.
 

### **24th Aug 2018:**
non C standard <stddef.h> is dead now inserting all the standard defintions.
>
The pl011 serial driver has the FIFO buffer off, the code explains they had issues but I need to look at it. You get rather heavy irq use for transmission as in 1 irq per byte
>
>     794 Characters Output
>
>       10 Characters Input
>
>        0 Characters Overrun
>
>        0 Receiver Error Count
>
>      794 Output IRQ Count
>
>       10 Input IRQ Count

Compare that to Pi's that use the miniuart output for the same transmission
>
>      794 Characters Output
>
>     10 Characters Input
>
>      0 Characters Overrun
>
>      0 Receiver Error Count
>
>     111 Output IRQ Count
>
>     10 Input IRQ Count
>

I have added that to my list to do.

