## Startup

1. Mini-Z80 will load the ROM from the microcontroller (up to 512 bytes), will put it in the beginning of the RAM
and then start executing.
2. ROM code will then copy itself to position `0x200` and jump there, since the first 512 bytes are reserved for exchanging
data with the SDCard.
3. The ROM will then look for the file KERNEL.BIN from the root directory in the SDCard, load it to position `0x6000` and
jump there to start executing the operating system.

## Terminal output (video text out)

Printing text to screen is accomplished by writing the byte to be written to I/O port `0x1`. For example, the following code prints the character 'H' in the screen.

```Assembly
include mini.z80           ; contains hardware definitions

ld  a, 'H'
out (I_TERMINAL), a        ; I_TERMINAL = 0x1
```

The screen is treated as a terminal - the character is printed in the current cursor location, and the cursor is then moved forward.

## Terminal input (keyboard)

Keyboard interrupts will put the value `0x4` on the data bus. This can be handled with 
[Z80 interrupt mode 2](https://z80journal.wordpress.com/2015/04/15/z80-interrupts/) and a interrupt vector.

The last key pressed can be read from the terminal management unit by reading from the I/O port `0x1`.

This is an example code that intercepts a keyboard interrupt and places the last pressed key in the register `A`.

```Assembly
    include mini.z80         ; contains hardware definitions

    INTERRUPT_VECTOR = 0x100

    ;
    ; INITIALIZATION
    ;
    ld a, INTERRUPT_VECTOR / 0x100  ; set MSB of interrupt vector (register I)
    ld i, a
    im 2                     ; interrupt mode 2
    ei                       ; initialize interrupts
    jp skip_interrupt_routine

    ;
    ; KEYBOARD HANDLING ROUTINE
    ;
    org INTERRUPT_VECTOR + 4 ; interrupt routine in 0x104
    di                       ; disable interrupts
    in  a, (I_TERMINAL)      ; place last pressed key in `A`
    ; do something with the key that was loaded...
    ei                       ; re-enable interrupts
    reti

    ; 
    ; REGULAR CODE
    ; 
skip_interrupt_routine:
    ; rest of the code...
```

## SD card I/O

The memory I/O area for the SDCard is from RAM positions `0x0000` to `0x0200` (512 bytes). The same area is used to
send and receive data from the card.

The SD I/O controller implements FAT support. Therefore, there's no need to read/write raw data from the card, as the
controller can find, load, save and delete files.

