MXCuBE3 is the latest version of the data acquisition software MXCuBE. It is developed as a web application and runs in any recent browser. The application is built using standard web technologies and does not require any third party plugins to be installed in order to function. Being a web application, it's naturally divided into a server and client part. The communication between the client and server are made using HTTP/HTTPS and web-sockets. It's strongly recommended to use HTTPS, SSL/TLS encrypted HTTP. The traffic passes through the conventional HTTP/HTTPS ports minimizing the need for special firewall or proxy settings to get the application to work.

<img align="center" src="http://mxcube3.esrf.fr/img/client-server.png" width=400>

## Running MXCuBE3

The application is started by issuing the following commands:

******************
Running the server
******************

.. code-block:: bash

   python mxcube3-server -r test/HardwareObjectsMockup.xml

.. code-block:: bash
2018-07-09 11:41:56,208 |queue_exec|INFO   | Module load, probably application start
2018-07-09 11:41:56,208 |INFO   | Module load, probably application start
2018-07-09 11:41:56,338 |HWR    |INFO   | initializing camera object

.
.
.

2018-07-09 11:41:56,503 |HWR    |INFO   | Registering function Native.queue_update_result as XML-RPC function queue_update_result
2018-07-09 11:41:56,507 |HWR    |INFO   | Coult not initialize video from /dev/video1, error was: Cannot open video device /dev/video1, path do not exist. Make sure that the v4l2loopback kernel module is loaded (modprobe v4l2loopback). Falling back to MJPEG.
2018-07-09 11:41:56,508 |HWR    |INFO   | MXCuBE 3 initialized, it took 0.4 seconds


*************
Running client
*************

.. code-block:: bash

   npm install

And then, run webpack in development mode:

.. code-block:: bash

   npm start

And finally, open a web browser a go to http://localhost:8090. 

