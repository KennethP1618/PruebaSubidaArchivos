# Compueta AND
Este es un ejemplo de como se crea una comuerta AND

```verilog
module compuerta_and(
	input a,
	input b,
	output y
);
	assign y = a & b;
endmodule

module tb;
  reg a, b;
  wire y;
  
  compuerta_and uut (.a(a), .b(b), .y(y));
  
  initial begin
    $dumpfile("dump.vcd");
    $dumpvars(0, tb);
    $monitor("a=%b b=%b y=%b", a, b, y);
    a = 0; b = 0; #10;
    a = 0; b = 1; #10;
    a = 1; b = 0; #10;
    a = 1; b = 1; #10;
    $finish;
  end
endmodule
```
