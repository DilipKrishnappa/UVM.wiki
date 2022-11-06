# HDL access routines
UVM provides the backdoor access sub-routines for force/release or read/deposit some vale on any hierarchical path provided in the argument. These functions acts as an interface between SystemVerilog and C code to perform various operations. These functions can not only be used for backdoor accesses, but also for forcing some value in any RTL modules.  

Following is a list of API’s(Application programming interface) that are provided by UVM to perform various things. We can directly call these functions from the testbench and provide proper string based path as an input argument. This will automatically invoke the DPI-C(Direct programming interface) code in UVM BCL(Base class library).    
They are seven HDL access routine function which are,  
**1. uvm_hdl_check_path**  

Checks that the given HDL path exists are not.  

`import "DPI-C" function int uvm_hdl_check(string path);`  

In the Example.1 shown below, the uvm_hdl_check_path function will check the given path exist are not in below code the path top.Ripple.A is exist, so it return the uvm_info as path exit, otherwise it will return the else condition.  

      if(uvm_hdl_check_path("top.Ripple.A")) begin
      `uvm_info("checking",$sformatf(" 1.check the path exist top.Ripple.A = %0d",top.Ripple.A),UVM_LOW)
      end
      else begin
      `uvm_info("checking",$sformatf(" 1.The path does not exist top.Ripple.A = %0d",top.Ripple.A),UVM_LOW)
     end

**2. uvm_hdl_deposit**

 Sets the given HDL path to the specified value.

`import "DPI-C" function int uvm_hdl_deposit(string path, uvm_hdl_data_t value);`

The Example 1 shown below, the uvm_hdl_deposit function will set the given HDL path to the specified value, in below code the path **uvm_hdl_deposit("top.Ripple.B",2)** is set to the specified value 2 it is deposited in the HDL path, otherwise it will return the else condition.  

     if(uvm_hdl_deposit("top.Ripple.B",2)) begin
     `uvm_info("checking",$sformatf(" After Deposit of specified value top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)
       end  else begin
     `uvm_info("checking",$sformatf(" Value is not Deposited to the Specified path top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)   
     end

**3. uvm_hdl_force**

 Forces the value on the given path. 
                
              import "DPI-C" function int uvm_hdl_force(string path, uvm_hdl_data_t value);

**force** preserves the value on the signal until we explicitly call **release**. The Example 1 shown below, the uvm_hdl_force function it will force the value on the given path. here the path is **uvm_hdl_force("top.Ripple.B",7)** it will force value '7' to the path **top.Ripple.B**. if path does not exist it will return the else statement.

         if(uvm_hdl_force("top.Ripple.B",7)) begin
          `uvm_info("checking",$sformatf(" Forced value of the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
           end
           else begin       
           `uvm_info("checking",$sformatf("value is not forced to the specified path top.Ripple.B= %0d",top.Ripple.B),UVM_LOW)
           end

**4. uvm_hdl_release**

 Release a value previously set with uvm_hdl_force. 
                
              import "DPI-C" function int uvm_hdl_release(string path);

Release used to help come out from the previous set forced value. The Example 1 shown below, the uvm_hdl_release function it will release the previously forced value to the HDL specified path. here the path is **uvm_hdl_release("top.Ripple.B")** it will release the forced value '7' and take the assigned value of that particular path. if path does not exist it will return the else statement.

         if(uvm_hdl_release("top.Ripple.B"))begin
          `uvm_info("checking",$sformatf("After release the previous forced value it is able to take other values top.Ripple.B = 
           %0d",top.Ripple.B),UVM_LOW)
         end
         else begin
         `uvm_info("checking",$sformatf("forced value not released top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)


**5. uvm_hdl_read**

    Gets the value at the given path. 
                
             import "DPI-C" function int uvm_hdl_read(string path, output uvm_hdl_data_t value);

Release used to help come out from the previous set forced value. The Example 1 shown below, the uvm_hdl_release function it will release the previously forced value to the HDL specified path. here the path is **uvm_hdl_release("top.Ripple.B")** it will release the forced value '7' and take the assigned value of that particular path. if path does not exist it will return the else statement.

         if(uvm_hdl_release("top.Ripple.B"))begin
          `uvm_info("checking",$sformatf("After release the previous forced value it is able to take other values top.Ripple.B = 
           %0d",top.Ripple.B),UVM_LOW)
         end
         else begin
         `uvm_info("checking",$sformatf("forced value not released top.Ripple.B = %0d",top.Ripple.B),UVM_LOW)


