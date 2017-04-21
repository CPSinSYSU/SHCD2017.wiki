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

<br/>We can see a point in the middle when we replay the .pcap file:
![](http://a1.qpic.cn/psb?/V13tkfaJ4efPrA/NDx5TsCEA6ufBo2o3GUFav1RpBEZjIfpAsM0DAjkLd0!/b/dBcBAAAAAAAA&bo=FgNGAgAAAAADB3M!&rf=viewer_4)


### 2. Implement of recvPacket()

&emsp;&emsp;  After building the environment of the project, we then implemented the *recvPacket()* function in velodyneDriver.cpp. The main purpose of this function is to restore the LiDAR data from polar coordinates to Three-dimensional coordinates. The relation between them is showing below:
![](http://a3.qpic.cn/psb?/V13tkfaJ4efPrA/wpotFRXGH9WeEUXFg16l9E.XSHqD3Luc4xHDhQcbS6w!/b/dBkBAAAAAAAA&bo=WwH.AAAAAAADB4Y!&rf=viewer_4)

then we can convert the LiDAR data to Three-dimensional coordinates. 

#### result
    run run.sh and replay the pcap data.

![](https://thumbnail0.baidupcs.com/thumbnail/619597fe68bd86c80b25f40ad1914a32?fid=2520034666-250528-521699310898688&time=1492617600&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-sLniysil4tP%2BPgBx3CrXhwdOp64%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2528091040936210965&dp-callid=0&size=c710_u400&quality=100)

![](http://a3.qpic.cn/psb?/V13tkfaJ4efPrA/porwWPwmpZcZor*QD*E0c6DiqKs9*fdsOD6ahlH3QRQ!/b/dB8BAAAAAAAA&bo=IAN0AgAAAAADAHA!&rf=viewer_4)
