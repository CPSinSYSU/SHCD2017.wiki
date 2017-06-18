# 基于Velodyne 32线雷达的探测参数测量

Contact e-mail: 908583676@qq.com<br>
<strong><a href="http://pan.baidu.com/s/1slwLfqt">小组报告下载地址</strong><br>
名字          |学号
--------------|-------
卢锦涛(Leader)|14353216
肖姗姗 |14353332
林佩诗 |14353181
邓玲 |14353051
辜培钿 |14353069
刘瑞敏|14353204
刘斌阳|14353194
周创雄 |14353428


## 实验配置
### 遇到的问题和解决方案
* 根据wiki上提供的步骤，有一些错误，如<mark> `set socket thread sched ERROR,status=22` </mark>
  * 解决方案：在放入TA给的源文件的时候不应该在window环境下解压，而是在Ubuntu里面解压。
* 正确配置实验环境的步骤
  1. 第一步
      ```
      cd sourcefile/build
      cmake -DCMAKE_INSTALL_PREFIX=`pwd`/../ ..
      make
      make install
      ```  
  2. 第二步
      ```
      cd source/pcap
      python replay_pcap.py Vel_32_WRC_cone.pcap
      //Before We run the program run.sh,We should run the data through command above.
      ```
  3. 第三步
      ```
      cd sourcefile/bin
      sudo chmod u+x run.sh
      ./run.sh
      ```

