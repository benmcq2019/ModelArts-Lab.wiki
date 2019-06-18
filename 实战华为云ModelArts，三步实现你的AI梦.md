* 斯坦福大学DAWNBench是用来衡量端到端的深度学习模型训练和推理性能的国际权威基准测试平台，相应的排行榜反映了当前全球业界深度学习平台技术的领先性。
* 在最新公布的DAWNBenchmark成绩排名中，在图像识别（ResNet50-on-ImageNet，93%以上精度）的总训练时间上，华为云ModelArts以10分28秒的成绩，比第二名提速近44%，拿下最新全球第一。
* 任何企业想运用人工智能技术就离不开深度学习训练这个核心模块，通常深度学习所需数据量和模型都很大，训练非常耗时，这也在一定程度上阻碍了深度学习应用的开发进度。很多人想了解，想学习人工智能技术都被卡在这步。
* 但是AI真的遥不可及吗？NO、NO、NO。只要你按着我接下来的步骤，半小时就能让你体验下什么是AI、什么是深度学习。
1. 云服务环境简单配置

  超简单的两步：下载对象存储数据库OBS密钥，配置ModelArts访问密钥。目的就是让ModelArts平台可以把相关数据信息啊放到华为云数据库里面，就这么简单的目的，怎么实现呢，如下：
 1）进入我的凭证里面进行下载
![](http://static.zybuluo.com/mcqlyxx/mthnxnc6ppjyvctpoyf4780i/4.jpg)

下载credentials.csv文件

![](http://static.zybuluo.com/mcqlyxx/5p95mtyn9ovqlwklvth79s7a/5.jpg)

执行“新建访问密钥”操作，输入登陆密码和短信验证码后，密钥会自动生成并下载到本地，文件名为“credentials.csv”

2）进入ModelArts输入刚刚下载文件里面的的“Access Key”和“Secret Access Key”信息。
![](http://static.zybuluo.com/mcqlyxx/ov70i157uxc07kmow2im94sb/6.jpg)

![](http://static.zybuluo.com/mcqlyxx/ualml5s3ri07lczqzlnboz04/7.jpg)

输完保存即可
    怎么样是不是三分钟就搞定了！！！接下来的操作嘛十分钟最多啦！！！
    
    二、使用自动学习构建你想识别啥就识别的识别应用
    
    窈窕淑女、君子好逑嘛，我们就来个美女识别咯！！！
    
    1) 创建一个OBS桶，桶名命名为“ai-course-beauty”，同时在创建的OBS桶下创建文件夹“/beauty/wife”。哈哈，一切尽在不言中。
![](http://static.zybuluo.com/mcqlyxx/5hnsb6ucdhfy1ybzbd5fzikc/8.jpg)

命名
![](http://static.zybuluo.com/mcqlyxx/5nr3z1k5xc20uaipl1ku45yx/9.jpg)

打开桶，找到对象菜单

![](http://static.zybuluo.com/mcqlyxx/qdv61ds72qjtkrywunpyma0p/10.jpg)

新建完毕
    2）回到ModelArts直接打开自动学习菜单，点击图像分类下的创建项目。

![](http://static.zybuluo.com/mcqlyxx/uu6lj5hy9uuwbnrldecyd218/11.jpg)

 按箭头点击即可
选择刚刚建好的桶

 ![](http://static.zybuluo.com/mcqlyxx/ip9xy8rfbkoi16aeqhut11wu/12.jpg)



