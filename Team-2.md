## Team Information
Contact e-mail: 3073260171@qq.com<br>
百度云盘:https://pan.baidu.com/s/1dEJTWjR


NAME          |       |ID
--------------|-------|----------
Haichao Yang  | 杨海超 | 14353352
Haipeng zhong | 钟海鹏 | 14353423
Zimin Jiao    | 焦子鸣 | 14353120
Yixuan Luo    | 罗逸轩 | 14353227
Xiushun Lu    | 陆秀顺 | 14353222
Shenduo Zhou  | 邹审度 | 14353438
Junyv Zhou    | 周俊宇 | 14353430

NAME   |分工
-------|----------
杨海超 | 场地实测、理论课pre
钟海鹏 | 方案策划、场地实测、数据分析
焦子鸣 | 场地实测、理论课pre
罗逸轩 | 方案策划、场地实测、工程分析
陆秀顺 | 环境配置、场地实测、数据分析

---

## Conversion of LiDAR information 
### 1.Build Environment
The process of building environmen can be referred to `02_LiDAR Driver` under wiki.We don't describe it again here.After it is built,we can run the project.

### 2.Convert it to rectangular coordinates
The raw data of LiDAR includes `intensity`, `distance`, `horizontal angle` and `vertical angle`.All we need to do is converting the points information in polar coordinates to those in rectangular coordinates.
The principle are as follows:<p>
![](https://raw.githubusercontent.com/smie14353227/shcd_2017/master/lab1/pic1.png)
<p>
We can understand it with the picture quickly.The conversion formulas are as follows:

```
x = distance*cos(a)*cos(b)
y = distance*cos(a)*sin(b)
z = distance*sin(a)
```

Then how do we realize that in our codes? The section is in `recvPacket` of **velodyneDriver.cpp**. The sourc codes need to be modified are as follows:

```c++
sin_theta = 0;				// 原始方位角
cos_theta = 0;
sin_ctheta = 0;
cos_ctheta = 0;
sin_omiga = 0;
cos_omiga = 0;

// 极坐标映射到直角坐标
shotobj.pt[heightNO].x = 0;
shotobj.pt[heightNO].y = 0;
shotobj.pt[heightNO].z = 0;
shotobj.pt[heightNO].x -= 0;
shotobj.pt[heightNO].y += 0;

// m to cm
shotobj.pt[heightNO].x *= 0;
shotobj.pt[heightNO].y *= 0;
shotobj.pt[heightNO].z *= 0;

shotobj.pt[heightNO].i = 0;
```

We can see that these values are initialized to zero.According to the formulas and annotation of codes above, we make the following modifications:

```c++
sin_theta = sinAzimuth[rotational_pos];				// 原始方位角				
cos_theta = cosAzimuth[rotational_pos];
sin_ctheta = cor_sinAzimuth[firingNO][rotational_pos];
cos_ctheta = cor_cosAzimuth[firingNO][rotational_pos];
sin_omiga = sin_vertCorrection[firingNO];
cos_omiga = cos_vertCorrection[firingNO];

// 极坐标映射到直角坐标
shotobj.pt[heightNO].x = corredistance * cos_omiga * cos_ctheta;
shotobj.pt[heightNO].y = corredistance * cos_omiga * sin_ctheta;
shotobj.pt[heightNO].z = corredistance * sin_omiga + vert_offsetCorrection[firingNO];
shotobj.pt[heightNO].x -= horiz_offsetCorrection[firingNO] * cos_ctheta;
shotobj.pt[heightNO].y += horiz_offsetCorrection[firingNO] * sin_ctheta;

// m to cm
shotobj.pt[heightNO].x *= 100;
shotobj.pt[heightNO].y *= 100;
shotobj.pt[heightNO].z *= 100;

shotobj.pt[heightNO].i = intensity;
```

First, read the angles and store them into temporary variables. Secondly, polar coordinates are converted to rectangular coordinates. Finally, there are units conversion and reading intensity.
### 3.Result
We can see the following result at last:<p>
![](https://raw.githubusercontent.com/smie14353227/shcd_2017/master/lab1/pic2.jpg)<p>
The data points are showed successfully.

---

## Measurement scheme on LiDAR(HDL-32E)’s longest distance
Our group are going to measure the longest distance of HDL-32E, and our analysis and scheme are as follows.

### Principle of Velodyne's Distance Measurement
As we know, the principle of laser ranging is

![principle](https://raw.githubusercontent.com/LyingChild/shcd/master/PicForSHCD/principle.png)

The laser radar we used is HDL-32E, When working, it sends a short pulse of laser shot  in one direction, as follows

![lidar](https://raw.githubusercontent.com/LyingChild/shcd/master/PicForSHCD/lidar.png)

HDL-32E records the time and direction of the laser shot. The laser shot will reflected back when it encounters the obstacles, and be received by the light sensor of the HDL-32E. At this time, the HDL-32E records the time to receive the laser, direction and intensity of the laser, in order to measure the characteristics of obstacles.

### Parameter of Velodyne(HDL-32E)
![1](https://raw.githubusercontent.com/LyingChild/shcd/master/PicForSHCD/图片1.png)

From the above table we can see, the reference measurement distance given by HDL-32E is 70m. And its accuracy is 20mm, so a significantly difference will be made when things be moved at its longest distance.

### Measurement scheme

#### Environment and Tools

  From the above analysis we know that HDL-32E's longest distance is greater than 70m, and from the user manual can know that it's about 80m-100m, so the place must be large enough for measurement and has as little as possible impact factors. So Consider the actual situation of our school, the most appropriate place should be football field.

  HDL-32E laser's wavelength is 905nm, this wavelength of light will fade rapidly through the mist, and our measurements should be based on the normal situation, so the weather should be sunny or windy.

  We need something that can be detected by the HDL-32E at a relatively long distance. We know that the horizontal angle resolution of the HDL-32E is 0.0625, calculate with tangent length formula of a circle and we can know that the width of the detected surface should be greater than 10 cm. Similarly, the high should be greater than 2m. So we need a positive size of 1m x 2m carton, we also need a trolley to move the carton easily and a 50m or 100m tape.

  The details are as follows

![tools](https://raw.githubusercontent.com/LyingChild/shcd/master/PicForSHCD/tools.png)

#### Scheme
![](https://raw.githubusercontent.com/LyingChild/shcd/master/PicForSHCD/scheme.png)

* Put the radar on the side of the football field. Ps.Be careful to avoid the impact of the goal
* Use the trolley to carry the carton and move the trolley to the other side of the goal. Ps. Avoid radar, carton, goal in a straight line, prevent the goal from affecting the measurement results.
* start measuring When radar and carton are about 70m apart
* If you can observe the carton in the view at this time, continue to move the carton away from the radar, if you can not be observed in the view of the carton, this time move the carton near the radar, until the carton in the view looming.
* take the point as the longest distance of the radar, use the tape to measure the distance, record data finally.

### Reference
[1] Su Chunyan.Research on the Method of Multi-parameter System Error Calibration of Airborne LIDAR[D].Chang'an University,Xi'an,China.2015.

---

## Data Analysis

### Filter

Let's first replay the `.pcap` file to find test target and determine the noise that must be removed.
![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/running01.png)

From the image above we can find our target easily even thought there are many noise far away from the target.However, in order to print the targt point out one by one and find lidar's max distance, we need further filter:
* The first thing we can do is remove the circles in the picture, by **setting the defualt value of `show_state` to `SHOW_STATE_ABOVE`**.
* And then, it is easy to find that the target is in the first quadrant with `y > x`.
* Because the target is relativey far from lidar(>50m), we can neglect the points within 50m.

Images below shows the filter and the range.

| filter                                              | target range                                          |
| --------------------------------------------------- | ----------------------------------------------------- |
| ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/filter_code.png) | ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/target_range.png) |


### Running snapshots
| ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/running1.png) | ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/running2.png) |
| ----------------------- | ----------------------- |
| ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/running3.png) | ![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/running4.png) |

With the filters above, we can greatly remove noise even thought the range that satisfies filter conditions is still relatively big. 
As to the remainning noise which far away from the target are easy deal with.


### Result

![](https://github.com/Luxiush/SHCD2017/blob/prj1lidar-G2/02%20lidar/wiki_img/res.png)

The image above shows the points collected by the filters. Yellow lines are target while blue lines are noise.
* x-axis: frame number, you could view it as time axis.
* y-axis: tan_theta, the value of `y/x` get from `xpoint_y::tan_theta`.
* z-axis: distance, get from `xpoint_t::rad`.


As pointed out in the picture, there is an obviously waving between `2292th` frame and `2488th` frame which means lidar reaches its max distance at these points. Thus, we take the average as the max distance expected: $ (94.1+91.7)/2 = 93m $

---

## Project analysis and summary
### 1 Everything starts from the Main function
First lets start to analyze the **VelodyneViewer_main.cpp**,which is the beginning of the entire project where the main function is defined,
```c++
char lidar_type[64] = "Velodyne-HDL-32E";
...
LoadCfgVeloView(g_CfgVeloView, "./velodyne.ini");
```
The program begin to determine how many lines are of the current LiDAR. Our experiment uses the 32-line LiDAR. Then it calls the function to perform the global configuration.The objects that store the global configuration are defined in the **configconStruct.h**
,including a variety of parameters' definitions and initialization for the LiDAR test. And the source of these parameters are in **velodyne.ini**, we can have a roughly look:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic1.png)<p>
We can see there are some settings for the laser's maximum and minimum detection distances, and we can also adjust the parameters to realize our filter here.<br>
After configuring the configuration file, we can see a lot of operations of threads. The process is very complex. In general, it creates a few threads and sets their priority and scheduling algorithms. Then extract a few key steps:
```c++
pthread_create(&(g_socket_th), NULL, &(SocketThread), NULL);
...
pthread_create(&(g_opengl_th), NULL, &(OpenGLThread), NULL);
```
The main function is running currently and can be viewed as a main thread.Here it creates two sub-threads, which were named `g_socket_th` and `g_opengl_th`. For the function `pthread_create`, the third argument is the starting address of the thread function, which means the thread will actually run at this function's address.<br>
After creating these threads, then the following statements are executed:
```c++
pthread_join(g_opengl_th, NULL);
pthread_join(g_socket_th, NULL);
```
The meaning of this function is to add the sub-threads to the queue. The main thread must wait for the two threads are completed then it can be ended. The following codes are talking about the end of the thread, so we do not have to analyze them. The most important thing is the two starting functions behind the threads. We will anlyze the functions in the next two sections.

### 2 What did SocketThread do?
Firstly we analyze the `SocketThread`. We jumped to its definition with the help of the editor. It is in **velodyneThread.cpp**:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic2.png)<p>
At the beginning of the function, it defines a `packet` object and a `Driver` object. Then there are a lot of lengthy codes. By searching information from the Internet, we know that these are about Socket programming under Windows. Looking back on our test, we connected the computer and LiDAR via a network cable. So the preceding preparations are to make the local program connect to the LiDAR. Related settings include protocol fields, types, protocol layers, and so on. These has nothing to do with the core of the project, so we do not make a detailed analysis here.<br>
Finally, after a long connection establishment, it enters a big loop:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic3.png)<p>
Then you can get it, after connecting, it is start reading the data. So this loop is constantly reading data from LiDAR. It an be roughly divided into three steps, `recvfrom`, `isNewScan` and `recvPacket`:
#### 2.1 recvfrom
```c++
bytes_received = recvfrom(sockfd,
                          (char*)&pkt, sizeof(pkt),
                          0,
                          (struct sockaddr *)&client, &client_length);
```
The first step is still using the function provided by socket programming to read the bytes stream from the server, or the packet. The read packets are then to be analyzed.
#### 2.2 isNewScan
```c++
velodyneDriver.isNewScan(pkt);
```
The second step is the operation `isNewScan`.It is used to determine whether the data of the current package is obtained by a new period. Its definition is in **velodynedriver.cpp**:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic4.png)<p>
The verdict is that the header is checked to see if it has been tampered with, and then see if its value is still -1. The key is to compare the current rotation angle of the first block of the current packet with the last rotation angle, and to make sure that the rotation angle is already >= 360 °. It means the LiDar turn a new round so that we get a new packet.<br>
Once it is truly a new circle , it starts to determine where the next data location of the buffer should be written in.
#### 2.3 recvPacket
```c++
velodyneDriver.recvPacket(pkt, g_scanBuffer[g_scanBufferWriteIdx])
```
Thirdly, after checking the above package order, at that moment, it has decided the new position of the buffer. Then it calls the function to write data into the buffer of the object `velodyneDriver`. You may make a little impression on this section. The first time we wrote the program, we were asked to make some changes from this place. Each packet consists of 12 fires and each fire contians of 32 lasers at 32 different altitudes.For the data which are in the range of minimum and maximum distances, it is made into a new packet by using coordinate transformation , dimension conversion and other operations, and then added to the buffer. The 32-line LiDAR asks for more than 180 packets per loop.
#### 2.4 conclusion
Now the whole `SocketThread` is over. In a word, the operation of this section is establishing the connection to LiDAR then get the packets and store them constantly.

