Contact e-mail: 1015118649@qq.com

|Name            |StudentID     |
| -----------    |:------------:|
|Yisen Cai 蔡毅森     |14353013      |
|Zirong Xiang 项梓容   |14353328      |
|Jianfeng Gu 古剑锋    |14353070      |
|Jikun Wang 王继坤     |14353294      |
|Xiaojie Wu 吴哓杰     |14353318      |
|Zhaoning Huang 黄昭宁 |14353109      |
|Menghui Feng 冯梦辉   |14353060      |
|Xu Yang 杨旭        |14353359      |
|Qiang Liu  刘强     |14353203      | 



## Report on LiDAR Driver
### 1. Enviroment Configuration and Build    
　We fellow the step of configuration in wiki and did not meet many problems when installing the dependencies and building the project using cmake. The one thing that should be talked about is the file error transmission from Window to Linux. At first we unzip the Velodyne_viewr.zip in Windows and then copy the folder to Linux. As a result, we always failed in cmake. The method of copying folder may lead to files loss. Finnaly, we unzip it in Linux and it goes well.  <br>
　We create a shell file to run the command of cmake and build as well as simulation. It saves time to re-cmake and build the project after changing the code in velodyneDriver.cpp instead of typing commands line by line. 

### 2.Pricinple and Implement
　Our task is to implement the function recvPacket() in the file velodyneDriver.cpp. The file is to restore the dimensional information from LiDAR data while the function contributes to convert the point from polar coordinates to rectangular coordinates.The principle is easy to figure out.Just as follow:    
  ![image](http://upload-images.jianshu.io/upload_images/5564313-c7f0b371a281a769.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  ![image](http://upload-images.jianshu.io/upload_images/5564313-9d44836e36d2048b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)<br>        
　From (distance,a,b) to (x,y,z),and it will exist some offset in original firing place both in horizontal and vertical direction.    
　To implement the transmission in code, we firstly realized the meaning of parameter according to the file "04 Parameters  in LiDAR Driver". And due to the morning explanation of offset setting, we notice the original firing offset and why some angle variable with "cor" prefix. And we added the offset in z-direction both in vertical and horizontal angle. The prefix represents the corrected azimuth.   
　Another part is a easy task to convert from meter to centimeter.

### 3.Result
![image](http://upload-images.jianshu.io/upload_images/5564313-a4bcc8da76ee9629.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   <br>
the original result without implement    
![image](http://upload-images.jianshu.io/upload_images/5564313-b04d3d58702d517c.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   <br>
the point cloud shown with data packet    

### 4.Reference
- [Resource to learn PCL(Point Cloud Library)](http://www.pclcn.org/) [more](http://pointclouds.org/)  
  

<br>

## Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance
### 1.Principle of Velodyne's Distance Measurement---Time of Flight
　　Firstly, we have to cover the crucial principle of a Velodyne about how it works to measure the distance of objects. Velodyne uses its light transmitter, which sends out short pulse of a laser beam in one direction.    
　　![image](http://upload-images.jianshu.io/upload_images/5564313-83cfb178eaaa0465.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  ![image](http://upload-images.jianshu.io/upload_images/5564313-79d843424e746fd6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
　The time of the laser shot and its direction are registered. The light wave travels through space until it hits some obstacles from which it reflects back. Considering the beam that heads back the same trajectory, just the opposite way, it finally reaches the LidDAR's light sensor, which registers the acquisition time and the power carried by the light wave. The power represents the intensity of the light received, with which we can figure out the material of obstacles.    
　　The time between one shot and the receive is used to calculate the distance, which from my understanding is shown as following:    
　　　　　　　　　![image](http://upload-images.jianshu.io/upload_images/5564313-d0e644d29cdebaed.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
　　But luckily, the calculation have been give from the current code. What we should notice is that the distance is not only the original value. It should contain calibration part of the distance(For more about the calibration,I find a paper for further study. [click here](http://velodynelidar.com/docs/papers/remotesensing-02-01610.pdf) ). The final accurate distance we can use is the variable "corredistance". Now We can focus on establishing the model to measure the longest distance that Velodyne can detect the object after understanding the principle.    

### 2.Parameter of Velodyne(VLP16/HDL-32E)   
　　 ![image](http://upload-images.jianshu.io/upload_images/5564313-9b202950a13087da.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
　　As shown in the table above, the lower bound distance of Velodyne both VLP16 and HDL-32E have been given without upper bound. The error is within 30mm, which is in high accuracy. So even the small expension upon the longest detectable distance will create a obvious deviation. And we can compare the exact distance with measuring distance and find the deviation point, which namely represents the longest distance.     
### 3.Model of Measurement
#### 3.1 Requirement and Prerequisite  
　　Firstly, our scheme should require a place with simple and few objects, namely clean scene. And the place is large enough for measurement. The playground or straight road exceeding 150m will be good choices. Then we need a mark(called object) with special figure or shape but not very large when it can be detected by LiDAR. The mark can be carried by a auto-driving small car or be a person, which only have to statisfy moving straightly with very slow speed.   
#### 3.2 Model
　　The model is based on comparison between the measuring distance and exact distance. The scheme is following:     
　　　       　　 ![image](http://upload-images.jianshu.io/upload_images/5564313-d41719d92a39ffe1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) 　　　![image](http://upload-images.jianshu.io/upload_images/5564313-98a5865ebb08fbc1.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   
The auto-driving car can be replaced with a person.     
+ Fix Velodyne in a station and face the azimuth equal to 0°. (We can fix the LiDAR on one of tracks in the playground)
+ The auto-driving small car with mark (or a person)is in front of LiDAR, which means that they are in the same direction and a straight line.       
+ Turn on the Velodyne and get prepared.    
+ Use instant detected data to draw detected obstacle, show the current distance of small car as following X-Y scheme.
  ![image](http://upload-images.jianshu.io/upload_images/5564313-514ef30eb4afadc3.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   
+ Run the auto-driving small car with a very slow speed. (or a man walk slowly)   
+ When the figure of obstacles disappear or the X-Y scheme has a large deviation, stop the car and record the distance.
    
　　The recorded distance is the longest distance but is not very accurate. For better accuracy, we can repeatedly measure the distance around this approximate longest distance.        
　　Our main idea is to measure the relatively bigger distance of range, and then gradually narrow the range.

#### 3.3 Higher Accuracy Velodyne Measures Lower Accuracy one    
　　We know that we have Velodyne VLP16 and HDL-32E so that we can use the longer distance range one to measure the shorter one. Our idea is shown as follow:
　　![image](http://upload-images.jianshu.io/upload_images/5564313-ecffd7024407f69e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    
　　We can use the larger distance range LiDAR(VLP16 or HDL64) to get the exact distance of object, and compare the measured distance of (HDL32) instantly. When the distances between them have a great difference, it means the the distance is the shorter one's longest distance.    


### 4.Reference   
+ [LIDAR Velodyne HDL-64E Calibration Using Pattern Planes](http://cdn.intechweb.org/pdfs/23811.pdf)   
+ [Static Calibration and Analysis of the Velodyne HDL-64E S2 for High Accuracy Mobile Scanning](http://velodynelidar.com/docs/papers/remotesensing-02-01610.pdf)