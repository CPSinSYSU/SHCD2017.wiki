files: <http://pan.baidu.com/s/1hsuv9SK>

Contact e-mail: zhangshy28@mail2.sysu.edu.cn

NAME          |ID
--------------|-------
Shiyuan Zhang(Leader)|14353399
Haien Zeng |14353378
Siming Li |14353146
Wenjie Lin |14353187
Fabin Liu |14353196
Xiaoning Zhu |14353437
Bingyao Huang |14353090
Zepiao Han |14353078
Feng Qi |14353253


## Report on LiDAR Driver
1. We fellow the steps on the wiki and finish the cmake of the given project.
2. Then we read the project carefully and modify the code of the velodyneDriver.
3. At last we find out the result of simulation as follows:
![result.jpg](http://i.imgur.com/MxQlUlF.jpg)

## Team1 Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance ##

Our group decide to measure the calibration factors about **distance**. We want to create our own application-specific point cloud tracking and plotting and/or storage scheme. And according to the **"USER'S MANUL AND RPOGRAMMING GUIDE"** there are several fundamental steps in this measurement scheme.

## Measurement scheme on LiDAR(HDL-32E)’s distance
![](http://chuantu.biz/t5/132/1499768285x2028777097.png)
We estimates the farthest distance for 80 ~ 100 m.
(1) Fixing the position and the height of radar, use a high around 1.5 m board as a reference for movement.
(2) Testing with precise measurements between 70 ~ 100 m, find the farthest position roughly.
(3) Testing with a more precision measurement nearby the farthest position, we use 0.5 m as an original accuracy, according to the actual situation to increase or decrease, maybe we will use the tapeline for measuring, but that may increase the error of the measurement, therefore we use the data “distance” returned by the radar.
(4) Finally, we will return to about the 60 m position from the farthest position, convenient us to deal with useful data effectively.
(5) We decided that the object useful measured with more than two data points returned, otherwise regarded as noise points.
Ps: We knew that at the distance of about 100 m the vertical accuracy is 100m*sin (1.33 °) = 0.73 m, so we decided about 1.5 m high of the board can be returned at least two data points.

## Result Analysis of Lidar Measurement
Our group mainly improve the updated code according the tips given by ta.

### (1) Use the filter： Reserves the points right in front of the horizontal direction to continue printing distance information effectively 
Horizontal filter: (245 ~ 255 degrees reserved is the right the points in front of the ladar)


![](http://i.imgur.com/aHa2vn7.png)

Vertical filter (update the ladar rays data after the number 23 packet to 0 degrees)

![](http://i.imgur.com/jTjUFKT.png)

### (2)	Label the distance in the viewer
We use the drawText function in the file named velodyneDraw, however, we have to finish the function with glutBitmapCharacter serve for linux.

![](http://chuantu.biz/t5/131/1499685031x2028777097.png)

### (3)	Label the moving box
We use the function named drawCircle, although this function can be used directly, there is not this function in velodyneDraw.h

![](http://chuantu.biz/t5/132/1499768512x2890191685.png)
### Final result

![](http://chuantu.biz/t5/131/1499685558x2890191685.png)

![](http://chuantu.biz/t5/131/1499685611x2890191685.png)

So, we can know that the farthest position is at 105m from the figure, however, we regard the data more than two positions as the useful data.

![](http://chuantu.biz/t5/132/1499768587x2890191685.png)

So, the final result is 95.26m. And if we assume the car is about 2m heigh, so the farthest horizontal distance is about 95.24m.


files: <http://pan.baidu.com/s/1hsuv9SK>


