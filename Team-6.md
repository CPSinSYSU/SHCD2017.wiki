| NAME | ID |
| ---- | :--: |
| Peijian Liao(Leader) | 14353172 |
| Ziliang Zhang | 14353411 |
| Ziyu Zhang | 14353412 |
| Beichuan Wang | 14353288 |
| Zaiming Long | 14353214 |
| Fachao Ma | 14353232 |
| Mingzhe Xiao | 14353331 |
| Xinming Huang | 14353103 |
| Shutong Li | 14353145 |
## Report on LiDAR Driver  
### Run file "run.sh", Repeat “Go to the folder “pcap” and Run the python script with the result” and Get the result graph  
![](http://a2.qpic.cn/psb?/V10xhQuy3m7suY/6H*fg1g3jpxCSN5653yFKLA6uKIqzyJrUW4TS*bKvkI!/b/dGkBAAAAAAAA&ek=1&kp=1&pt=0&bo=IANzAgAAAAADF2A!&tm=1492156800&sce=60-1-1&rf=viewer_4)  
### Problem
<code>$  sudo chmod u+x run.sh </code>  
<code>$  sudo chmod 777 run.sh</code>  
Although these two command lines let me get the highest authority of "run.sh";  
However,because there is no modification of the nature "Allow file as a program"  
 of the document "Velodyne_viewer";  
So I always run the run.sh file is always prompted to "Permission denied"!  
## Measurement scheme on LiDAR(VLP16/HDL-32E)'s longest distance  
<pre>The HDL-32E creates 360° 3D images by using 32 laser/detector  
pairs whose housing rapidly spins to scan the surrounding environment.</pre>
<pre>This design allows for the lasers to each fire thousands of times per  
second, providing a rich, 3D point cloud.</pre>
<pre>Digital signal processing and waveform analysis provide high accuracy,  
extended distance sensing and intensity data.</pre>
<pre>The HDL-32E uses a direct drive motor system, employing no belts or  
chains in the drive train, to improve reliability and reduce  
maintenance. The unit provides:</pre>
<pre><code>• A 360° horizontal field of view (FOV)
• A 41.3° vertical FOV
• Usable returns up to 70 meters</code></pre>  
![](http://a3.qpic.cn/psb?/V10xhQuy3m7suY/jHtIoDFR2x9*HCOQTuD6w8QNtXpkrqf90JI0Ef.3Fkw!/b/dGoBAAAAAAAA&ek=1&kp=1&pt=0&bo=gAFrAAAAAAADF9g!&tm=1492614000&sce=60-1-1&rf=viewer_4)  
<pre>Radar can be placed in areas where high moderate (allowing in vertical  
movement).There is a certain distance from the Angle of the measurable  
vertical Angle for radar is given for + 10.67 ~ -30.67(41.3° vertical  
FOV).</pre>
<pre>Avoid that other Angle measuring distance is different from 0 degrees,  
we measure all the Angle.</pre>  
### Step1:  
<pre>Measurement using a small board to ensure that the vertical we send  
small wooden wearing empty a line, the other end of it pin by radar.</pre>  
![](http://a3.qpic.cn/psb?/V10xhQuy3m7suY/Ho6HrRsosWhcmcEc5VNRntDst3YD*3QLqoRfIhdrWKg!/b/dGoBAAAAAAAA&bo=awFNAQAAAAARBxY!&rf=viewer_4)
### Step2:
<pre>We open the radar after holding a small board back slowly until data  
acquisition cannot detect small boards. Small board line with small  
planks always stay vertical Then we can return to furthest distance  
which can catch the small board.</pre>
### Step3:
<pre>According to the online, radar distance accuracy < 2 cm, so every time  
we move the board will be moved to 1 cm or 0.5 mm (can use tape measure,  
you don't have to every time to go again to test mobile distance), until  
it is concluded that the longest distance for the horizontal angel.</pre>
### Step4:
<pre>The angle from the angle of the ground level is the longest distance,  
and the distance in each direction in the radar sector should be measured  
again to reduce the error.
