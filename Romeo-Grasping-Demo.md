The aim of this tutorial is to explain how to reproduce the grasping demo shown the next videos (click to on the picture to watch it):

## Grasping a box
[![Romeo Grasping a box]( https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/close_loop_position.png)](http://www.youtube.com/watch?v=TgpLfgFSca8)
## Grasping a can
[![Romeo Grasping a can]( http://img.youtube.com/vi/6yB5pQm4s_c/maxresdefault.jpg)](https://www.youtube.com/watch?v=6yB5pQm4s_c)

# Summary
Description of the demo step by step:
1. Romeo detects a box using color information and track it controlling the head and an eye.
2. Once the box is on the table Romeo try to localize the pose of the box to initialize the model based tracker.
3. Image-based visual servoing to see the box on the right part of the image
4. Open-loop motion of the arm to get close to the box using the odometry
5. QR-Code automatically detected and computation pose  
6. Grasping phase:
 - Image-based visual servoing controlling the head to center the the QR-Code and the center of the box
 - Pose-Based visual servoing to approach the arm to the box
 - Grasping box
7. Image-based visual servoing controlling the head to track the the qr-code (the hand)
8. Romeo raises the head looking for an human. Once a face is detected a image-based visual servoing start to track the face
9. Romeo delivers the box to the human


# Guide
Now will we show to you step by step how to reproduce the demo.

## 1. Software installation:
Tested on Ubuntu 14.04.
We will need:
* **ViSP**: Installation from source following [this](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-install-ubuntu.html) tutorial.
* **C++ SDK from Aldebaran**: follow instructions [here](http://jokla.me/robotics/install-sdk-c-naoqi/).
* **Visp_naoqi:** installation guide [here](http://jokla.me/software/visp_naoqi/)
* **RomeoTk:** see instruction to build [here](https://github.com/lagadic/romeo_tk) 

## 2. QR-Code
We need the QR-Code to estimate the pose of the hand with respect to the camera. We need to place the QR-code on the hand and to compute the transformation matrix between it and the last joint frame (WristRoll). To do this we can use another QR-code as reference.

Left arm case:
![calibration_Lhand](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/calibration_Lhand.png)

Right arm case:
![calibration_Rhand](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/calibration_Rhand.png)

1. Download and print the QR-Codes. Once printed check if they have the right dimension. 
 * [Left hand QR-Code](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/QR-Code/qrcode_romeo_left_arm.png) : `romeo_left_arm` as message. Print with dimension 4.5x4.5cm.
 * [Right hand QR-Code](https://github.com/lagadic/romeo_tk/blob/master/data/doc/QR-Code/qrcode_romeo_right_arm.svg) : `romeo_right_arm` as message. Print with dimension 4.5x4.5cm.
 * [Reference QR-Code](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/QR-Code/LArm_ref_pose.png) : `LArm_ref_pose` as message. Print with dimension 3.5x3.5cm.
2. First of all cut out the QR-Codes (leave a margin about 3mm in each border) and glue the each clipped QR-Code on a thicker cardstock of the same dimension.
3. Now we have to make the support for the hand QR-Code. The hand QR-Code must be well fixed on the hand and has to be well visible from the camera. It has to have a good orientation with respect to the camera, otherwise the detection will be difficult. We can try to place it such that during the visual servoing it is perpendicular to the camera (in the best case).

This is how we create the support for the QR-Code:
![support-QR-Code](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/Instruction_support_qr_code_Romeo.png)

You need to create a rectangle cutting a cardstock and to bend it (in our case at 5cm from the bottom). After we can create two identical triangles and place them between the two parts of the rectangle in order to fix the angle (you can use tape). 
After this you can fix the support on the hand:
![support1-QR-Code](https://raw.githubusercontent.com/lagadic/romeo_tk/51c091970aca0af216d48756c9bf82b874f650e7/data/doc/how-to/qrcode_support.jpg )

![support2-QR-Code](https://raw.githubusercontent.com/lagadic/romeo_tk/51c091970aca0af216d48756c9bf82b874f650e7/data/doc/how-to/qrcode_support1.jpg )

Now that we have the support well placed on the hand we can glue the QR-Code. In order to be coherent with our disposition, place it with the same orientation of the the picture above: [right arm](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/calibration_Lhand.png) and [left arm](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/calibration_Rhand.png) .

Repeat the same process to add the support to the other hand. The QR-Codes must have the same orientation.

### Calibration Hand QR-Codes
What we need is the transformation between the last joint WristRoll and the QR-Code. Note that the following procedure is similar for both arms. We use an external camera mounted on a tripod looking at the two QR-Codes.
* Move the arm in zero position using Choregraphe
* Print the QR-Code `LArm_ref_pose` and place it in a convenient position as in the picture: we tried to place it near the wrist in order to be able to estimate the transform matrix between the frame WristRoll and `LArm_ref_pose`. In the left arm case we have a positive translation along the y-axis of the `LArm_ref_pose` frame (around 0.055m) and a rotation of 90 degree around the `LArm_ref_pose` x-axis. In the right arm case we have a negative translation along the y-axis of the `LArm_ref_pose` frame (around 0.055m) and a rotation of -90 degree around the `LArm_ref_pose` x-axis.
* Now we can run the application called `pose_from_2_qrcode`, with no additional argument if you are using the left arm, adding "--right-arm" otherwise (see options running ./pose_from_2_qrcode --help). This example is working with a firewire camera (see [ViSP grabber](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-grabber.html) to have more information or if you want to use another kind of camera).
* Now we can set the external camera in a convenient position: we have to see the two QR-Code (see pictures as reference, that show the views from the external camera in both cases).
* If the algorithm is it not able to detect the QR-Code, move the camera finding a good position. You could need an external light to help the detection.
* When both and are detected we can click to save the transformation between the WristRoll and the QR-Code on the hand. A file called `transformation.xml` will be created in the working directory. It will contain a new homogeneous matrix called `qrcode_M_e_RArm` or `qrcode_M_e_LArm` depending with which arm you are using.
* If the result seems coherent we can copy the homogeneous matrix into the `file data/transformation.txt`. If there is already an homogeneous matrix called with the same name, replace it (do a backup before if you prefer). 

## 3. Box Model
* We use the [Model base tracker](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-tracking-mb.html) provide by ViSP to track and compute the pose of the box w.r.t the camera.
* You need a box that Romeo can grasp.
* Once you have found the box we have to create the model (define points and dimension)
* To have an example: you can find the files that describe our boxes here: `romeo_tk/data/objects/tabascobox/model`
* Follow [this guide](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-tracking-mb.html#tracking_model) to create the files that describe your box. 
* Create a new folder in `romeo_tk/data/objects` with the name of the box and maintain the structure of the folders and files.
6) You will need to run the demo setting the option --model <path to mbt cao model>. So the program will load your box model and not ours.

## 4. Calibration parameters of the camera:
### Calibration Intrinsic parameter:
* You can calibrate the camera using the application `camera_calibration` in visp_naoqi.
* Modify the int argument of the function `g.setCamera(2);` to set the camera we want to calibrate. 
 * 0: CameraLeft;
 * 1: CameraRight;
 * 2: CameraLeftEye
 * 3: CameraRightEye 

* Run the application:

`./sdk/bin/camera_calibration ../tools/calibration/default-circles.cfg` if you are using a symmetrical circle pattern or
`./sdk/bin/camera_calibration ../tools/calibration/default-chessboard.cfg` if you are using a black and white chessboard.

NB: Check if the parameters in the file .cfg you are using are coherent with your grid. [This](http://www.irisa.fr/lagadic/visp/code/grid2d.pdf) grid is the correct one using the file default-circles.cfg

Go [here](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-calibration.html) to have more info.

 
## 5. Learning desired open and close loop position of the arm
### Open loop position
![Openpositionhand](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/open_loop_position.jpg)
This transformation matrix describe the position that the hand has to reach when it approach the box in open loop, before to start the visual servoing. 
We initialize the tracker of the box, we place manually the arm near the object (we can remove the stiffness). When the qr-code will is detected we can save the pose of the Arm w.r.t the pose of the object.

* Go in your build folder:
`cd /romeo_tk/build-toolchain_romeo` 
* If you are using the left arm run the program:
`./sdk/bin/graspbox_bh --learn-open-loop-position`
* If you are using the right arm run the program:
`./sdk/bin/graspbox_bh --learn-open-loop-position --rarm --Reye`

A XML file named `grasping_pose.xml` will be create in the folder '/tmp/your_username'. You have to copy the desired homogeneous matrix in `/romeo_tk/data/objects/namebox/grasping/RArm/grasping_pose.xml` (for the right arm) or `/romeo_tk/data/objects/namebox/grasping/LArm/grasping_pose.xml` (for the left arm).

Name case left arm: oMh_open_loop_CameraLeftEye
Name case right arm: oMh_open_loop_CameraRightEye

### Closed-loop position
![closeloophandposition](https://raw.githubusercontent.com/lagadic/romeo_tk/master/data/doc/how-to/close_loop_position.png)
This transformation matrix describe the position that the hand has to reach at the end of the visual servoing. We have to put manually the arm (also here you can remove the stiffness) near the object such that  the object can be grasped just closing the hand. 

* Go in your build folder:
`cd /romeo_tk/build-toolchain_romeo` 
* If you are using the left arm run the program:
`./sdk/bin/graspbox_bh  --learn-grasp-position`
* If you are using the right arm run the program:
`./sdk/bin/graspbox_bh  --learn-grasp-position --rarm --Reye`

A XML file named `grasping_pose.xml` will be create in the folder '/tmp/your_username'. You have to copy the desired homogeneous matrix in `/romeo_tk/data/objects/namebox/grasping/RArm/grasping_pose.xml` (for the right arm) or `/romeo_tk/data/objects/namebox/grasping/LArm/grasping_pose.xml` (for the left arm).

Name case left arm: oMh_close_loop_CameraLeftEye
Name case right arm: oMh_close_loop_CameraRightEye

## 6. Learn color box
We want to detect a box using the color information. To do that the box has to have an uniform color at least on one face. With this procedure we will find the good range of the HSV values of our color, and same them in a text file. If you check the file '/data/objects/tabascobox/color/tabascoboxHSV.txt' you will find the information about the color:

`tabascobox 0 19 179 255 152 255`

that correspond to:

`namebox Hmin Hmax Smin Smax Vmin Vmax`

Now we can run the application called `tracking_box_color` with the instruction:

`tracking_box_color --learn-color --object_name 1 <namebox>`

For example for the redbox we will run:

`tracking_box_color --learn-color --object_name 1 redbox`

Four windows will appear on the screen:
1. Visp Viewer
2. HSV Image
3. Threshold Image
4. Sliders with HSV range values

We have to move the sliders till we are happy with the detection: we should see one white object on the threshold image corresponding to the position of the object to the image. In the ViSP viewer we should see the result of the detection: only one red rectangle containing the object. During this process try move the object, to take into account all the different condition of illumination on it. Moreover make sure that in the background you don't have anything with a similar color.     
 
Click on the image to see the procedure (youtube video):
[![learning color](http://img.youtube.com/vi/khIY9_jBD9M/0.jpg)](http://www.youtube.com/watch?v=khIY9_jBD9M)

When are you satisfied with the result click on the ViSP viewer with the right click. A text file named `redboxHSV.txt` will be created in you current directory. Now you have to copy this file (keeping the same name) in the folder:
'/data/objects/redbox/color'.

You can test the result running:
`tracking_box_color --object_name 1 redbox`

Romeo will track the box with the head and the left eye (the right one is mirrored), as at the beginning of the video of the demo.

## Run the demo
Now we are ready to run the whole demo:

If we want to grasp a box with the left arm (the LeftEyeCamera will be used):

`./sdk/bin/graspbox_bh --box-name <boxname>`

If we want to use the right arm (the RightEyeCamera will be used):

`./sdk/bin/graspbox_bh --rarm  --box-name <boxname>` 

If you want to skip the color tracking add the option
`--opt_no_color_tracking`
