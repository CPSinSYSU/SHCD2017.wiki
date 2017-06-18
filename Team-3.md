### Information for the team members


|  Name  |  student ID  |
|--------|:-------------|
| Mingda Xian  |  14353323    |
|Yiming Chen|14353042|
|Xiangnian Liu|14353206|
|Boya Nie|14353241|
|Tianxiang Meng|14353239|
|Liangjun Zhang|14353394|
|Yunke Wu|14353320|
|Jiakun Liang|14353163|
|Jianhui Tan|14353278|

|  Name  |  分工 |
|--------|:-------------|
|咸明达|实验配置与驱动代码修改，实验课pre|
|陈益铭|测量方案设计与数据采集，理论课pre|
|刘湘念|数据分析|
|聂博雅|实验配置与驱动代码修改，实验课pre|
|孟天翔|数据分析|
|张亮军|测量方案设计与数据采集，理论课pre|
|吴云柯|实验配置与驱动代码修改，理论课pre|
|梁嘉坤|数据分析|
|谭建辉|数据分析|

### LAB 02 LiDAR Driver
## comprehensive of the code
First,we found that the code we need to finish is in the second loop,so what we should do is to translate the index in polar coordinates to that in rectangular coordinates.As we have calculated the equation in class,we only need to find out how to get the data such as distance and angle.Since that the TAs has provided us with some reminders,we use the arrays in PPT,and finish our job.
## The result
![Markdown](http://i4.buimg.com/592097/08db387f03021a8c.png)
## The problem we occured
we have some problems in configuration before writing.Some profiles is not in the right folder and Caused some trouble.However,the instruction is very clear,so it didn't cost us too much time.The biggest problem is how to Ger the data,and the meaning of XY's offset.We discussed a long time and resolve it. 


### Measurement scheme on LiDAR(VLP16/HDL-32E)’s longest distance
>Team3
## 雷达相关参数  
- Dual Returns 
- ± 2 cm accuracy
- 1kg (plus 0.3kg for cabeling)
- 32 Channels
- 80m-100m Range
- 700,000 Points per Second
- 360° Horizontal FOV
- +10° to -30° Vertical FOV
- Low Power Consumption
- Rugged Design

## 视场角  

![](http://i1.piimg.com/567571/9d921603eb5cd632.png)    
  Fig.1   

![](http://i1.piimg.com/567571/302f8275157e4dd0.png)     
  Fig.2  

角度theta即为视场角（Field of View），它反映了雷达的激光束所能涵盖的最大角度范围。

## 测量方案
由Fig.1中可以看到，假设此刻雷达距离物体的距离为其最大距离，记为dmax，激光束与物体的交点分别为A,B.  

从设备参数我们可以知道，雷达的垂直视场角为+10° to -30° ，根据Fig.2极坐标到直角坐标的转换可以算出此刻A点的直角坐标值，此时的R即为已知的dmax；  

接下来，就需要移动雷达来检测其真正所能测量到的长度范围，在雷达远离物体的时候，-30° 的激光束会射到地面，此时无法利用该光束来判断距离，于是选择+10° 的激光束来测量距离。  

具体步骤为：
不断移动雷达，从Lab03可以知道，对于每个点都可以得到对应的直角坐标，我们需要一直判断得到的点的坐标与已知的点A的坐标是否一致；  

但考虑到雷达在每秒可以采集到700,000个点，计算量很大，因为A是激光束所能到达的最高点，那么对应Z坐标的数值最大，于是可以只比较Z坐标来判断是否达到最大值；  

当测量值和已知的值相等时，就可以得出雷达所能测量的最远距离。


【注】这里的方法是已知理论上的最大长度，根据最大长度得到了已知点A的坐标，若是无法得知最大距离，要通过实验来测得，具体方法概述如下：
当测量范围超出雷达所能测量的范围时，激光束发射出去后，不会受到反射回来的信号，凭此可以判断雷达的最大测量长度；
此方法的前提是要有足够高的目标物体作为激光束的反射面，根据数学知识可知，随之雷达不断远离物体，视场角虽然不会变大，但其所能检测到的物体的高度会不断增大。

## 数据分析
第一步 过滤器滤波
实验要求是只需要正前方的数据，也就是说滤波是有范围的，这里用的方案是按点的分布强行划分范围，为±45°。

![](http://i2.muimg.com/1949/ea7b203e532a9be2.png)

去除了范围外的点后，剩下的全部都是雷达扫描出来的点（并不是后期画上去的）。之前我用的是类似腐蚀的方法来做的滤波，但是效果一直没有，计算量还太大，算法太复杂，最后舍弃。（代码还在不过被注释）。
最后通过不断检查点位置的规律（就是不停的打印点的位置），强行得出结论，因为雷达在扫描到没有东西的地方时虽然会打印点，但是位置会很低，所以就根据z轴的位置做了最后的滤波。（效果依然只是一般，但是要继续提升效果，就只能慢慢往下试，而且和雷达位置有很大的关系）。

![](http://i1.buimg.com/1949/89af42c8ba5cf6a6.png)

最后剩下的点就全部都是箱子的点的了，可以把扫描到的非零的点全部用于计算。

![](http://a2.qpic.cn/psb?/V13jFUDG3JAwon/Lt2*s5sSPWahz6xVI*TL5mRVJ8JCCyUIGkudJ8D1gPY!/m/dHEAAAAAAAAA&ek=1&kp=1&pt=0&bo=zAJ2AQAAAAARF5k!&tm=1497517200&sce=60-4-3&rf=0-0)

因为蓝色点是我们所需要的，所以在画蓝点的时候，进行距离信息的打印，同时对于打印的每一帧记录一个Z的最大值z_max，然后计算其对应的水平距离distance，然后tan值为z_max/distance。将其与tan10°进行比较来进行验证。

![](http://a4.qpic.cn/psb?/V13jFUDG3JAwon/Q8dsaan9CVwzPi7vDg1TsJxNgQ.dX0WT1nKfxEIXV24!/m/dGsBAAAAAAAA&ek=1&kp=1&pt=0&bo=dgKRAAAAAAARF8U!&tm=1497517200&sce=60-4-3&rf=0-0)

![](http://i2.muimg.com/1949/d479b4af843b30f3.png)

在快速的运算中截下了一部分。
arctan（0.177587） = 10.07°...
可以发现结果基本符合。

小组的基本资料在 [Team3.zip](https://pan.baidu.com/disk/home?errno=0&errmsg=Auth%20Login%20Sucess&&bduss=&ssnerror=0&#list/vmode=list&path=%2F).中

