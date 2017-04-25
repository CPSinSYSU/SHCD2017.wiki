**Author:Team 2**<br>
(If we are not allowed to add a new wiki to write this article here,please edit it properly,thanks.)
## Scope of application of this article
This article is written for those who use VMWare to run Ubuntu.
The version of our Ubuntu is 14.04.
## Overview of VMWare virtual network
When we install VMware Workstation in the host, there will be 3 pieces of virtual network card VMnet0, VMnet1, and VMnet8 installed respectively by default.Among them the VMnet0's network property is "physical network card" and the VMnet1 network with the VMnet8's properties is "virtual card".By default, the VMnet1 is defined as "host only",the VMnet8 is defined as "NAT network",and,at the same time,the host physical adapter or VMnet0 is defined as a "bridge network".
## Three kinds of networking mode
Details can be read at [深入理解VMware虚拟网络](http://wangchunhai.blog.51cto.com/225186/381225/).
#### 1.birdge(VMnet0)
The virtual machine and the physical machine have the same status, equaling to an independent physical machine.So if the virtual machine wants to connect to the Internet,it requires the real network to have extra IPs.
#### 2.host-only(VMnet1)
It is similar to the NAT mode but there is no physical machine NAT service,which means there would be no gateway.So the virtual machine is in an isolated environment and is not able to connect to the real network.
#### 3.NAT(VMnet8)
The virtual machine shares the host's network by using the physical machine's NAT service.At this point the NAT Service in VMware workstation NAT of physical host must be opened.The host's VMnet8 and virtual machine must be on the same network segment.External computer cannot access to the virtual machine, but we can expose the virtual machine to physical network by setting the forwarding port.

## How to finish this experiment
In this experiment,we are going to establish a connection between LiDAR and the Machine so that they can communicate.So we should use the **bridge** mode.
#### 1.Configure the VMnet0,and bridge it to the wired network card:
"编辑 -> 虚拟网络编辑器 -> 更改设置 –> 将vmnet0的VMnet信息设为**桥接模式**，桥接到的网卡选**有线网卡** -> 确定"<p>
![pic1](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic1.png)<p>
![pic2](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic2.png)<p>
![pic3](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic3.png)<p>
因为之前将vmnet0误删了所以我这里用的是vmnet1，现在看到的vmnet0是后来新建的。
#### 2.Connect the virtual machine to vmnet0 virtual network
"虚拟机 -> 设置 -> 硬件 -> 网络适配器 -> 将网络连接设为**自定义** -> 选择刚才设为bridge模式的虚拟网卡vmnet0（我的是vmnet1） -> 确定"<p>
![pic4](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic4.png)<p>
![pic5](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic5.png)<p>
#### 3.Configure IP address of the Virtual machine
We just need to set it in the same network segment with the LiDAR.<p>
![pic6](https://github.com/Daniel19950520/SHCD2017_Team2/blob/master/05a_pics/pic6.png)<p>
#### 4.Ping the LiDAR
Cause we write the article in the dormitory,we don't have the picture to show the result.You know how to do it.
## Hint
My English is poor...If you have any problems or incomprehension,you can contact to us.Thanks for your reading.Thanks for TAs.Good luck!
