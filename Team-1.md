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

## Data analysis
### filter: keep a few points in front of the horizontal direction, then continue to print valid distance information.
Horizontal filtering (keep 245~255 degrees)
![](http://i.imgur.com/aHa2vn7.png)

Vertical filtering (set last 23 data packet to 0)
![](http://i.imgur.com/jTjUFKT.png)

### Mark distance infomation in viewer
In file "velodyneDraw", we have a function called "drawText".
![](http://chuantu.biz/t5/131/1499685031x2028777097.png)

### Mark moving box
This depends on function "drawCircle", but we need to define it in .h file first before we use it. We set the furthest point as the center, and draw a circle with 5 radius to mark.
Final result:

![](http://chuantu.biz/t5/131/1499685558x2890191685.png)

![](http://chuantu.biz/t5/131/1499685611x2890191685.png)


files: <http://pan.baidu.com/s/1hsuv9SK>


