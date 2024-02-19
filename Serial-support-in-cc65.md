Serial support in cc65 is a set of libraries with generic functions to perform serial communication. The libraries are implemented specifically for a variety of devices, such as the Apple II, Atmos and Commodore 64. The library is also available for the Atari Lynx and includes most of the functionality available. 
The serial support includes:
* Loading and unloading serial drivers from the device
* (Un)installing a specific serial driver
* Opening and closing a port for serial communication
* Reading and writing single bytes to the port (referred to as get and put)

# Opening a serial port
Before you can start sending or receiving bytes across the ComLynx serial port, the communication stack needs to be initialized. The Lynx does not require any loading and installation of drivers. It is simply a matter of opening the port. You do need to know how you want to communicate first. The connection details include the following:
* Number of bits per datagram 
* Use a stop bit in transmission
* Parity bit behavior
* Baud rate
* Handshake behavior

The Lynx has a number of fixed or required elements. For example, the datagram is always 11 bits, consisting of the start bit, 8 bits of data, a parity bit and a stop bit. This cannot be changed. The only choice is what the state of the parity bit is, based on the parity calculation of Odd and Even, or the static value of Mark and Space. 

The cc65 serial library offers a structure `ser_params` that contains these values in a single memory unit
```C
struct ser_params {
    unsigned char       baudrate;       /* Baudrate */
    unsigned char       databits;       /* Number of data bits */
    unsigned char       stopbits;       /* Number of stop bits */
    unsigned char       parity;         /* Parity setting */
    unsigned char       handshake;      /* Type of handshake to use */
};
```
The following baud rates in cc65 are all recognized rates across the various hardware configurations:
45.5, 50, 56.875, 75, 110, 134.5, 150, 300, 600, 1200, 1800, 2400, 3600, 4800, 7200, 9600, 19200, 31250, 38400, 57600, 62500, 115200, 230400.
Each serial library for a particular device implements the relevant and possible baud rates for it. Out of the available baud rates, the Lynx supports these:
300, 600, 1200, 1800, 2400, 4800, 9600, 31250 and 62500. Out of these the rates of `9600` and `62500` are the most common.


```C
struct ser_params params = {
  SER_BAUD_9600,
  SER_BITS_8, // Only 8 bits are supported
  SER_STOP_1, // Must be 1 stop bit
  SER_PAR_EVEN, // SER_PAR_NONE is not allowed
  SER_HS_SW // No handshake support
};
```
