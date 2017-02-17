Two firmware features are data streaming and directionality. Communication with the board takes place over UART, so we can stream large chunks of data. But how do you select the right LEDs to use in your transmission without large overhead in the stream?

The answer is SLIP.

The Serial Line Internet Protocol is a mechanism for data streaming in frames, allowing commands through special characters. Each data stream has a start and an end indicated by a special character, 0xC0 in hexadecimal. This character breaks the stream into frames, and allows us to set the direction between frames. The 0xC0 frame character is also transmitted over vlc to signal a new frame, which makes processing in the stack easier.

An example: you want to send "Hello" to board 2, located at an angle of 90 degrees. This means that we should use LED 3,4 and 5. LED selection happens by setting bits to 1 or 0, and there are three bytes for that. LED8_1 contains the mask bits with the most significant bit as LED 8 and the least significant bit as 1. Because we select LED 3, 4 and 5, the mask byte becomes 00011100, or 0x1C in hex.

The UART command then becomes: 0xC0 0x1C 0x00 0x00 [Hello in hex] 0xC0.
Special characters

Pretty right? Yes, but there is a downside: what if 0xC0 occurs in our data?? We then signal that our frame finished but we still have data left?
To solve this problem we need special characters. In SLIP, the special character is always indicated by two bytes. The first is a signal character indicating that a special character follows, in SLIP this is 0xDB. The downside of this is that we also need to replace 0xDB in the data.

If we have 0xC0 we need to replace it with 0xDB 0XDC, and if we have 0xDB in the data we replace it with 0xDB 0xDD.

Do not forget to do the reverse mapping on received data.
Summarizing SLIP

A frame looks like 0xC0 ............. 0xC0 with:

    The first three bytes indicating the direction (these are not transmitted but absorbed by the hardware).
    If 0xCO occurs in data we replace it with 0xDB 0xDC.
    If 0xDB occurs in data we replace it with 0xDB 0xDD.

On data reception:

    If we received 0xC0 we start listening to the data.
    If we receive 0xDB we look for the next character which is special.
        0xDC will make the character 0xC0.
        0xDD will make the character 0xDB.
    We have a complete frame if we receive 0xC0 again.

Receiving data from the board

The receiver is constantly listening for incoming data, except if it is transmitting itself it stops temporary. Each time a byte is decoded it will send it over UART immediately.

To indicate on which channel the data was received, the board sends 1 byte containing 4 bits for medium information and 4 for the channel that received the data. The next byte is the received data.

If you want to see how all the communication works, please look at the Network Stack, PhysicalLayer.cpp, functions void PhysicalLayer::processSerialData(void) and WriteResult PhysicalLayer::write(Message * msg, Angle startangle, Angle endangle).