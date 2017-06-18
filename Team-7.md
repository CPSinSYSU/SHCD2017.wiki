Contact e-mail: 18288208727@163.com

|NAME|ID|
|:--|:--|
|chenggang ma(leader)|14353230|
|xiaotao lan|14353130|
|jichang long|14353213|
|dongyang qu|14353256|
|jinhua zhong|14353424|
|luobu danzen|14353049|
|zhiguang ye|14353366|
|weipo zen|14353381|

## Report on LiDAR Driver
### Environment configuration
need GLUT,openGl,GLIB
### Cmake
install Velodyne_viewer
### Run
run ./bin/Velodyne_viewer and run ./pcap/replay_pcap.py
### result
![rst](https://raw.githubusercontent.com/chuanhexie/markdownphoto/master/screenshot.png)

## Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance
First of all, we feel that the maximum distance measured can be based on the intensity of the reflected wave to measure, according to the intensity of the reflected wave we will get a different distance. We feel that the longest distance of the lidar can be divided into the worst and the best environment in the case of the measured distance averaged value.
As one of the characteristics of the laser is a high degree of parallelism, in general, the factor that causes the laser to diverge is mainly the unevenness of the air density, even if it is much higher than the ordinary light, but the fog is different, The scattering effect of the laser is very strong, so it is necessary to affect the propagation distance. So we will be measured in several different environments, the following is that we can achieve the practice:
1. Fog serious environment
2. Under heavy rain
3. No rain and no foggy environment 

The maximum range that can be measured by the laser range finder depends on the shape, size, reflectivity, direction, and air conditions of the target to be measured. The color of the target and the painted color of the surface also have an effect on the range. Color objects with a large reflection area, the vertical object is more likely to be aimed than the horizontal object, the white object is larger than the black object, and the object with the reflective surface perpendicular to the beam direction is deviated from the surface The object is easier to measure. The most influential factor in reflection is reflection coefficient. And after research we find:

    Various materials Surface reflection coefficient:
    White ceramic about 95%
    White paper about 75-80%
    Metal material about 55-60%
    Black paper about 5%
    Black rubber about 3-5%
    Black velvet about 0.5%
For the accuracy of the experimental results, we chose at least four of them, white paper、Metal material、black paper、black velvet. So we need test 3x4=12 kind of conditions.     

### Specific steps:
    1.Place the radar in an open area and level it at a height of 10cm.
    2.Chose 12 kind of conditions, for each condition we use software to calculate the max distance and record them.
    3.Finally, we use many of max distances calculated and get the average of max distances as a result of longest distance the lader can detect.

### The actual results
The radar is expensive and the weather is too bad to use, so you don't  think about the weather. And then, in the actual measurement, you find a lot of problems. Although our cartons are already large, the radar relies on the scattering of light on the surface of the object, so the scattering performance on the surface of the object is high. But the measured results are unstable when they are far away. （result 59.6m use a tape measure）
### Possible solutions
Measuring vertical Angle: choose a building, mobile radar, let it just able to scan the full, again in front of the radar sheltered by a highly mobile known carton, carton height measurement and radar distance to get more accurate data. 

![rst](https://github.com/chuanhexie/markdownphoto/blob/master/L93CW9H4AE%5B%241)_O5F0NW43.png)


### Data Analysis
### Data Filter
Filter noise points 
![rst](https://github.com/chuanhexie/markdownphoto/blob/master/20170618135318.jpg)
