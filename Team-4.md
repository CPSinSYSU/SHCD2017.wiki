Contact e-mail: 2044299943@qq.com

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