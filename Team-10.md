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

then we can convert the LiDAR data to Three-dimensional coordinates. Here is the code of recvPacket(), our purpose and the function can be known according to the comments. And we only used the output data which are larger than 55m as data filtration.

```
    for (unsigned block = 0; block < VELODYNE_NUM_BLOCKS_IN_ONE_PKT; block++)
    {
        /*
         *	Each data block begins with a two-byte start identifier,
         *		then a two-byte azimuth value (rotational angle),
         *		followed by 32x3-byte data records.
         */
        // Each frame start with 0xEEFF || 0xDDFF(64线的第二个block)

        if (packet.blocks[block].start_identifier != UPPER_BANK)
        {
            return -1;
        }
        /*
         * integer between 0 and 35999. Divide this number by 100 to get degrees from 0 to 360
         */
        rotational_pos = packet.blocks[block].rotational_pos;        ///每次fire的旋转角

		//计算每次shot中32条线 中的最远距离
		float max_dist = 0.0;

        for (unsigned laser = 0; laser < VELODYNE_NUM_BEAMS_IN_ONE_BLOCK; laser++)
        {

            // 32线激光雷达 一个block就是一个shot
            firingNO = laser;

            heightNO = velodyne_firingOrder_to_heightOrder(firingNO);    //32个子弹对应的高度编号
        #if 0
            printf("DISTANCE_MAXIMUM=%d, DISTANCE_MINIMUM=%d\n",
                   DISTANCE_MAXIMUM, DISTANCE_MINIMUM);
        #endif
            /*
             *	1200 * 0.002 = 2.4m(DISTANCE_MINIMUM可能是车半径估值)
             *	250  * 0.002 = 0.5m
             *	60000 * 0.002 = 120m
             */
            //#define DISTANCE_MINIMUM	250
            if (packet.blocks[block].lasers[laser].distance && packet.blocks[block].lasers[laser].distance<DISTANCE_MAXIMUM
                    && packet.blocks[block].lasers[laser].distance && packet.blocks[block].lasers[laser].distance>DISTANCE_MINIMUM)
            {
                // contains two bytes of distance information in .2 centimeter(0.002m) increments
                distance = absf((packet.blocks[block].lasers[laser].distance) * DISTANCE_RESOLUTION);
                corredistance = distance + distCorrection[firingNO];         //激光点距离

				//记录32条线中的最大值
				if (corredistance > max_dist)max_dist = corredistance;

                /*
                 *	one byte of intensity information (0 – 255, with 255 being the most intense return).
                 *	A zero return indicates no return up to 65 meters
                 */

                intensity = packet.blocks[block].lasers[laser].intensity;

                /* START TODO: you need to fix the following code
                 *
                 */
                /*sin_theta = 0;				// 原始方位角
                cos_theta = 0;
                sin_ctheta = 0;
                cos_ctheta = 0;
                sin_omiga = 0;
                cos_omiga = 0;*/
		sin_theta  =  sinAzimuth[rotational_pos];
		cos_theta  =  cosAzimuth[rotational_pos];
		sin_ctheta =  cor_sinAzimuth[firingNO][rotational_pos];
		cos_ctheta =  cor_cosAzimuth[firingNO][rotational_pos];
		sin_omiga  =  sin_vertCorrection[firingNO];
		cos_omiga  =  cos_vertCorrection[firingNO];		
	
                // 极坐标映射到直角坐标
                /*shotobj.pt[heightNO].x = 0;
                shotobj.pt[heightNO].y = 0;
                shotobj.pt[heightNO].z = 0;
                shotobj.pt[heightNO].x -= 0;
                shotobj.pt[heightNO].y += 0;*/

		shotobj.pt[heightNO].x  =  corredistance * cos_omiga * cos_ctheta;
		shotobj.pt[heightNO].y  =  corredistance * cos_omiga * sin_ctheta;
		shotobj.pt[heightNO].z  =  corredistance * sin_omiga;

		shotobj.pt[heightNO].x -=  horiz_offsetCorrection[firingNO] * cos_theta;
		shotobj.pt[heightNO].y +=  horiz_offsetCorrection[firingNO] * sin_theta;
		
                // m to cm
                /*shotobj.pt[heightNO].x *= 0;
                shotobj.pt[heightNO].y *= 0;
                shotobj.pt[heightNO].z *= 0;*/
		shotobj.pt[heightNO].x *=  100.00;
		shotobj.pt[heightNO].y *=  100.00;
		shotobj.pt[heightNO].z *=  100.00;

                //shotobj.pt[heightNO].i = 0;
		shotobj.pt[heightNO].i   =  intensity;
		
                /* END TODO: you need to fix the above code
                 *
                 */
                 
                shotobj.pt[heightNO].point_type = POINT_TYPE_INITIAL;

                // set circle id
                shotobj.pt[heightNO].circleID = laser;
                float pt_x = shotobj.pt[heightNO].x;
                float pt_y = shotobj.pt[heightNO].y;
                shotobj.pt[heightNO].rad = sqrt(pt_x*pt_x + pt_y*pt_y);
                shotobj.pt[heightNO].tan_theta = pt_y / pt_x;
            }
            else
            {
                // like the center of Lidar
                shotobj.pt[heightNO].x = 0;
                shotobj.pt[heightNO].y = 0;
                shotobj.pt[heightNO].z = 0;
                shotobj.pt[heightNO].i = 0;
                shotobj.pt[heightNO].point_type = POINT_TYPE_INITIAL;
                shotobj.pt[heightNO].point_type |= POINT_TYPE_INVALID;
            }
            /*
             * 16线激光雷达一个packet有24条laser，相邻2个shot归为一个block
             *	scanobj.shots[i] 16线包含16个点
             * for the 2rd shot in the same block, use the previous calculated Azimuth
             */

        /*
         * scanobj.shots[i] 包含一个block的32个激光点数据(64线则包含相邻两个block的64个点)
         * 16线激光雷达一个block的第二个shot
         */
        }
		//输出每次shot中的最大距离
		//printf("%f\n", max_dist);
		if (max_dist > max_distance)max_distance = max_dist;

        velodyne_data.shots.push_back(shotobj);
    }
		//输出每个包里面的距离最大值
		if(max_distance>55.0)
		printf("%f\n",max_distance);
```

### Result ###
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


基本资料 [Team10](http://pan.baidu.com/s/1ctRRdW)

 