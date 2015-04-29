The aim of this tutorial is to explain how to reproduce the demo you can see here:
[![Romeo Grasping a box]( http://img.youtube.com/vi/TgpLfgFSca8/0.jpg)](http://www.youtube.com/watch?v=TgpLfgFSca8)

# Summary: 
1. Detect a box using color information and track it controlling the head and the eye
2. Once the box is on the table Romeo try to localize the position of the box to initialize the model based tracker.
3. Image-based visual servoing to see the box on the right of the image
4. Open-loop motion of the arm to get close to the box using the odometry
5. QR-code automatically detected and computation pose 
6. Grasping phase:
 - Image-based visual servoing controlling the head to center the the qr-code and the box
 - Position-based visual servoing to approach the arm to the box
 - Grasping box
7. Image-based visual servoing controlling the head to track the the qr-code (the hand)
8. Romeo raise the head looking for an human. Once a face is detected a image-based visual servoing start to track the face
9. Romeo delivers the box to the human


# Guide
Now will we show you step by step how to reproduce the demo.

## 1. Software installation:
Tested on Ubuntu 14.04.
We will need:
* **ViSP**: Installation from source following [this](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-install-ubuntu.html) tutorial.
* **C++ SDK from Aldebaran**: follow instructions [here](http://jokla.me/install-sdk-c-naoqi/).
* **Visp_naoqi:** installation guide [here](http://jokla.me/visp_naoqi/)
* **RomeoTk:** see instruction to build [here](https://github.com/lagadic/romeo_tk) 

## 2. QR-Code
We need the QR-Code to compute the position of the hand with respect to the camera. We need to place the QR-code on the hand and to compute the transformation matrix between it and the last joint frame (WristRoll). To do this we can use another QR-code as reference.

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

### Calibration Hand QR-Codes
What we need is the transformation between the last joint WristRoll and the QR-Code. Note that the following procedure is similar for both arms. We use an external camera mounted on a tripod looking at the two QR-Codes.
* Move the arm in zero position using Choregraphe
* Print the QR-Code `LArm_ref_pose` and place it in a convenient position as in the picture: we tried to place it near the wrist in order to be able to estimate the transform matrix between the frame WristRoll and `LArm_ref_pose`. In the left arm case we have a positive translation along the y-axis of the `LArm_ref_pose` frame (around 0.055m) and a rotation of 90 degree around the `LArm_ref_pose` x-axis. In the right arm case we have a negative translation along the y-axis of the `LArm_ref_pose` frame (around 0.055m) and a rotation of -90 degree around the `LArm_ref_pose` x-axis.
* Now we can run the application called `pose_from_2_qrcode`, with no additional argument if you are using the left arm, adding "--right-arm" otherwise (see options running ./pose_from_2_qrcode --help). This example is working with a firewire camera (see [ViSP grabber](http://www.irisa.fr/lagadic/visp/documentation/visp-2.10.0/tutorial-grabber.html) to have more information or if you want to use another kind of camera).
* Now we can set the external camera in a convenient position: we have to see the two QR-Code (see pictures as reference, that show the views from the external camera in both cases).
* If the algorithm is it not able to detect the QR-Code, move the camera finding a good position. You could need an external light to help the detection.
* When both and are detected we can click to save the transformation between the WristRoll and the QR-Code on the hand. A file called `transformation.xml` will be created in the working directory. It will contain a new homogeneous matrix called `qrcode_M_e_RArm` or `qrcode_M_e_LArm` depending with which arm you are using.
* If the result seems coherent we can copy the homogeneous matrix into the `file data/transformation.txt`. If there is already an homogeneous matrix called with the same name, replace it (do a backup before if you prefer). 

# GUIDE IN CONSTRUCTION:


 

b) BOX:
1) You need a box that Romeo can grasp.
2) We use the Model base tracker to track and compute the position of the box w.r.t the camera. http://www.irisa.frb) BOX:/lagadic/visp/documentation/visp-2.10.0/tutorial-tracking-mb.html
3) Once you have found the box we have to create the model of it (define points and dimension)
4) You will find the files to model the box here : romeo_tk/data/milkbox
5) Reading the tutorial in point 2) and seeing the files at point 4) it should be easy to create the model of your box
6) You will need to run the demo setting the option --model <path to mbt cao model>. So the program will load your box model and not ours.

c) Calibration  Extrinsic parameters of the camera:
With the algorithm /visp_naoqi/tools/calibration/camera_calibration_ext we want to estimate the pose of the camera w.r.t. the last joint. 
Maybe you can use our parameters. It should work. Otherwise ask me and I will explain to you how to do it.

d) Calibration Intrinsic parameter:
It is the position of the camera w.r.t the last joint. We used an algorithm to estimate this parameters.
You have to print this chessboard.
You can start using our parameters, the camera should be similar but after you need to calibrate the camera.

e) Learning desired open loop position of the Arm
We compute the position of the object w.r.t the camera, we place the arm near the object. When the qr-code will be detected we can save the position of the Arm w.r.t the position of the object.
to do it 
- Go in your build folder:
cd /romeo_tk/build-toolchain_romeo 
- run the programm:
./sdk/bin/grasp_tea_mbt --learn-open-loop-position


d) Learning desired position of the Hand for grasping
We have to put the arm near the object such that just closing the hand the object can be grasped. 
- Go in your build folder:
cd /romeo_tk/build-toolchain_romeo 
- run the programm:
./sdk/bin/grasp_tea_mbt --learn-grasp-position