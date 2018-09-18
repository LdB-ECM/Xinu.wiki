Welcome to the Xinu 3.0 Alpha wiki!

### **18th Sept 2018:**
>
Initial changes to USB buffer memory allocation started which has some shortcomings. These are actually noted in the comments in Usbcore.c and rather than just notice the comments I set about fixing them.

### **15th Sept 2018:**
>
With feedback from cwsreck from the PI forum there was an issue with PiZeroW. This actually turned out to be a problem with all Pi models not featuring the ethernet being PiZero, PiZeroW, Compute Module, Compute Module3. Having debugged the issue with his help and then purchasing a PiZeroW I have checked all code is compatible. I also changed several files which were incorrect with linux make with his help. 

### **12th Sept 2018:**
>
Queue code done. So I ended up changing the code to a simple stack based queue system. Still not sure about it as it does bubble sorting on the way in and out. The original queue system used more traditional double link list (all be it used array index rather than pointers). 

### **9th Sept 2018:**
>
I have started the process to bring the other cores online on multicore Pi boards. The first hurdle I have ran into is the queue system which is a hideous macro code setup in "queue.h". I guess at the time it was considered neat and compact but it makes trying to get multicore thread safety thru that section hard. I am looking at what linux does but there seems to be change even there but I will choose 1 and implement ... others may choose to do there own. 

### **6th Sept 2018:**
>
Added HARD/SOFT FPU compiling. The original soft FPU only implementation was extended with the option to use hard floats. background is available on 
>https://github.com/LdB-ECM/Docs_and_Images/blob/master/Documentation/HardSoft_fpu.md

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

