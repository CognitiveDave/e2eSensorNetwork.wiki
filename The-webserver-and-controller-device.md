![](https://github.com/CognitiveDave/e2eSensorNetwork/blob/master/frontend/public/controller.JPG)

## Hardware
The Web Server and Controller for this project is shown in the picture (above). The device is a kit which was purchased from [Geekworm](https://geekworm.com/collections/raspberry-pi/products/raspberry-pi-4-model-b-x857-msata-ssd-shield-metal-case-x735-power-management-board-dc-5v-4a-power-supply-kit) and required some self-assembly.  You can see the individual components in the image from geekworm blow.

![](https://github.com/CognitiveDave/e2eSensorNetwork/blob/master/frontend/public/web_components.PNG)

In addition, I have installed a mSata storage device with 480gig 

![](https://github.com/CognitiveDave/e2eSensorNetwork/blob/master/frontend/public/mSata.PNG)

There are no particular customizations or additional components.  Just bought the kit and put it together.  Worked out of the BOX!

## Software
The Software is, naturally, a completely different story. I can provide the following summary:-

* The core OS is Pi-OS;
* I had to upgrade the Bios and Boot files to boot from USB
* I installed Redis database
* Microsoft Code - 'Headmelted' 
* Python3 comes installed
* Pika library is required to interact with RabbitMQ
* Installed RabbitMQ server
* Installed uWSGI web server
* Installed Nginx web for load balancing and reverse proxy

I use a combination of Python files and services (systemd) to run each task. There is a small bit of configuration to define the Nginx site, the uWGSI services, and the Python Flask application which provides API services.
