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
  