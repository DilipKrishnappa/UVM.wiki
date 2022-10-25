**UVM_Verbosity**  
In UVM there are multiple levels of verbosity. such as UVM_NONE, UVM_LOW, UVM_MEDIUM (Default), UVM_HIGH, UVM_FULL, UVM_DEBUG. The default Verbosity is UVM_MEDIUM.In case of default Verbosity level i.e. UVM_MEDIUM, any messages with UVM_HIGH or above are filtered out.  

|SL.NO | verbosity_level | Verbosity_default_value | Description |
|---|----|--|----|
|1.| UVM_NONE | 0 |The Verbosity configuration is always be printed, it cannot be disabled|
|2.| UVM_LOW | 100 | The Verbosity configuration is printed if it is UVM_LOW and above i.e UVM_NONE|
|3.| UVM_MEDIUM | 200 | The Verbosity configuration is printed if it is UVM_MEDIUM and above i.e UVM_NONE, UVM_LOW |
|4.| UVM_HIGH | 300 | The Verbosity configuration is printed if it is UVM_HIGH and above i.e UVM_NONE, UVM_LOW, UVM_MEDIUM|
|5.| UVM_FULL | 400 | The Verbosity configuration is printed if it is UVM_FULL and above i.e all above Verbose level  |
|6.| UVM_DEBUG | 500 | The Verbosity configuration is printed if it is UVM_DEBUG and above i.e all above verbose level  |

Example1: In this example we use simple module with verbosity level include the uvm macros and importing uvm_pkg i.e all uvm class.  

**code snippet:**

         //Access to all uvm macros
         `include "uvm_macros.svh"
         //Access to all uvm pkg i.e all uvm class
         import uvm_pkg::*;

          module top;
           initial begin:B1
           `uvm_info("TOP", "$sformatf(verbosity level is uvm none i.e 0)", UVM_NONE);//UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm low i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_MEDIUM);//UVM_MEDIUM is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_NONE);//UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED  
            end:B1  
            endmodule      

OUTPUT:





Github lab link

Github Output link

-----

Example1: In this example we use simple module with Verbosity values, include the uvm macros and importing uvm_pkg i.e all uvm class.  

**code snippet:**

         //Access to all uvm macros
         `include "uvm_macros.svh"
         //Access to all uvm pkg i.e all uvm class
         import uvm_pkg::*;

          module top;
           initial begin:B1
           `uvm_info("TOP", "$sformatf(verbosity level is uvm none i.e 0)", UVM_NONE);//UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm low i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_MEDIUM);//UVM_MEDIUM is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_LOW);//UVM_LOW is LOWER THEN UVM_DEFAULT IT IS PRINTED  
             #5;  
           `uvm_info("TOP", "verbosity level is uvm none i.e 0", UVM_NONE);//UVM_NONE is LOWER THEN UVM_DEFAULT IT IS PRINTED  
            end:B1  
            endmodule      

OUTPUT:





Github lab link

Github Output link

-----


Important Notes:

* A message with the Verbosity level UVM_NONE cannot be disabled.
* Verbosity level cannot filter out the uvm_fatal, uvm_error & uvm_warning.    