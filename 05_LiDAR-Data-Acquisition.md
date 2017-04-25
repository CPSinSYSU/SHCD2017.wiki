0x00 Set ip address
-------------------
LiDAR transmits data to the laptop through Ethernet. You should set the ip address of you laptop in the same segment with the LiDAR. According to the manual, the ip of our velodyne HDL-32E LiDAR is 192.168.1.201. So, for example, you can set the ip as the following image.
![setip](https://raw.githubusercontent.com/RH-Song/Images/master/setip.png)

0x01 run velodyne viewer
------------------------
Before starting to capture the LiDAR data, you'd better run the velodyne viewer which is the project of your lab2 to make sure that you can recieve the LiDAR data.

0x02 run velodyne pcap
----------------------
Download the [files](https://github.com/CPSinSYSU/SHCD2017/releases/tag/1).

After you can see the LiDAR data on you viewer, run ```./run_pcap.sh```. And then select your ethernet interface.

0x03 replay the pcap
--------------------
Finally, use the replay_pcap.py to replay the pcap file to make sure that you got the right pcap file.

0x04 Q&A
--------
When you run into an error: **cann't find libpcap.so.0.8** or **unable to execute ./Velodyne_pcap: No such file or directory**
It can be solved with the following steps:
```
sudo dpkg --add-architecture i386
sudo apt-get update
sudo apt-get install gcc-multilib g++-multilib
sudo apt-get install libpcap0.8-dev:i386
sudo apt-get install lib32stdc++6
```