The Atari Lynx hardware with the original Mikey ROM has a specific startup procedure that requires encrypted headers to be present on the cartridge's content. The encryption process and its encryption keys are well-known at the moment. It is possible to create cartridges with new and old header styles that allow the Lynx hardware to load homebrew, post-Atari cartridges.

Before the reverse-engineering of the encryption process and the discovery of the public-private key pair, it was hard to get a custom game to run on the physical hardware. After the first discovered method to create custom cartridges, the creators of the BLL library included a way to upload game content to the Lynx over the ComLynx serial port. It is quite easy to include this upload capability in your own code. This article describes how this can be done.

# Overview of upload implementation
The upload facility is implemented in both BLL and the Lynx library for cc65. You can find the code in `upload.m65` for BLL and in `uploader.s` for cc65. The implementations are mostly the same and differ only in the way the interrupt routines are setup and handled.
The picture shows the overall setup, with some bias towards cc65 and assumes the TGI library is being used. 
![image](https://github.com/AtariLynx/ProgrammingTutorial/assets/5504642/c089b545-c7c9-4a93-9b0c-c2f29016d7e6)

In the Atari Lynx all interrupts are timer driven, with the exception of timer 4, which is a serial timer, where the interrupt trigger is driven by the arrival or sending of a byte in `SERDAT`.

Whenever an IRQ is triggered, the code execution will jump to the Interrupt Service Routine (ISR) located at the IRQ interrupt vector previously stored in `$FFFE` and `$FFFF`. The ISR will go through all registered IRQ handlers in order and also use the one for the uploader handler. This handler checks whether `INTSET` has timer 4 set, as that indicates an interrupt triggered by serial. If not, it will return immediately, because apparently the IRQ was caused by another timer. Otherwise, if the serial IRQ was detected, it is checking whether the received byte is part of a sequence of two magic bytes (`$81` and `$50` (or '`P`') to be precise). This will take at least two handlings of the serial interrupt, as only one byte is read per interrupt. If the two magic bytes are not received in order, it will keep checking on each new IRQ.

If the magic bytes have been received, the uploader handler passes execution to a different routine that will load and store the actual code of the program that is uploaded. Once this routine is entered, there is no going back. The original code is overwritten and the state of the processor is changed, so a normal return is not possible. During receiving, interrupts are disabled, as everything is focused on loading, storing and finally executing the new code.

After the successful upload of the code it is executed. The code should do its own initialization preferably or rely on the already initialized hardware.

# Uploading a program
The uploading of a program requires you to send specific bytes over the serial connection from your client device (mostly a laptop or desktop computer). The bytes include the magic bytes followed by details of the code and finally the actual code. The actual code is sent byte by byte and is stored as a sequential block in RAM memory.

The documentation for BLL describes the sequence bytes for the uploader implementation:
```
*  start-sequence  : $81,"P"                       ; command : load program
*  init-sequence   : LO(Start),HI(Start)           ; start address = dest.
*  LO((Len-10) XOR $FFFF),HI((Len-10) XOR $FFFF)   ; and len of data
*  Xmit-sequence : ....                            ; data
*  checksum : none at all !! 
```

The serial connection needs to send the bytes from these three sections:
1. **Start**: magic bytes 
2. **Init**: code details for what will be transmitted next
3. **Transmit**: actual code that needs to be uploaded

## Start section debug bytes
The first two bytes are $81 and $50. The first one, $81 is a debug signal byte from the BLL libraries. It comes from a range of $81 to $86 to facilitate debugging, each byte representing a different . The $81 header byte is followed by `P`, `R` or `S` for uploading, reset and creating a screenshot respectively. `P` has a hexadecimal value of $50, so for uploading this is the second byte to second. 

The two bytes signal a start of the upload sequence. The IRQ handler will pass execution to the uploader routine and will never return. 

## Init section to load code
As soon as the IRQ handler passes control to the uploader routine, it starts accepting 4 bytes in the init sequence. The sequence contains details about the load that will be loaded. It will use this to load, store and execute the uploaded code.

The four required bytes in the init sequence are:
- **Load address** (in RAM)  
This is the first address in RAM memory where the code will be stored after being received over the serial connection. The load address is also the address where execution starts after all code is received and stored. It is sent in Low-High byte order
- **Length of code** (in bytes)  
The length of the code is sent as a 16-bit number that is XOR'ed with `$FFFF` in Low-High byte order. The main reason for this is efficiency in the routine for the loop over the low and high byte of the length in the uploader routine.

## Transmit section
The code will be transmitted after the init sequence. The routine receives as many bytes as where indicated in the init bytes. The received bytes need to be sent in order from lowest memory at the load address start in a contiguous block. The total number of bytes in the block must match the length from init. 

During receiving and storing of the uploaded bytes any present code will be overwritten in RAM memory. The loader routine should be in a memory area that is not overlapping with this contiguous block, as it will destroy its own loading logic and halt operations.

After all bytes have been received, execution is passed to the loaded code, by making a `JMP` to the load address. 

## A practical example
An uploadable file must be directly executable from its start and load address. This might be $0200, or any other chosen starting memory address in RAM, typically as low as possible, but after the zeropage and page 1 for the stack. Object files (`.o` or `.com` files) created by BLL and newcc65 are suitable. cc65 generated `.o` files not so much. 

Let's put together all data that needs to be uploaded. The prolog bytes in the start sequence are easy, since they are fixed.
The `init` sequence data is typically determined from the file header that precedes a BLL .o file.

Here is an example of the first 10 bytes of some header of a BLL .o file:
```
80 08 02 00 14 0C 42 53 39 33              ......BS93
```
The first bytes `80 08` are the header marker bytes. The next two bytes `02 00` indicate the start (and load) address of the code $0200, in High-Low order. The following bytes `14 0C` are the length of the code fragment $140C = 5132 decimal _including the header of 10 bytes total_.
So, the actual length of the code is 5132 - 10 = 5121 = $1402. 

The XOR'ed actual length is $1402 ^ $FFFF = $EBFD

Taking this example the initial bytes to send for uploading are:

```
81 50         ; start sequence
00 02         ; load address hi-lo
FD EB         ; (length - 10) ^ $FFFF hi-lo
...           ; code bytes
```
# Adding upload capabilities to your code
If you want to include the upload capabilities to your code, you need to do several things
