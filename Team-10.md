Contact e-mail: 786745955@qq.com

|Name            |StudentID     |
| -----------    |:------------:|
|Desheng Cai 蔡德胜(Leader)    |14353006     |
|Yuxiang Cai 蔡宇祥     |14353014     |
|Qiufu Zeng 曾秋福     |12353252      |
|jinpeng Wu 吴进鹏     |14353316     |
|Bing Li 李兵     |14353133      |

## Report on LiDAR Driver

### 1. Configuration of the environment and preparation of the project

&emsp;&emsp;  All the issues we need can be found in the package provided by TAs. We downloaded the zip file from Baidu Netdisk and unzip it in ubuntu. Then we follow the steps mentioned on the wiki page to build the runtime environment. Undoubtedly, we were faced with some problems,such us:
<br/>
<br/>**1. Some apt cannot be updated.**
<br/>**2. There's no response when we run the python script to replay the pcap.**
<br/>
<br/>Fortunately, we found the solutions from the wiki:
<br/>
<br/>**1. We search for 'Ubuntu 16.04换中科大源' and then change the apt source.**
<br/>**2. We noticed that it should be python2 to run the python script to replay the pcap.**

&emsp;&emsp;  After build successfully,we run `run.sh` in the bin file. We get the result:

![](http://a1.qpic.cn/psb?/V13tkfaJ4efPrA/yOsLhC77.Ieg.vx2ocfP1RQ2qudg4A1udwiy8yF8xjw!/b/dCABAAAAAAAA&bo=NwNZAgAAAAADAEo!&rf=viewer_4)

<br/>&emsp;&emsp;  We can see a point in the middle when we replay the .pcap file:

![](http://a1.qpic.cn/psb?/V13tkfaJ4efPrA/NDx5TsCEA6ufBo2o3GUFav1RpBEZjIfpAsM0DAjkLd0!/b/dBcBAAAAAAAA&bo=FgNGAgAAAAADB3M!&rf=viewer_4)


### 2. Implement of recvPacket()

&emsp;&emsp;  After building the environment of the project, we then implemented the *recvPacket()* function in velodyneDriver.cpp. The main purpose of this function is to restore the LiDAR data from polar coordinates to Three-dimensional coordinates. The relation between them is showing below:

![](http://a3.qpic.cn/psb?/V13tkfaJ4efPrA/wpotFRXGH9WeEUXFg16l9E.XSHqD3Luc4xHDhQcbS6w!/b/dBkBAAAAAAAA&bo=WwH.AAAAAAADB4Y!&rf=viewer_4)

then we can convert the LiDAR data to Three-dimensional coordinates. 
<br/>
### Result
<br/>&emsp;&emsp;  After the improvement of the functions, we run run.sh and replay the pcap data,the first graph is about the output of the terminal, the second one is the result of the Velodyne_viewer:

![](http://a2.qpic.cn/psb?/V13tkfaJ4efPrA/ZFsD55*OzeT*1HrmUc7hrDJBCD5g.xdPMAgSYRbiikQ!/b/dIQBAAAAAAAA&bo=3AK2AQAAAAADB0s!&rf=viewer_4)

![](http://a3.qpic.cn/psb?/V13tkfaJ4efPrA/porwWPwmpZcZor*QD*E0c6DiqKs9*fdsOD6ahlH3QRQ!/b/dB8BAAAAAAAA&bo=IAN0AgAAAAADAHA!&rf=viewer_4)

# Result Analysis of Lidar Measurement

our measurement of the longest distance of the Lidar can be divided into several steps:

1. Place the box near to the Lidar, and find the box in the received data.
2. Push the  box away from the Lidar until the box disappear in the received data
3. Push the box forward then the box will appear in the receied data.
4. Repeat step 2 and step 3 for several time to get  the point where box finally disappear.
5. measure the distance between the Lidar and the box.

By doing this, we will get the longest effective distance.

#### Measurement Process:

before the test, the box was marked by a white square in fig1.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/IXUywEN.sMUM*WSuvTcTGG5XhTvD4C83keUqb7NVUdI!/b/dBkBAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

Then we push the box away from the Lidar and we trace the box in the received data. It is showing in fig2 and fig3.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/hwCkk0JaxuS2cHtA6CAHqcrcwv06cfl5pIcW2ZT8y1I!/b/dBkBAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/53D*SGJs9AiJ8JIrtdS0wVsZgPyrlUtNYdmf.x*3Oa8!/b/dBgBAAAAAAAA&bo=XwSAAgAAAAADAPw!&rf=viewer_4)

Finally we could find the point where the box will disappear. It is showing in fig4.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/oFjOD85farqqJiraYovSi8ThXMp0wcgsMEeoSIzPgqs!/b/dB8BAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

After confirming the point,we measure the distance between the Lidar and the box. But during the measurement, our tape was long enough to measure the distance. And we find that the box is near the midcourt line. So we measure the  distance between the midcourt line and the box (noted by D-bm). The sum of this distance and midcourt distance(noted by D-m) is the longest diatance of Lidar.


| D-bm(m)       | D-m(m)        | sum(m)|
| ------------- |:-------------:| -----:|
| 18.7          | 52            | 70.7  |

#### Measurement Error

Our measurement may cause some error in the final distance. Since we get the final distance from the sum of the D-bm and D-m. If the box is not on  the dead ahead position, the final distance will less than the real diatance. Also the data trace process has some delay, the point that the box disappeared may be far away from the real disappeared point.




  

