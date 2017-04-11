- Some students feel confused about the parameters in the project and ask for help. So I make a summary here.

- In file velodyneDriver.cpp:

![parameters](https://raw.githubusercontent.com/RH-Song/Images/master/para.png) 

If you want to know the thing about "shot_t", you can find it in velodyneDataStruct.h:

![shot_t](https://raw.githubusercontent.com/RH-Song/Images/master/datastruct.png)

- More details about theta & ctheta, you can find them the velodyneDriver.cpp:

![theta](https://raw.githubusercontent.com/RH-Song/Images/master/theta.png)

- About the offsetCorrection.
You can find the OffsetCorrections which are used to calibrate the Lidar data in velodyneDriver.cpp:
![offset1](https://raw.githubusercontent.com/RH-Song/Images/master/offset.png)

If you are interested in it, you can also find more details in velodyneDriver.cpp. And you can start from here:
![offset2](https://raw.githubusercontent.com/RH-Song/Images/master/offset2.png)

- Why should we do the calibration? 
As you can imagine, 32 laser transmitters are not placed at one point in Lidar. But we wanted to translate them to the coordinate origin. That's why we wanted the calibration.