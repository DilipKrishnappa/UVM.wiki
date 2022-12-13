# AMBA Based Microcontroller

![image](https://user-images.githubusercontent.com/110412474/207233714-e30d938d-80e7-4e87-a438-9f4535541683.png)

                         Fig: The Typical AMBA based Microcontroller

The microcontroller which is based on AMBA consists of a high-performance system bus (AMBA AHB or AXI ),which is able to sustain the external memory band-width, on which the CPU on-chip memory and other Direct Memory Access (DMA) devices reside. AMBA bus protocol basically used for data communication purpose between masters and slaves. This communication bus provides a high bandwidth interface between the elements that are involved in the most of the transfers. If the system contains devices of both high and low-performance nature, then for high performance AHB, AXI bus protocol is used and for low
performance mostly APB is used. As both high and low performance is in the same system then bridge concept comes in the picture as shown in above figure. 

 Among the three AMBA protocols APB bus protocol structure requires less power and it is simplest one to design when we compare it with AHB bus protocol structure but having low performance as compared to AXI. Similarly, the AMBA AXI bus protocol consumes moderate power and will give us a better performance as com-pared with APB. Hence if we require high performance then AXI bus protocol structure is selected for the SOC designs. The AXI is Interconnect based bus, hence multiple master multiple slave simultaneously communication is possible, making it much more efficient. 