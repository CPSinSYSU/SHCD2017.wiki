![logo0](http://i1.piimg.com/567571/17f3a253350d7d2b.png)![logo1](http://i1.piimg.com/567571/f66b867e7cbfc3ba.png)

+ How to write a LiDAR driver as well as a viewer

## 0x00 What dependencies?
+ GLUT & OpenGL
```shell
# install glut and opengl dependency through `apt-get`
```
```shell
sudo apt­-get install build-­essential 
sudo apt­-get install libgl1­-mesa­-dev 
sudo apt­-get install libglu1­-mesa­-dev
sudo apt­-get install freeglut3­-dev
```

+ glib
```shell
sudo apt-get install libglib2.0-dev
```

`P.S. if you have problem on apt, like the download speed is low, try change the apt source.lists. You can search for 'Ubuntu 16.04换中科大源' or 'Ubuntu 14.04换中科大源'. It depends on your OS version.`

## 0x01 How to build the project using **CMake**?
Here, you just need to know that CMake is an auto tool to generate make file.
```shell
# under your source file
# make a folder called 'build' to hold what's built
# get in the build file
# cmake the list '../CMakeLists.txt'
# make by using the file produced by cmake
# if
# cmake -DCMAKE_INSTALL_PREFIX=`pwd`/../ ..
# has some error, try 
# cmake ..
```
```shell
cd ${your_project_directory}
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=`pwd`/../ ..
make
make install
```
+ Go here: [error on cmake parameter #5](https://github.com/CPSinSYSU/SHCD2017/issues/5) if any trouble

## 0x02 How to do the simulation?
+ Run your project, located at `./bin/Velodyne_viewer`
```shell
cd ${your_project_directory}
cd bin
sudo chmod u+x run.sh
./run.sh
```
+ Replay the pcap dataset with the python script, located at `./pcap`
> For more dataset: [百度云盘](http://pan.baidu.com/s/1eR6qcX8)`/Lab02-LiDAR Driver/pcap`
```shell
# get in the fold pcap
# run the python script to replay the pcap, it should be python2
```
```shell
cd ./pcap
python replay_pcap.py Vel_32_WRC_cone.pcap
```
+ Or you can replay the pcap dataset by another python script with GUI, will be updated soon.
```shell
python pcap_player.py
```
And choose the `.pcap` file, then press the `Start` button.


## 0x03 Task
There is a project `Velodyne_viewer_CMake` with some codes in `velodyneDriver.cpp` need to be modified, from 
`START TODO` to `END TODO`. Most of them are about how to `translate` data from Lidar to point cloud.
```cpp
...
/* START TODO:... */
// modify codes here
/* END TODO:... */
...
```
+ Implement the **recvPacket()** function in velodyneDriver.cpp

## 0x04 Results
If you build the program successfully without modification, you can see a point in the middle while you're replaying the `.pcap` file.
![success](http://i1.piimg.com/1949/19d7f3271707cf8c.png)

If you modify the code above correctly, you can see some _circle_ and two _objects_ are moving to left-down.
![right](http://i1.piimg.com/1949/42a82b6b4a7274b5.png)

## 0xFF Q&A
+ codes can be found at [here](https://github.com/CPSinSYSU/SHCD2017/tree/prj1lidar), A.K.A **branch/prj1lidar**
+ [cmake aborts with an error message stating it cannot find GLUT_Xi_LIBRARY and GLUT_Xmu_LIBRARY](https://github.com/victorprad/InfiniTAM/issues/8)
    + Run the following command to install a needed dependency.
    ```shell
    sudo apt-get install libxmu-dev libxi-dev
    ```