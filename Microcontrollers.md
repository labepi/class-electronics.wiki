# Fundamentals

# Programming

## Atmega8

```c
#include <avr/io.h>
#include <util/delay.h>

int main(void)
{
    /* DDRB is the Data Direction Register for PORTB.
     * PB0 is the position of LSB bit in PORTB.
     */
    DDRB = DDRB | (1 << PB0);

    while (1)
    {
        _delay_ms(1000);
        PORTB = PORTB ^ (1 << PB0);
    }
}
```

### Compilation


```console
term@alg$ avr-gcc -mmcu=atmega8 -Wall -Os -o blink.elf blink.c -DF_CPU=1000000UL
```

### Loading

```console
term@alg$ avr-objcopy -j .text -j .data -O ihex blink.elf blink.hex
```

```console
term@alg$ avrdude -c usbtiny -p m8 -e -U flash:w:blink.hex
```

### C vs Assembly

```asm
.global main

main:
	sbi	0x17, 0
	ldi	r25, 1
iloop:
	ldi	r18, 0x3F 
	ldi	r19, 0x0D
	ldi	r24, 0x03
delay:
	subi	r18, 0x01
	sbci	r19, 0x00
	sbci	r24, 0x00
	brne	delay
	in	r24, 0x18
	eor	r24, r25
	out	0x18, r24
	rjmp	iloop
```

## Raspberry Pi Pico

### Compilation

### Loading

## PIC16F877A

### Compilation

### Loading
