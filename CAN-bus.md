## What is Canbus?
CAN bus  is a communication protocol that allows multiple microcontrollers and devices to communicate with each other over a two-wire bus. It uses a message-based system where each message has a unique identifier, allowing devices to send and receive data.

## How it is used in this project

### Motor controller
data[0]: ON/OFF, 0 for ON, 0 for OFF <br/>
data[1]: Speed, Value between 0-255

### Brakes
data[0]: ON/OFF, 0 for no braking, 1 for braking