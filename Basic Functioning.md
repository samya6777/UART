# UART
Understanding UART Transmitter and Receiver
The UART transmitter converts parallel data into serial data, while the UART receiver converts serial data back into parallel data.

UART Transmitter
The UART transmitter consists of the following components:

Data register: holds the parallel data to be transmitted
Shift register: shifts the data out serially
Control logic: generates the control signals for the transmitter

The UART transmitter operates as follows:

The data register is loaded with the parallel data to be transmitted.
The control logic generates a start bit and appends it to the data.
The shift register shifts the data out serially, starting with the least significant bit (LSB).
The control logic generates a parity bit (if required) and appends it to the data.
The control logic generates stop bits and appends them to the data.

UART Receiver
The UART receiver consists of the following components:

Shift register: shifts the serial data in
Data register: holds the received parallel data
Control logic: generates the control signals for the receiver

The UART receiver operates as follows:

The receiver detects the start bit and synchronizes with the transmitter.
The shift register shifts the serial data in, starting with the LSB.
The control logic checks the parity bit (if required) and verifies the data integrity.
The control logic checks the stop bits and verifies the end of the frame.
The received parallel data is loaded into the data register.
