# Se muestran como funcionan todas las compuertas
Nota: el XOR devuelve 1 si una de las entradas es diferente

## Código de las compuertas
Esto va en el design.sv
```verilog
module compuertas(
	input a,
  	input b,
  	output y_and,
  	output y_or,
  	output y_xor,
  	output y_nand,
  	output y_nor,
  	output y_not_a
);
  assign y_and = a & b;
  assign y_or = a | b;
  assign y_xor = a ^ b;
  assign y_nand = ~(a & b);
  assign y_nor = ~(a | b);
  assign y_not_a = ~a;
endmodule
  ````

  ## Código de la salide en pantalla
  Esto va en el testbench.sv
  ```verilog
  module tb;
  reg a, b;
  wire y_and, y_or, y_xor, y_nand, y_nor, y_not_a;
  
compuertas uut (
        .a(a), .b(b),
        .y_and(y_and), .y_or(y_or), .y_xor(y_xor),
        .y_nand(y_nand), .y_nor(y_nor), .y_not_a(y_not_a)
    );
  
  initial begin
    $dumpfile("dump.vcd");
    $dumpvars(0, tb);
    $display("a b | AND OR XOR NAND NOR NOT_A");
    $monitor("%b %b |  %b   %b   %b    %b    %b     %b",
                 a, b, y_and, y_or, y_xor, y_nand, y_nor, y_not_a);
    
    a = 0; b = 0; #10;
    a = 0; b = 1; #10;
    a = 1; b = 0; #10;
    a = 1; b = 1; #10;
    $finish;
  end
endmodule
```