### 3.What did OpenGLThread do?
We find the definition of this function. It is also in **velodyneThread.cpp**. The definition is very simple:
```c++
extern int argc_gl;
extern char **argvs_gl;
void* OpenGLThread(void* arg){
    glutInit(&argc_gl, argvs_gl);
    MyGLDispIni();
}
```
It just executes two funcitions. We can imagine from the name of the first function that these operations are about GLUT. The `glutInit` initializes the GLUT.It has to be called once before any other GLUT functions, which is rigid. So the keys are in the following function `MyGLDispIni`:
#### 3.1 MyGLDispIni
Its definition is in **velodyneDraw.cpp**. We can imaigine from its name that it is about drawing pictures:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic5.png)<p>
With the help of a GLUT of library it performs a series of operations, including setting the display mode, the window size and name, the response of chaging the window , keyboard response, etc. For `SpecialKey`, when we did the experiment,we can change the angle with the direction keys , pgup and pgdn.<br>
The `myDisplay` is improtant. It determines specific way to display the picture.
#### 3.2 myDisplay
The previous part is about operations of color, rotation, angle of view, rotation, scaling, translation and so on. The key is the choice of `show_state`. It determines what to do next:<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic6.png)<p>
And at the top of this file, it is initialized:
```c++
uint8_t show_state = SHOW_ALL_POINTS_BELOW;
```
We can adjust the parameter to change the cunrent display mode. We choose to show the points above. Keep looking, we are going to analyze the `drawAllPoints`.
#### 3.3 drawAllPoints<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic7.png)<p>
According to the incoming parameters, it sets two parameters `circle_start` and `circle_end`. The latter sets the number of lasers of a fire which is 32, and the former sets the begin number of the output of each fire. If the mode is "above",then it begins at 23.It filters many points effectively.<p>
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic8.png)<p>
At last it is time to produce images. Every time it outputs all points at the same altitude then the next altitude. Under the initialization, points in the first quadrant are green, points in the second quadrant are red, points in the third quadrant are light blue and points in the fourth quadrant are dark blue.

### 4 Summary
![](https://github.com/smie14353227/shcd_2017/blob/master/final_pics/pic9.png)<p>






