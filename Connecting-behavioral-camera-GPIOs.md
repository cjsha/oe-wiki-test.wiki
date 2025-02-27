Cameras suitable for experimental setups have GPIO (General Purpose Input/Output) functionality. They can be called industrial cameras, machine vision cameras, and behavioral cameras. They are different from webcams.

The frames from the camera are acquired by the camera acquisition software (camera manufacturer software, Bonsai, or others) via USB or ethernet.
The GPIO functionality allows two important functions in experimental setups:
1. Time-align each frame that was acquired by the camera with another data stream being acquired in an acquisition system (e.g. neuronal activity).
2. Control the camera operation with external hardwre to start and stop at specific times (e.g. record for a set amount of time every few hours).

In a simple one-camera setup, you might only need time-alignment, and you can do that by setting up a sync output line from the camera indicating when each frame started to be exposed.
You might also want to start and stop camera acquisition only in specific epochs of interest by using a trigger input line from external hardware (e.g. a behavioral control system or a microcontroller) to the camera. 
In more complex setups, many cameras can be connected to one trigger line, and each frame triggered individually. Acquiring the trigger line would preclude the need to additionally set up a sync output line.

This guide shows how to configure a camera to send out TTLs as a sync output line and receive TTLs for a trigger input line. The guide does not go into configuration settings for the imaging data, nor how to configure a data acquisition system to log the data or external hardware to send a digital trigger to the camera. The camera used in the example is the FLIR Blackfly S BFS-U3-13Y3C.

# Identify the GPIO pins in the specifications for the camera manufacturer

The GPIO specifications will typically relate what physical pins can be used for each funcitonality and which software line is assigned to them.

![image](https://github.com/user-attachments/assets/5971580b-084c-4907-a1fd-ccc92512495c)

Identify which lines you are going to use for each functionality. Some lines can be configured as input or output, while others are of a set type.
In this example, we can use:
- line 2, configured as an output. It says "Non-isolated I/O" so it could be used either as input or output, besides it's other functionalities.
- line 3, which can be used as input. It says "Non-isolated input" so it can only be used as an input, besides it's other functionalities.
- the ground for both of these lines is GND, because they are non-isolated lines.

_Lines can be opto-isolated or not, but the corresponding opto-isolated or non-isolated ground need to be used. Non-isolated lines have shorter propagation delays, but are more susceptible to electromagnetic interference._

# Connect the camera GPIO pins to connectors that mate with the external hardware.

Camera manufacturers will provide the GPIO cable that mates with the GPIO connector on the back of the camera.
You have to connect the wires at the other end of this cable to a connector suitable to wherever you will plug it in, matching the colors to the corresponding lines. Some typical connectors are:
- connecting to a screw-terminal to BNC adapter (center pin for line, sheath for ground)
- soldering to a BNC (center pin for line, sheath for ground)
- no connector at all, if the wire ends will go directly into the corresponding wire-access terminals

## Connect the camera output and ground to a connector suitable for the data acquisition system digital input

In this example, since we will configure line 2 as output and this is pin number 3, we have to connect the red wire and its corresponding ground which is pin number 6 (brown wire) to a suitable connector.

_Opto-isolated lines need a pull-up resistor. Refer to the camera's operating manual for more information._

## Connect the camera input and ground to a cable suitable for the external hardware digital output

In this example, since we will configure line 3 as input and this is pin number 1, we have to connect the green wire and its corresponding ground which is pin number 6 (brown wire) to a suitable connector.

_Opto-isolated lines need a pull-up resistor. Refer to the camera's operating manual for more information._

# Configure the sync output line and desired functionality

Ensure that:
- the appropriate line is selected for configuration (in this example, line 2)
- that line's mode is set to Output

![image](https://github.com/user-attachments/assets/797e5531-a1a6-4a96-a042-2fe636c3985a)

Depending on what you need, set:
- the line source to ExposureActive so that the line HIGH indicates that a frame is being exposed

![image](https://github.com/user-attachments/assets/c12891ee-9f18-428f-a0a3-2de2d186949f)

# Configure the trigger input line and desired functionality

Ensure that:
- the appropriate line is selected for configuration (in this example, line 3)
- that line's mode is set to Input

![image](https://github.com/user-attachments/assets/96e87cc5-00c1-46ce-8d28-6756b1eea15a)

The trigger functionality will interplay with the acquisition settings. Setting Acquisition Mode: Continuous allows you to control when frames are aquired. In Acquisition Mode: SingleFrame, you will have to restart acquisition (click play in the camera acquisition software) in order to grab another frame.

Depending on what you need, set:
- the trigger selector to start the frame acquisition (in this example, Frame Start)
- the trigger mode to On
- the trigger source to the input line (in this example, line 3)
- the trigger activation to the desired functionality (in this example, Level High so that the camera is acquiring all the time the trigger line is HIGH, or Rising Edge if you want to acquire one frame every time a rising edge is detected on the trigger line).

![image](https://github.com/user-attachments/assets/fed949aa-6ffc-4123-8709-d696d8957e09)

or

![image](https://github.com/user-attachments/assets/f90e1e9b-653d-4eab-acb3-36fcbb4c0ce0)

Remember you have to start acquisition (press play) in the camera acquisition software (either the camera's own software or Bonsai) for the trigger lines to work.

# Save the configuration

Take screenshots to document the settings you used.
Camera software usually lets you save this configuration as a User set so you can upload it to the camera another time.
The settings will stay configured on the camera, so you can configure the camera with the manufacturer's own software and then use it with different image acquisition software (e.g. Bonsai).

# Test your setup

Test the sync out line by starting camera acquisition and acquiring the TTLs in your data acquisition system. The events should be regular and match the camera's frame rate. If Exposure time is being automatically adjusted, then the TTLs will not be regular.
Test the trigger line by running the camera acquisition software and using external hardware to trigger the start and end of the acquisition.
