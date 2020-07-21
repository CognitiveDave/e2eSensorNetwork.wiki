![](https://github.com/CognitiveDave/e2eSensorNetwork/blob/master/frontend/public/sensors.jpg)

## Hardware
There are various sensor devices used in this project.  Those are:-

1. Pimoroni Enviro boards ( X3)
1. Raspberry Pi Sensehat
1. Raspberry Pi Cameras X 3 standard Cameras
1. Infra-red Cameras X 2 - Raspberry Pi

## Software
All the devices are using Python, with Pika, to communicate with the controller over RabbitMq.  The Cameras are using the Linux Motion library and store content on an SMB share hosted on the controller device.  Motion logs are also saved to the SMB share.