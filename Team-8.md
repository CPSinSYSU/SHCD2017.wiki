Contact e-mail: 1322439358@qq.com

| Name | Student ID |
| :-------------- | :------------ |
| GuoJiaxin（郭嘉欣） | 14353073 |
| ZhouYuanting（周元婷） | 14353434 |
| SunYinqing（孙饮清） | 14353274 |
| HuangJiewei（黄劼为） | 14353097 |
| ZhangYiran（张怡然） | 14353405 |
| ZhangXu（张栩） | 14353403 |
| LiZhongxu(李仲诩) | 14353160 |
| WanZhongsu（万忠苏） | 14353287 |

## Report on LiDAR Driver
1. We fellow the steps on the wiki and finish the cmake of the given project.
2. Then we read the project carefully and modify the code of the velodyneDriver.
3. At last we find out the result of simulation as follows:
![result.jpg](https://github.com/14353160lzx/src/blob/master/result.png)

## Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance
### we are going to verify the return distance of the lidar first:
1. We just put the lidar on something the simulate that it is on the car, then we put a blank on various direction of the lidar at a certain distance.
2. We compare the actual distance and the return distance of the lidar to for scheming. Change the distance for another      test.
3. Therefore, we get different deviation on positions around the lidar which would help us for data revise.
4. Finally, we find the longest distance for lidar precise detection to verify the lidar's effitive distance.
### The measure of lidar's return height is similar to the above:
1. We just put the lidar on something the simulate that it is on the car.
2. We put the blank on different altitude this time and repeat collect the data on differert direction.
### As for the size of the block:
1. We fix the feature of distance on step 1 first
2. With the angle of rotations and the distance dected, we can compute the scale of the object.
3. To insure there aren't others factor, that should be taken into consideration, we compare the result with actual data for farther verification.
### At last we shall also find out the inflence of different materials:
1. We use different sorts of blanks for the first step test.
2. Find out the deviation cause by materials like wooden,plastic etc. 

[小组期末报告（12点为准）](http://pan.baidu.com/s/1kVqR1Xl)