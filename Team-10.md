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

&emsp;&emsp;  All the issues we need can be found in the package provided by TAs. We downloaded the zip file from Baidu Netdisk and unzip it in ubuntu.Then we follow the steps mentioned on the wiki page to build the runtime environment. <br/>Undoubtedly,we were faced with some problems,such us:
<br/>**1. Some apt cannot be updated.**
<br/>**2. There's no response when we run the python script to replay the pcap.**
<br/>Fortunately, we found the solutions from the wiki:
<br/>**1. We search for 'Ubuntu 16.04换中科大源' and then change the apt source.**
<br/>**2. We noticed that it should be python2 to run the python script to replay the pcap.**

&emsp;&emsp;  After build successfully,we run `run.sh` in the bin file. We get the result:

![](https://thumbnail0.baidupcs.com/thumbnail/a2b83c857cea9d8268910dae7cbe1de1?fid=2520034666-250528-837867607004519&time=1492614000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-lLLcWkFfTlwD26HHidaJ4P4X128%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2527641732251852651&dp-callid=0&size=c710_u400&quality=100)

### 2. Implement of recvPacket()

&emsp;&emsp;  After building the environment, we would implement the recvPacket(). The main purpose of this function is to restore the LiDAR data from polar coordinates to Three-dimensional coordinates. The relation between them is showing below:

![](https://thumbnail0.baidupcs.com/thumbnail/f57f709d18f6d37e8f7902e3a7589a0d?fid=2520034666-250528-998930783862267&time=1492614000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-BPMJl3RUrZwjOFhtIbdii%2Fw2ApY%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2527924300309494866&dp-callid=0&size=c710_u400&quality=100)

then we can convert the LiDAR data to Three-dimensional coordinates. 

#### result
    run run.sh and replay the pcap data.

![](https://thumbnail0.baidupcs.com/thumbnail/619597fe68bd86c80b25f40ad1914a32?fid=2520034666-250528-521699310898688&time=1492617600&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-sLniysil4tP%2BPgBx3CrXhwdOp64%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2528091040936210965&dp-callid=0&size=c710_u400&quality=100)

![](https://thumbnail0.baidupcs.com/thumbnail/c2b7a58a311cb9c916a6b73b1a24411c?fid=2520034666-250528-667551697972690&time=1492614000&rt=sh&sign=FDTAER-DCb740ccc5511e5e8fedcff06b081203-ym%2FyrvyWBczm3Aiw4Z7nq5J56S0%3D&expires=8h&chkv=0&chkbd=0&chkpc=&dp-logid=2528008256957547353&dp-callid=0&size=c710_u400&quality=100)
