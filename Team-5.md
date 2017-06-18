Contact e-mail: 843074376@qq.com

| Name | Student ID |
| :-------------- | :------------ |
| Chenwei Gao(高晨炜) | 14353064 |
| Baogeng Jia(贾宝更) | 14353114 |
| Xiaobo Jin(金小博) | 14353122 |
| Jinming Liu(刘锦明) | 14353200 |
| Zhuangyi Tan(谭壮益) | 14353281 |
| Xurui You(游旭锐) | 14353371 |
| Changming Lan(蓝常明) | 14353128 |
| Xuebin Zheng(郑学斌) | 14353422 |
| Boyi Zheng(郑博仪) | 14353418 |

## Lab02 ##
1. In order to get the dot cloud of the lidar, we need use the mathematic algorithm to calculate x,y,z.
2. Besides, we need take the offset-correction into consideration. Thus, after calculating the x,y,z, we add the offset of the lidar to make the result more accurate.
3. The outcome is listed below. The first picture is shot when running the dataset Vel_32_WRC_cone.pcap. The second picture is shot when running the dataset Vel_32_20161010175610.pcap.
![](https://raw.githubusercontent.com/843074376/images/master/2017-04-13%2023-38-44%E5%B1%8F%E5%B9%95%E6%88%AA%E5%9B%BE.png)
![](https://raw.githubusercontent.com/843074376/images/master/IMG_9023.JPG)</br>

# <center> Measurement scheme on LiDAR(HDL-32E)’s highest and lowest height</center >
### HDL-32E主要参数:

①波长905 nm

②测量范围测量范围70 m [1m ~ 70m)

③激光器数32个

④水平视野360°

⑤垂直视野+10.67 ~ -30.67°

⑥距离精度<2 cm (在25 m时1δ)

⑦扫描频率10 Hz帧速率

⑧每秒输出700000像素

⑨测量范围70m

⑩一般精度+/-2cm

<img alt="Img.1" title="Img.1" src="https://raw.githubusercontent.com/843074376/images/master/图片2.png" width = "50%" />
<img alt="Img.2" title="Img.2" src="https://raw.githubusercontent.com/843074376/images/master/图片3.png" width = "50%" />

### 测量方案

由Img.2可知，θ角即为HDL-32E的垂直视野40°，假设我们把雷达放置在足够高的地方，由水平距离被测物体为已知的测量范围70m，不断接近被测物体，当雷达返回数据根据Img.1换算成直角坐标并且拥有最大/小的z值时，所得数据为最高与最低探测距离。
由于还要考虑传播介质对激光雷达的响应的消耗，以及虚警的影响，应当设计一个更加合适的信噪比，增加测量精度。

### 详细操作
在使用中有任何问题，欢迎反馈给我，可以用以下联系方式跟我交流
<img alt="Img.3" title="Img.3" src="https://raw.githubusercontent.com/843074376/images/master/图片1.png" width = "80%" />
* 第一步：由于在实际生活中，角度为负角的探测部分一般都是地面，并不存在这么多的足够低的地方让我们去测量，这种时候，我们可以采用用上半部分（角度为+δ）来估算下半部分（40-δ）的部分；
* 第二步：将雷达放置在距离被测物（足够高的高楼）足够远的地方，使之刚好能接收到自己的信号（显示屏出现一个点），（即实际最远探测距离Lmax）;
* 第三步：移动雷达，使之接近被测物；
* 第四步：当显示屏出现模块状物体并且规模在竖直方向不断变化时，记录它的竖直方向上的值；
* 第五步：当记录值不变时，得到一串连续的数据，其中最大值即正数角度方向上的最高值，根据数学方法，不难的到下半部分的高度。

期末总结压缩包下载链接：https://pan.baidu.com/s/1boQJ7w7
密码：ukq8