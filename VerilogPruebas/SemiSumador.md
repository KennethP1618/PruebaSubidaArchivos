# Creando un semisumador
Nota: Para sumar en binario:

- 0 + 0 = 0
- 1 + 0 = 1
- 0 + 1 = 1
- 1 + 1 = 0, y en acarreo llevo 1, osea 10

## design.sv
```verilog
module semisumador(
    input  a,
    input  b,
    output suma,
    output acarreo
);
    assign suma    = a ^ b;
    assign acarreo = a & b;
endmodule
```
## testbench.sv
```verilog
module tb;
    reg  a, b;
    wire suma, acarreo;

    semisumador uut (.a(a), .b(b), .suma(suma), .acarreo(acarreo));

    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb);
        $display("a b | suma acarreo");
        $monitor("%b %b |  %b     %b", a, b, suma, acarreo);

        a = 0; b = 0; #10;
        a = 0; b = 1; #10;
        a = 1; b = 0; #10;
        a = 1; b = 1; #10;
        $finish;
    end
endmodule
```
