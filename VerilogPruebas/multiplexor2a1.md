# Multiplexor 2 a 1
Dos entradas y una salida, Se utiliza S como selector, Y como salida, D1 y D0 son las entradas.

Si S = 1, seleccionará el valor que tenga D1(1 o 0); si S = 0 seleccionará el valor que tenga D0(1 o 0).

Esto se lo pasa a Y, siendo la salida.

## design.sv
Se utiliza un operador ternario
```verilog
module mux2a1(
    input  d0,
    input  d1,
    input  s,
    output y
);
    assign y = s ? d1 : d0;
endmodule
```
## testbench.sv
```verilog
module tb;
    reg  d0, d1, s;
    wire y;

    mux2a1 uut (.d0(d0), .d1(d1), .s(s), .y(y));

    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb);
        $display("s d1 d0 | y");
        $monitor("%b %b  %b  | %b", s, d1, d0, y);

        s = 0; d1 = 0; d0 = 0; #10;
        s = 0; d1 = 0; d0 = 1; #10;
        s = 0; d1 = 1; d0 = 0; #10;
        s = 0; d1 = 1; d0 = 1; #10;
        s = 1; d1 = 0; d0 = 0; #10;
        s = 1; d1 = 0; d0 = 1; #10;
        s = 1; d1 = 1; d0 = 0; #10;
        s = 1; d1 = 1; d0 = 1; #10;
        $finish;
    end
endmodule
```
