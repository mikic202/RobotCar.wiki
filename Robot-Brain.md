Throughout the whole project, I used three different microcontrollers, and reasons for change will be described in each section. Those Controllers are:
- [Arduino](#arduino)
- [ESP32-WROVER-E CAM](#esp32-wrover-e-cam)
- [ESP-WROOM-32](#esp-wroom-32)
- [Raspberry Pi 5](#raspberry-pi-5)

### Arduino
I started the project by creating the robot using an Arduino microcontroller. The code that I created using this controller is stored in [this repository](https://github.com/mikic202/Arduino_projects). I decided to use this controller because I had it on hand and I could quickly start the project. To connect to the outside devices, I used the BLE module. The downside of doing that is the fact that Arduino libraries don't have full support for it. I was just reading data from it on the serial port. In combination with Bluetooth connection, it introduced some issues, main being the fact that reading endline without placing some key char is almoast impossible.

### ESP32-WROVER-E-CAM
After Arduino, I decided to switch to ESP32 controllers for a few reasons:
- I is most of the time more compact
- It has wifi and BLE connectivity built-in
- you can easily (relatively) convert to running on Python (it may be useful in the future)

But there are also some downsides:
- Most of the dev kits only have male pins
- It is a bit harder to power them without a USB cable (for less experienced users)

The particular module I chose was also capable of connecting to the camera, which can be useful in the future.

The first problem that I encountered was that files were not being written to the controller correctly. It appears that the flash mode for this particular module is dio, whereas the default mode for most software I used was qio.

Because of the male pins, I had to use more jumper wires to connect to other components (unfortunately, I didn't have female-to-female ones at the time, and it felt unnecessary to order just them). It was a minor inconvenience but it was really annoying at the time

### ESP-WROOM-32
I had to switch to this board because I destroyed the last board and this was the board I could obtain the quickest. This particular board uses dio flash mode. Unfortunately, it has the same downside as the previous board which is male exposed pins. Excluding the camera connector both esp32 boards are almost identical (from this project's point of view). In the future, I'm planning on replacing this board with a more powerful one or one with more features.

### Raspberry Pi 5

I intend to use this board for a few reasons:
- It is much more powerful than just microcontroller
- It can be easily accessed using SSH which eliminates the need to connect the robot to the computer each time I want to change something
- It has two camera connectors that can be useful in the future
- It is easier to use TensorFlow on this computer than it is on microcontroller
- Full version of ROS2 can be easily used on this computer 