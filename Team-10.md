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

## Measurement scheme on LiDAR(HDL-32E)’s distance

### Key features of HDL-32E
1. 32 Channels
2. 700,000 Points per Second
3. 70m Range
4. ±2 cm accurary
5. A 360° horizontal field of view
6. A 41.3° vertical field of view(+10.67°~-30.67°)

### Our measurement of distance
our measurement of the longest distance of the Lidar can be divided into several steps:

1. Placing the box near to the Lidar, and find the box in the received data.
2. Pushing the  box away from the Lidar until the box disappears in the received data
3. Pushing the box forward until it reappears in the received data.
4. Repeating step 2 and step 3 for several times to get  the point where box finally disappears.
5. measuring the actual distance between the Lidar and the box.

By doing this, we will get the longest effective distance. Repeating the measurement can reduce the error.

### Our measurement of height
Our measurement of the maximal measuring height  of the Lidar can be ddivided into serveral steps

1. We have got the data of return distance at the former measurement. According to the figure and the parameters we have known(including angle and maximal distance), we can calculate a theoretical value of the maximal measuring height.
![](http://a3.qpic.cn/psb?/V13tkfaJ4efPrA/wpotFRXGH9WeEUXFg16l9E.XSHqD3Luc4xHDhQcbS6w!/b/dBkBAAAAAAAA&bo=WwH.AAAAAAADB4Y!&rf=viewer_4)
2. If the angle is negative, the detection of the Lidar is always blocked by the ground. So we only detect the height when the angle is positive. The lowest height can be estimated using the highest height.
3. We can choose a high building as a target and move the Lidar front and back to find the largest value of the Lidar's vertical parameters.
4. Compare the largest value with the theoretical value. If there is a clear error, repeat the measurement
## Result Analysis of Lidar Measurement

#### Measurement Process:

before the test, the box was marked by a white square in fig1.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/IXUywEN.sMUM*WSuvTcTGG5XhTvD4C83keUqb7NVUdI!/b/dBkBAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

Then we push the box away from the Lidar and we trace the box in the received data. It is showing in fig2 and fig3.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/hwCkk0JaxuS2cHtA6CAHqcrcwv06cfl5pIcW2ZT8y1I!/b/dBkBAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/53D*SGJs9AiJ8JIrtdS0wVsZgPyrlUtNYdmf.x*3Oa8!/b/dBgBAAAAAAAA&bo=XwSAAgAAAAADAPw!&rf=viewer_4)

Finally we could find the point where the box will disappear. It is showing in fig4.

![](http://a3.qpic.cn/psb?/V11wIoXg0U0Il1/oFjOD85farqqJiraYovSi8ThXMp0wcgsMEeoSIzPgqs!/b/dB8BAAAAAAAA&bo=XwSAAgAAAAADB*s!&rf=viewer_4)

Output the maximum distance in every received data packet:
![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/awYIndmAWv0rCkgIOlvG17QFqKKnknRUAxH5FQw*dGk!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/a5lFID1Eb8OcGolLsd4iyck.PAKJZlUOStFzspjyj84!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/ZGpAqJzu8GnR*tBTGXMFrzlzkbZ90S9ifreLw1VCDgs!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/nUXs1.Jo26HO34xQZcp3uyii*wRFTCrhtH5Hj4IgY4Y!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/cznYvS5ZCAhXiUknvEuv4ABfDVkidizINW*RoF3bECs!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

![](http://a2.qpic.cn/psb?/V11wIoXg0U0Il1/138Z1i9Qc7seV.TalGZddMaZ5e.gWOwGP7RfmIQOtVE!/m/dG0BAAAAAAAAnull&bo=3AK2AQAAAAADB0s!&rf=photolist&t=5)

After confirming the point,we measure the distance between the Lidar and the box. But during the measurement, our tape was long enough to measure the distance. And we find that the box is near the midcourt line. So we measure the  distance between the midcourt line and the box (noted by D-bm). The sum of this distance and midcourt distance(noted by D-m) is the longest diatance of Lidar.


| D-bm(m)       | D-m(m)        | sum(m)|
| ------------- |:-------------:| -----:|
| 18.7          | 52            | 70.7  |

#### Measurement Error

Our measurement may cause some error in the final distance. Since we get the final distance from the sum of the D-bm and D-m. If the box is not on  the dead ahead position, the final distance will less than the real diatance. Also the data trace process has some delay, the point that the box disappeared may be far away from the real disappeared point.




  