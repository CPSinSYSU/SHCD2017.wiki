## Team Information
Contact e-mail: 3073260171@qq.com

NAME          |       |ID
--------------|-------|----------
Haichao Yang  | 杨海超 | 14353352
Haipeng zhong | 钟海鹏 | 14353423
Zimin Jiao    | 焦子鸣 | 14353120
Yixuan Luo    | 罗逸轩 | 14353227
Xiushun Lu    | 陆秀顺 | 14353222
Shenduo Zhou  | 邹审度 | 14353438
Junyv Zhou    | 周俊宇 | 14353430

## Report For LiDAR Driver
1. According to the experimental document configuration the environment.
2. Modify experimental code.
3. Code simulation.
4. Simulation results are shown below:
![lab1 result.jpg](https://raw.githubusercontent.com/Daniel19950520/shcd_pics/master/lab1%20result.jpg)

## Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance

### Introduction
For the parameters given by LiDAR, such as longest detectable distance, maximum detectable height and minimum accuracy, we need to re-perform the precise measurement in order to obtain the accurate parameters of the lidar. This will ensure the accuracy of results after the experiment. This time we will design a Lidar on the accuracy of some of the parameters of the program.

### Idea
Calculate elevation accuracy: LiDAR data is discrete data points. When scanning the external environment, select multiple feature points on a flat road and measure the elevation of the feature points as a known elevation point. Finally, compared with the experimental point elevation of the LiDAR elevation data interpolation, the elevation accuracy of the LiDAR data is recorded after the calibration.

Distance: adjust the corresponding height, the horizontal direction according to a certain angle to collect multiple data packets, and then the data package were modeled, the model and the actual measured distance comparison.When the error exceeds a certain range, we get the actual maximum distance accuracy.

Height: adjust the corresponding distance, the vertical direction according to a certain angle to collect multiple data packets, and then the data packet modeling, the model and the actual measurement of the height of the comparison. When the error exceeds a certain range, we get the actual maximum width accuracy.

### Reference
[1] Su Chunyan.Research on the Method of Multi-parameter System Error Calibration of Airborne LIDAR[D].Chang'an University,Xi'an,China.2015.


