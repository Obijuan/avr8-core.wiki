# Notas

Ejemplo hola mundo, que no hace nada:

```asm
/* This is an AVR assembly code */
 
end:
	rjmp end
```

Para ensamblar:

    $ avr-as test.asm -o test.o

Para obtener **fichero .hex** para grabar en micro:

    $ avr-objcopy -O ihex test.o test.hex

También podemos obtener un **binario** puro:

    $ avr-objcopy -O binary test.o test.bin

Lo podemos ver con la herramienta ghex:

    $ ghex test.bin

También podemos generar un fichero compatible con las memorias de **verilog**:

    $ avr-objcopy -O verilog test.o prog.list

```
$ cat prog.list
@00000000
00 C0
```