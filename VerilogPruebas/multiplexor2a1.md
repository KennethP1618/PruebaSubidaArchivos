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
