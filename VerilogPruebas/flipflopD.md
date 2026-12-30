# Flip Flop D
utiliza q, q copia a d en cada flanco de reloj, cuando d pasa de 0 a 1. ignora lo que pase en medio deese flanco

## design.sv
```verilog
module ff_d(
	input clk,
  	input d,
  	output reg q
);
  always @(posedge clk) q <= d;
endmodule
```

## testbench.sv
```verilog
module tb;
    reg  clk, d;
    wire q;

    ff_d uut (.clk(clk), .d(d), .q(q));

    always #5 clk = ~clk;

    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb);
        $monitor("t=%0t clk=%b d=%b q=%b", $time, clk, d, q);

        clk = 0; d = 0;
        #8  d = 1;
        #10 d = 0;
        #10 d = 1;
        #3  d = 0;
        #2  d = 1;
        #5  d = 0;
        #22 $finish;
    end
endmodule
```
