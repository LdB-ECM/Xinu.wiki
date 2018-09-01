Welcome to the Xinu 3.0 Alpha wiki!

### **24th Aug 2018:**
non C standard <stddef.h> is dead now inserting all the standard defintions.
>
The pl011 serial driver has the FIFO buffer off, the code explains they had issues but I need to look at it. You get rather heavy irq use for transmission as in 1 irq per byte
> .STATISTICS:
> *.------------------------------------------
> *.      794 Characters Output
> *.      10 Characters Input
> *.       0 Characters Overrun
> *.       0 Receiver Error Count
> *.     794 Output IRQ Count
> *.      10 Input IRQ Count

Compare that to Pi's that use the miniuart output for the same transmission
> .STATISTICS:
> .------------------------------------------
> .     795 Characters Output
> .      10 Characters Input
> .       0 Characters Overrun
> .       0 Receiver Error Count
> .     111 Output IRQ Count
> .      10 Input IRQ Count

I have added that to my list to do.

