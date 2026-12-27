# Mini-Drone

This is a Mini Drone powered by a STM32 F4 flight controller along with laser sensors and bluetooth module so that it can be controlled by a phone with throttles, and exact hover measurements. I chose to do the Bluetooth method instead of an actual controller which costs like 20 dollars more.

# The Reason

Now this is my first working moving project I am going to be designing and hopefully building in the near future with a grant. This also might be a part of my science fair project, which I will showcase at my school, but with a little addition. Instead of just showcasing the drone, I will be comparing two variables together: the center of gravity measurement as a dependent variable and the motor PWM graph as the independent one. 

The graph will be shown on the phone screen live when the drone is moving so we can change the direction of the battery, which is on the top, maybe with a rubber band or idk something else so it's more secure. Pretty excited about this project, trying to make it as simple and as cheap as possible :)

# The Functionality

• Power: One small 3.7V LiPo battery plugs straight into the F4DC flight controller. The board sends battery power directly to the four motors and steps up a clean 5V line to run the Bluetooth module and laser sensor.

• Flying From an iPhone: Instead of a big physical remote, an AT-09 Bluetooth module connects the drone to a custom web page (drone_controller.html) on an iPhone. Moving the on-screen joysticks or tapping buttons (ARM, LASER HOLD, KILL, LAND/TAKEOFF) sends commands to the drone 40 times a second.

• Keeping It Balanced: The F4DC flight controller acts as the brain. Its built-in motion sensors feel if the drone starts tilting or drifting, and it automatically speeds up or slows down each of the four motors to keep it level in the air; now that's why I chose the F4 instead of creating a flight controller myself, which would have made it only a bit more complicated but also cheaper cause I would only need an ESP32-C3 mini along with MOSFETs and drivers, but this makes it a bit simpler and ensures that the drone can fly easily. 

• One-Button Laser Hover: A tiny VL53L0X laser sensor underneath the drone points at the floor to measure exact height in millimeters. Pressing Laser Hold on the phone locks the drone at that exact height automatically.

• Live Graphs & Data: While the drone flies, it sends live numbers back to the iPhone over Bluetooth. The screen graphs how hard the front and back motors are working so that it can be shown as a research project. 

# The CAD

<img width="802" height="577" alt="image" src="https://github.com/user-attachments/assets/fb1de382-2ac9-43e8-beee-7a8cb3e0fe0d" />

<img width="1126" height="747" alt="image" src="https://github.com/user-attachments/assets/c730f4db-3f5f-44d5-8ce7-6f31ce998524" />

<img width="1115" height="697" alt="image" src="https://github.com/user-attachments/assets/b5ff5d5f-cefd-4c9f-8384-505c5fec1e98" />

# PCB and Wiring

<img width="777" height="630" alt="image" src="https://github.com/user-attachments/assets/27691c91-5be3-48bc-b1dd-0ecd44fc7260" />

<img width="781" height="547" alt="image" src="https://github.com/user-attachments/assets/e5a25387-e06f-4b44-95f9-72674c757678" />

<img width="1112" height="660" alt="image" src="https://github.com/user-attachments/assets/7b8886e9-852d-4eb3-9bc6-1fe32b005606" />








