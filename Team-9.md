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
　　![image](http://upload-images.jianshu.io/upload_images/5564313-a7a2b397425de920.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)  ![image](http://upload-images.jianshu.io/upload_images/5564313-79d843424e746fd6.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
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


    
       
## Measurement and Data Analysis
### 1.Measurement
　According to our original plan, we will measure the maximum distance of Lidar with a person moving until his disappearance. The distance that the person disappears is actually the maximum distance.Our fundamental idea is extreme same as the actual experiment. The major differences are that the person is replaced with a big box and we do not have two Lidars for measurement.   
　The actual experimental measurement goes as fellow:    
+ Put the big box in front of Lidar with a distance about 30 meters, found the specific position of box in the viewer on the laptop.     
+ Pushed the box to move forward, assure that the box remained in the viewer and we could see it.   
+ If the box disappeared, pushed the box back and forward, and found the threshold. At this time, we regarded the threshold as the maximum distance the Lidar can achieve.   
　　　![image](http://upload-images.jianshu.io/upload_images/5564313-54680d17b44b9c3f.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
　　　　　　　　　　　　　　　　　　　figure-1.1      
+ For further verification of the actual distance, we used a tap to measure it manually when the box reached the threshold.   　

　The tape is only 50m long, therefore, we fully took the advantage of football playground. The half of ground takes 50 m from bottom edge to mid-line,so we only had to measure the distance from the mid-line to box.     
　　　![image](http://upload-images.jianshu.io/upload_images/5564313-f035971e661a0c37.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)     
　　　　　　　　　　　　　　figure-1.2    
According to actual tape measurement,we got the distance as follow:   
        
|Base(D1)        |Extension(D2)   | Acutal Distance(D) |
| -----------    |:------------:|:------------:|   
| 50.0m |  28.1m  |    78.1m      |      

The method applied to actual measurement was a simple one but was the most efficient one. In this way, we successfully get the data from Lidar. 

### 2.Analysis
#### Data Playback & Visualization
　We got the data record from Lidar, namely a pacp package, for further analysis. We directly used the original project code without modification to run the pcap data. And the visualization from data performs as follow:    
    
|            |          |
| -----------    |:------------:|
| ![image](http://upload-images.jianshu.io/upload_images/5564313-b1151440c144ecd2.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-025c2b3da7944276.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |   
| ![image](http://upload-images.jianshu.io/upload_images/5564313-4e047ddbc4fe68fd.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-26869480600a441d.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |
        
　　　　　　　　　　　　　　  　　　　　　figure-2.1

　These screenshot are the visualization from original data. We can see two points in the box with white border, which represent the actual big-box and the person who pushed it. Maybe you will have some questions about why the box and person are not in line with the Lidar ahead. We also analysed this condition. It is certainly because of the position of Lidar, which did not face the big-box straightly in measurement. It came from our carelessness. But it does not affect the measurement. Because we know that the Lidar shoot the beams in 360° and every directions' measurement are right in precision. The distance detected by tape and data are exactly same, shown as following.     
　　　　　　　　　　　　　　![image](http://upload-images.jianshu.io/upload_images/5564313-4c73b6877a64d997.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)   
　　　　　　　　　　　　　　  　　　　　　figure-2.2    

#### Data Filter    
　Though we have the result of manual measurement with the help of tape, it was not really reliable due to personal influences such as the deviation in line, error in original gauge-reading and so on. We should fetch a more precise distance using data produced by Lidar itself. But there are so many objects detected in the visual map and their existed data like the trees, persons and any other things when measuring. We should filter this interference factors.    
　 According to code given by TAs, we got that the visual drawing is divided into 4 quadrants and each of them is draw in different color,shown as figure-1.1. And now we know the motion trail of target objects--the box and person, which move forward in the 2rd quadrant. So we can neglect the information in any other 3 quadrants.   

|    Code neglected        |   Result(the 2rd quadrant in green)    |     
| -----------    |:------------:|
| ![image](http://upload-images.jianshu.io/upload_images/5564313-73ecef66448a3138.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-92df40dfa571f5bf.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |     

　　　　　　　　　　　　　　  　　　　　　figure-2.3

Related to our further study, we realized that we can bring some limitation to the detected field in the second quadrant both in coordinate x-coordinate and y-coordinate so as to filter the other disturbance factors. It refer to a structure data named (*pscanobj).shots[shot].pt[circle], which can be applied to reduce the range of the field the box exists in.    
 
|    Filter        |   Result    |     
| -----------    |:------------:|
| ![image](http://upload-images.jianshu.io/upload_images/5564313-eb4893b2e2535975.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-178e1792d4401a26.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |  
   
　　　　　　　　　　　　　　  　　　　　　figure-2.4

With the function in our settings of the filter, we got the visualization of map only with target objects and two disturbance points. It extremely simplifies the targeted object distance measurement. Furthermore, we overcame the difficulties to filter these two persistent disturbance points shown as follow.    
 
|    Disturbance Point 1        |   Disturbance Point 2    |     
| -----------    |:------------:|
| ![image](http://upload-images.jianshu.io/upload_images/5564313-178e1792d4401a26.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-5fce8cccb8271b63.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |    

　　　　　　　　　　　　　　  　　　　　　figure-2.5 

The first disturbance is so particular in its long distance to box and Lidar , which is up to 100m. So the box failed to get close to it and we can filter it with distance up to 100m. The other disturbance point is close to the route when the box moves forward and it intermittently appeared. So we only need to detect it in data of box distance measurement when data sudden break occurs, such as the way shown as follow.       

|         |     |     
| -----------    |:------------:|
| ![image](http://upload-images.jianshu.io/upload_images/5564313-30fe7fead7a4ad01.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240) |   ![image](http://upload-images.jianshu.io/upload_images/5564313-3d6cf76c6a272310.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)    |    

　　　　　　　　　　　　　　  　　　　　　　figure-2.6     

According to the filtering data, we know that the points with a sudden break are a disturbance points. With this point, we recognized it and discarded it.  

#### Maximum Distance
We finally obtained the actual as well as reliable distances from Lidar. The operator in measurement firstly move to maximum distance, namely the threshold, and then return. So the distances firstly and gradually increased, and then gradually decreased. We got the data which is same as our motions.     
　　　　　　　　　　　　　![image](http://upload-images.jianshu.io/upload_images/5564313-08d4a0dec44c448b.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
　　　　　　　　　　　　　　  　　　　　　　figure-2.7

Obviously, we reached that the maximum distance the Lidar can achieve is 79.7, which is extremely approximate to the result obtained by tape measurement.     

#### Error Analysis    
The error between the result of the manual tape measurement and Lidar data procession is not very large, but is still existed. Mainly, it attributes to the lack of precision in the manual measurement. The tape is only 50 long so that we had to expend it. But we can not probably assert the measurement without any deviation. And we know that the box and Lidar is not in the same height, so deviation in z-coordinate is sometimes inevitable. Generally, The error is so small that is within acceptable limits.     

Moreover, the actual measured maximum distance conforms to the criterion of Velodyne's Manual, which suggests that the distance is up to 70m. Though the measurement is still limited by the personal operation and is not particular in high precision, but we are actually impossible to get this high precision with so many inevitable and persistently changeable environmental factors that needed to be considered, and without any other high precision tools for help.  



  
PS: NBA Game 3
Cavaliers are champion!!!! God bless Curry. Good night!  


<br>
## Team 9 personal summary and group report link

https://pan.baidu.com/s/1jIGBXKM

