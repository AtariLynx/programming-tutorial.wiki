The Atari Lynx hardware with the original Mikey ROM has a specific startup procedure that requires encrypted headers to be present on the cartridge's content. The encryption process and its encryption keys are well-known at the moment. It is possible to create cartridges with new and old header styles that allow the Lynx hardware to load homebrew, post-Atari cartridges.

Before the reverse-engineering of the encryption process and the discovery of the public-private key pair, it was hard to get a custom game to run on the physical hardware. After the first discovered method to create custom cartridges, the creators of the BLL library included a way to upload game content to the Lynx over the ComLynx serial port. It is quite easy to include this upload capability in your own code. This article describes how this can be done.

## Overview of upload implementation
The upload facility is implemented in both BLL and the Lynx library for cc65. You can find the code in `upload.m65` for BLL and in `uploader.s` for cc65. The implementations are mostly the same and differ only in the way the interrupt routines are setup and handled.
The picture shows the overall setup, with some bias towards cc65 and assumes the TGI library is being used. 
![image](https://github.com/AtariLynx/ProgrammingTutorial/assets/5504642/c089b545-c7c9-4a93-9b0c-c2f29016d7e6)

In the Atari Lynx all interrupts are timer driven, with the exception of timer 4, which is a serial timer, where the interrupt trigger is driven by the arrival or sending of a byte in `SERDAT`.

Whenever an IRQ is triggered, the code execution will jump to the Interrupt Service Routine (ISR) located at the IRQ interrupt vector previously stored in `$FFFE` and `$FFFF`. The ISR will go through all registered IRQ handlers in order and also find the one for the uploader handler. This handler checks whether `INTSET` has timer 4 set. If not, it will return immediately. Otherwise, it is checking whether the recent data is a sequence of two magic bytes (`$81` and `$50` (or '`P`') to be precise). This will take at least two handlings of the serial interrupt, as only one byte is read per interrupt.

If the magic bytes have been received, the uploader handler passes execution to a different routine that will load and store the actual code of the program that is uploaded. Once this routine is entered, there is no going back. The original code is overwritten and state of the processor is changed, so a normal return is not possible. During receiving, interrupts are disabled, as everything is focused on loading, storing and finally executing the new code.

After the successful upload of the code it is executed. The code should do its own initialization preferably or rely on the already initialized hardware.