* 实验配置最后的结果
  ![result](http://onxdlp2lu.bkt.clouddn.com/sdcs/jpgWeChat%20Image_20170413135744.png)

## 理解实验
### 理解并编辑代码
我们将从数据包获得的数据分配给角度OMIGA和THETA的sin和cos值。OMIGA是X-Y平面和设计方向之间的夹角。THETA是设计方向和X轴的X-Y平面中的投影之间的交叉角。CTHTA是收到的THETA值。
因此，我们可以将角度和距离转移到射击方向反射位置的x,y,z值上。此外，在转换期间应该考虑到这三个值的偏移。最后分配强度。

### 代码实现
```
/* START TODO: you need to fix the following code
*
*/
sin_theta = sinAzimuth[rotational_pos];// 原始方位角
cos_theta = cosAzimuth[rotational_pos];
sin_ctheta = cor_sinAzimuth[firingNO][rotational_pos];
cos_ctheta = cor_cosAzimuth[firingNO][rotational_pos];
sin_omiga = sin_vertCorrection[firingNO];
cos_omiga = cos_vertCorrection[firingNO];

// 极坐标映射到直角坐标
shotobj.pt[heightNO].x = corredistance*cos_omiga*cos_ctheta;
shotobj.pt[heightNO].y = corredistance*cos_omiga*sin_ctheta;
shotobj.pt[heightNO].z = corredistance*sin_omiga+vert_offsetCorrection[firingNO];
shotobj.pt[heightNO].x -= horiz_offsetCorrection[firingNO]*cos_ctheta;
shotobj.pt[heightNO].y += horiz_offsetCorrection[firingNO]*sin_ctheta;


// m to cm
shotobj.pt[heightNO].x *= 100;
shotobj.pt[heightNO].y *= 100;
shotobj.pt[heightNO].z *= 100;

shotobj.pt[heightNO].i=intensity;

/* END TODO: you need to fix the above code
*
*/
```
## 32线雷达最远距离测量方案
我们组选择的是<mark>测量雷达可以探测的最大距离</mark>，最本质的方法是将<mark>雷达平放</mark>，观察点消失与出现的临界，并记录这里的距离值，并且应用XOY平面上的雷达光束。<br>
假设雷达摆放时不平整或者地面有弧度，可能会导致小小角度相对于我们所谓的“平放”，因此，我们又增加了有<mark>小仰俯角</mark>的雷达放置方法，经过TA的建议，我们仰俯放置时应多取一些偏角，而不是仅仅取一个值，所以改进后的方案比原来更加完善，相对于平放的角度变化梯度也较小。当然，待检测物品不仅仅只有一个箱子，在探测初期，需要三个人和箱子站在一起以缩小区间，待区间确定，再以箱子为终极目标，进行单点探测，这样做的好处是，避免在实验初期因为分辨率而造成的目标点闪烁，无法确定位置的情况，可以将探测到三个人的临界距离作为区间上限，这样可以提高效率，以及给viewer上的图像稳定时间。考虑到以上几个方面制定的最终方案，其示意图为下图，黑色线为同一平面上打到不同物体的雷达光束，红色线是XOY平面上的线，图中展示了三类放置方式。
![shema](http://onxdlp2lu.bkt.clouddn.com/SHCD1.png)

## 实验过程
### 实验情况
一个人在电脑连接雷达观测并接受数据，另外两个人和箱子则不断的移动箱子，观测纸箱在图中消失的临界值，记录并抓包。

<table>
<tr>
    <th></th>
    <th>天气情况</th>
    <th>目标物</th>
    <th>雷达放置方式</th>
    <th>附近干扰</th>
</tr> 
<tr>
    <td>Day1</td>
    <td>阴天</td>
    <td>三人和纸箱</td>
    <td>平放</td>
    <td>无</td>
</tr> 
<tr>
    <td>Day2</td>
    <td>暴晒</td>
    <td>两人和纸箱</td>
    <td>平放、俯仰</td>
    <td>雷达右侧有人投掷铅球</td>
</tr> 
</table>

## 实验数据分析
在之前获得了三个数据包，分别是平放雷达、仰角和俯角三个数据包，回溯到viewer进行观测，并输出x,y,z,distance和intensity，发现一些规律：
* intensity的值只有5，63,100这三个值，根据观察，z=0平面，限定xy范围后的值以63居多，因此我们可以说63的返回值，是指雷达光束打到了纸箱上的值。
* 在观察到临界点时，我们立刻停止，并观察此时后面打印出的值，发现88是所有临界点取值的众数。
* 打印出的距离，从70几到100几都是存在的，但是100多的值是少数，所以，这可能是干扰点或不稳定的点。

## 工程代码解析
1. 程序接受到数据之后（thread.cpp)，（driver.cpp）判断该数据是否是新的一周数据，若每一周的packet有180个以上，则将该数据写入缓冲区。接着找到下一周数据的开始，记录这一周数据内的packet数目（其中该操作中已将每一个点的值如x,y,z,强度等赋予给了DataRaw这个基类）。
2. 与此同时，scanner.cpp将DataRaw（上面提到的）的值拷贝（memcpy函数）给DataStruct这个基类，之后Draw.cpp根据DataStruct这个基类的值进行读取并画图。<br>
下面是大致的流程图：
![流程图](http://onxdlp2lu.bkt.clouddn.com/u%E5%B7%A5%E7%A8%8B%E6%BA%90%E7%A0%81%E6%B5%81%E7%A8%8B%E5%9B%BE.jpg)

## 滤波器设计和滤波后结果
### 设计
设置滤波条件
1. 取XOY平面60°到90°范围的点，即y>sqrt(3)*|x|&&x>0。这一条件限制了范围，这个范围是根据viewer观察和当天的实际情况而定的，因为操场边有铁网以及其他建筑物，林外通过箱子是确定在第一象限的所以可以直接限定x>0。所以这一步减去了一些稳定固有干扰点的存在。
2. 取intensity=63的点。因为根据观测结果发现只有3个值:5/63/100。根据临界点的数据输出，intensity的众数为63，而临界点的时候箱子在人的前面，故intensity=63代表是打在箱子上的点。
> Intensity的值与雷达参数、目标物本身的散射强度、气象目标到雷达距离、以及波束在传播过程中受大气介质的衰减有关。
3. 距离范围为[60,130]。因为观察到很多distance都大于70，所以我们将下限调到60，一方面减少冗余点的出现干扰观察，一方面有不会太远。同时distance的值几乎没有大于130的，因为这个大概是操场尽头，所以大于它的distance出现是不太可能的。
4. 加上z轴方向的限定，使z是在0上下波动的值，区间是[-10,10]。因为经过理论计算，70m开外的箱子顶端返回的z值也不会大于3cm

### 代码设计
```
//if里面是限定语句
if(y>sqrt(3)*abs(x) && x>0 && z<10 && distance<130 && distance>60 && intensity==63){
    //TODO输出结果
}else{
    //不符合条件的点全部置为0
}
```
### 滤波后结果
![result](http://onxdlp2lu.bkt.clouddn.com/SHCD212.png)
<br>红框代表箱子（被测物体），矩形代表雷达

### 滤波后的点参数结果
![结果](http://onxdlp2lu.bkt.clouddn.com/SHCD%E5%BE%AE%E4%BF%A1%E6%88%AA%E5%9B%BE_20170618165156.png)
<br>上图中，从左都右的五个数据分别代表了x,y,z,distance,indensity。<br>
蓝色框代表没有采用的数据，可以看到她们的x值远远不符合要求，不靠近箱子的位置。<br>
红色框是所需要的数据，z值接近为0是因为距离很远导致的角度偏差，可以忽略不计物体高度。

### 数据结果和真实结果比较
<table>
<tr>
<th>人工测量</th>
<th>雷达探测</th>
<tr>
<tr>
<td>103.4m</td>
<td>88.229m</td>
</tr>
</table>

### 实验结果误差分析
* 原因一：天气。说实话，记得天气这个导致误差是我本人第一次在班级提到，但是我们实验的天气蛮好并未受其影响。
* 原因二：雷达返回值不准确。雷达可能接收返回光束，并不能完美对距离进行评估，这个是有一定局限性的。
* 原因三：分辨率。可以将雷达发出的光束看成一个网，越远网上面的洞就越大，所以可能就会忽略一些东西，因此造成某些静止物体的探测也是不稳定，出现闪烁点。
* 原因四：人眼观测方式。虽然加入人工找临界点是一个比较耗时耗力，但比较稳妥的方法，可是人注意力的分散还是会导致点选取的不准确性，这里就要多取几组数据，构建众数区间，再取均值处理了。




