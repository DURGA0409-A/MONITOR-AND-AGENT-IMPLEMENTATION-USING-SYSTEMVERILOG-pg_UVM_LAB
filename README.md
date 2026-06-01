# MONITOR-AND-AGENT-IMPLEMENTATION-USING-SYSTEMVERILOG-pg_UVM_LAB
## EXPERIMENT – 3 MONITOR AND AGENT IMPLEMENTATION USING SYSTEMVERILOG
## AIM
To  study and implement monitor and agent components in SystemVerilog verification environment and verify data monitoring using Synopsys VCS.

## SOFTWARE REQUIRED
•	Synopsys VCS 
•	Linux/Ubuntu Environment 
•	Verdi (Optional)
## THEORY
In System Verilog verification methodology, monitor and agent are important verification components.
Monitor
•	Observes DUT signals. 
•	Captures input/output transactions. 
•	Sends monitored data for checking and coverage. 
Agent
•	Combines driver, sequencer, and monitor. 
•	Controls communication between verification components. 
Interface
•	Connects DUT and verification components. 
•	Simplifies signal access. 
## Advantages:
•	Reusable verification structure 
•	Better modularity 
•	Easier debugging and monitoring 
## PROGRAM
Monitor and Agent Implementation (exp3.sv)
```
interface adder_if;

  logic [3:0] a;
  logic [3:0] b;
  logic [4:0] sum;

endinterface



module adder (
  input  [3:0] a,
  input  [3:0] b,
  output [4:0] sum
);

assign sum = a + b;

endmodule

class transaction;

  rand bit [3:0] a;
  rand bit [3:0] b;

  bit [4:0] sum;

  function void display();

    $display("a = %0d , b = %0d , sum = %0d", a, b, sum);

  endfunction

endclass

class driver;

  virtual adder_if vif;

  function new(virtual adder_if vif);
    this.vif = vif;
  endfunction

  task run();

    transaction tr;

    repeat(5) begin

      tr = new();

      if(tr.randomize()) begin

        vif.a = tr.a;
        vif.b = tr.b;

        #10;

      end

    end

  endtask

endclass

class monitor;

  virtual adder_if vif;

  function new(virtual adder_if vif);
    this.vif = vif;
  endfunction

  task run();

    transaction tr;

    repeat(5) begin

      tr = new();

      #10;

      tr.a   = vif.a;
      tr.b   = vif.b;
      tr.sum = vif.sum;

      $display("Monitor Captured Data");
      tr.display();

    end

  endtask

endclass

class agent;

  driver drv;
  monitor mon;

  function new(virtual adder_if vif);

    drv = new(vif);
    mon = new(vif);

  endfunction

  task run();

    fork
      drv.run();
      mon.run();
    join

  endtask

endclass



module test;

  adder_if vif();

  agent agt;

  adder dut(
    .a(vif.a),
    .b(vif.b),
    .sum(vif.sum)
  );

  initial begin

    agt = new(vif);

    agt.run();

    $finish;

  end
endmodule
```
## PROCEDURE
1.	Open Linux terminal. 
2.	Create SystemVerilog source file: gedit exp3.sv
3.	Save the code. 
4.	Compile using Synopsys VCS: vcs -sverilog exp3.sv -o simv
5.	Run simulation: ./simv
6.	Observe monitor outputs. 
## EXPECTED OUTPUT
Monitor Captured Data
a = 4 , b = 3 , sum = 7

Monitor Captured Data
a = 5 , b = 6 , sum = 11

Monitor Captured Data
a = 2 , b = 1 , sum = 3
Output values may vary due to randomization.
## RESULT
Thus, monitor and agent implementation using SystemVerilog was successfully verified using Synopsys VCS simulation tool.

