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
将雷达置于空旷地带并水平放置于1M高处
* 将一块竖直挡板放置同一方向上的不同距离，并利用雷达测距。
* 将竖直挡板尽量靠近雷达，用卷尺测量雷达与挡板的距离。获得雷达检测到的最大距离进行计算求取上下角度范围。
* 将挡板固定，测量距离并记录。在挡板上铺布或浇水等改变材质再进行一次测量并记录。对比结果得出结论。