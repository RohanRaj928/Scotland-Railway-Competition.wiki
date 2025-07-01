## What is Canbus?
CAN bus  is a communication protocol that allows multiple microcontrollers and devices to communicate with each other over a two-wire bus. It uses a message-based system where each message has a unique identifier, allowing devices to send and receive data.

## How it is used in this project

### Motors
**ID: 1** Turn motor on/off<br/>
data[0]: On/off. 0 for off, 1 for off<br/>
data[1]: speed. between 0-255

**ID: 2** Speed report (rpm)<br/>
data[0]: speed value, byte1<br/>
data[1]: speed value, byte2
> Rpm value must be split into two bytes, as the rpm may be greater than 255.


### Brakes
**ID: 3**Turn brakes on/off<br/>
data[0]: On/off. 0 for off, 1 for off<br/>

