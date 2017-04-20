Contact e-mail: 908583676@qq.com

NAME          |ID
--------------|-------
Jintao Lu(Leader)|14353216
Peishi Lin |14353181
Ling Deng |14353051
Peidian Gu |14353069
Ruimin Liu|14353204
Binyang Liu |14353194
Chuangxiong Zhou |14353428
Shanshan Xiao |14353332


## Report on LiDAR Driver

### how to understand and edit codes?
Assign data taken from packets to sin values and cos values of angle OMIGA and THETA. OMIGA is intersection angle between X-Y plane and firing radial. THETA is intersection angle between projection in X-Y plane of radial and X axis. CTHETA is THETA that is reclaimed.
Therefore, we can transfer angles and distances to x,y,z values of the position that radial reflect from. Moreover, offsets of x,y,z values should be considered during transition.
Finally, intensity should be assigned as well.
### Issue that we met with and How to deal with it
* According to the steps wiki offers，it caused an error like <mark> `set socket thread sched ERROR,status=22` </mark>
  * Solution: We should extract the source file in the environment of Ubuntu rather than Windows'.
* The correct step after environment installation
  1. The First Step
      ```
      cd sourcefile/build
      cmake -DCMAKE_INSTALL_PREFIX=`pwd`/../ ..
      make
      make install
      ```
  2. The Second Step
      ```
      cd source/pcap
      python replay_pcap.py Vel_32_WRC_cone.pcap
      //Before We run the program run.sh,We should run the data through command above.
      ```
  3. The Third Step
      ```
      cd sourcefile/bin
      sudo chmod u+x run.sh
      ./run.sh
      ```

* The Result of Lab2
  ![result](http://onxdlp2lu.bkt.clouddn.com/sdcs/jpgWeChat%20Image_20170413135744.png)

## Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance
### 测量分辨率
Resolution of radar is a significant property which presents how accuracy the radar can be in horizontal plane. Its specific performance is shown in the exemplification below. The angle a is the intersection angle between two rays can be perceived by radar exactly.
![1](http://onxdlp2lu.bkt.clouddn.com/%E8%BD%AF%E7%A1%AC%E4%BB%B6.png)
<br>
So, how we test the resolution in a simply way?<br>
Well, my team excogitated a scheme to figure out this problem. What we need is an arc-shaped hindrance in an extensive place, as the figure shows.<br>
![2](http://onxdlp2lu.bkt.clouddn.com/%E8%BD%AF%E7%A1%AC%E4%BB%B62.png)
The specific plan is:<br>
Step 1: Records the number N of rays firing on the hindrance. The number is to be counted according to the short distance firing back because our testing is in an extensive place.
<br>
Step 2: Calculates the average arc length:
<center><p>l=L/N</p></center><br>
Step 3: Calculates the angle a ：a = 180*l/(π*R)
<br>
Put another way，a shows the accuracy of radar which is all named resolution. Their values are inverse.<br>

### 测量距离

Detection range of radar is a significant property which presents how long the radar can detect in space. Due to the energy of rays from radar is not infinitive and the energy is weaker and weaker along the radial, the range that radar can detect is limited.
Here are some factors I guess may have influence on the range:
* Medium. The range may be various in the grip of medium outdoor particularly since the weather can change.
* Radius of curvature 
* ...

So, how we test the range in a simple way?<br>
Well, my team excogitated a scheme to figure out this problem. What we need is a plank hindrance in an extensive place, as the figure shows.<br>
![01](http://onxdlp2lu.bkt.clouddn.com/%E8%BD%AF%E7%A1%AC%E4%BB%B6Photo.png)
Assumption: weather: clear and sunny
The specific plan is:
Step 1: Records the farthest Dis1 when the longest distance that can detect the whole plank.<br>
Step 2: Move about R-Dis1 to close to line3, which
<p style="align:center;"><strong>R=((r^2+Dis1^2)^(1/2)</strong></p>

Step 3: Verify R. Choose any place to test if there is a part of plank can be detected. If so, shorten R and verify again until no part can be detect.