    中国的骄傲，华为的自豪
    -----------
    
      斯坦福大学DAWNBench是用来衡量端到端的深度学习模型训练和推理性能的国际权威基准测试平台，相应的排行榜反映了当前全球业界深度学习平台技术的领先性。
    
    在最新公布的DAWNBenchmark成绩排名中，在图像识别（ResNet50-on-ImageNet，93%以上精度）的总训练时间上，华为云ModelArts以10分28秒的成绩，比第二名提速近44%，拿下最新全球第一。
    
    任何企业想运用人工智能技术就离不开深度学习训练这个核心模块，通常深度学习所需数据量和模型都很大，训练非常耗时，这也在一定程度上阻碍了深度学习应用的开发进度。很多人想了解，想学习人工智能技术都被卡在这步。
    
    但是AI真的遥不可及吗？NO、NO、NO。只要你按着我接下来的步骤，一个小时就能让你体验下什么是AI、什么是深度学习。
    
    首先进入华为云（不知道在哪？百度一下即可出现）
    ![](http://static.zybuluo.com/mcqlyxx/d59nwdga1f9ajvl2q6xuf5ow/1jpg.jpg)
                       没事百度下
    点击进入，注册个你最爱的账号，收费么？NO、NO、NO。还有400元的新手礼包等你领。
    ![](http://static.zybuluo.com/mcqlyxx/ghq9wi3gksrfgjcw5wp54ris/2.jpg)
    必须点啊
    礼包在哪里呢？
     ![](http://static.zybuluo.com/mcqlyxx/7r03nek4y4lmn9ugod1kkjt1/3.jpg)
    此处输入代码
    找到EI企业智能
    ok！！！现在开始正式记时，一个小时内让你实现AI图片识别。
    
    一、云服务环境简单配置
    
    超简单的两步：下载对象存储数据库OBS密钥，配置ModelArts访问密钥。目的就是让ModelArts平台可以把相关数据信息啊放到华为云数据库里面，就这么简单的目的，怎么实现呢，如下：
    1）进入我的凭证里面进行下载
     ![](http://static.zybuluo.com/mcqlyxx/mthnxnc6ppjyvctpoyf4780i/4.jpg)
    点击即可
     ![](http://static.zybuluo.com/mcqlyxx/5p95mtyn9ovqlwklvth79s7a/5.jpg)
    下载credentials.csv文件
    执行“新建访问密钥”操作，输入登陆密码和短信验证码后，密钥会自动生成并下载到本地，文件名为“credentials.csv”
    2）进入ModelArts输入刚刚下载文件里面的的“Access Key”和“Secret Access Key”信息。
     ![](http://static.zybuluo.com/mcqlyxx/ov70i157uxc07kmow2im94sb/6.jpg)
    点击即可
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
    点击创建项目即可
     ![](http://static.zybuluo.com/mcqlyxx/uwognfxhonmrgbpao1wkqwzp/13.jpg)
    这些完成就已经完成了整个项目的环境部署了，接下来我们开始具体图片上传，图片训练，模型部署，最后进行验证。这五步了，是不是很快，快到你不知道怎么就完成啦！！！哈哈
    
    第一步：上传你要训练的图片，我就选择我最爱的啦！
     ![](http://static.zybuluo.com/mcqlyxx/hbwh0l2nk3eb7cfaky7qslvu/14.jpg)
    图片描述(最多50字)
    批量选择、批量上传，一个字爽！
    ![](http://static.zybuluo.com/mcqlyxx/62kczw3onn4elz824jshh9mf/15.jpg)
    ![](http://static.zybuluo.com/mcqlyxx/47810dydzvq8ee8ztw7hc58n/16.jpg)
    ![](http://static.zybuluo.com/mcqlyxx/pbguoan7ba9bzmk63abf3dlu/17.jpg)
    点击即可，都是美女看的眼花，千万不要标记错哦！！！
    
    第二步：开始训练
     ![](http://static.zybuluo.com/mcqlyxx/oyicvqd5lw3ykkt6iwllpdps/18.jpg)
    简单到我想不出文字来描述了
    省时间操作，可以修改训练时间。
     ![](http://static.zybuluo.com/mcqlyxx/9tpe7ed2gf607daz8y4uqbvo/19.jpg)
    图片小就15分钟啦
    其实，我计时了下，如果，你对这个平台熟悉后，操作时间绝对小于系统的训练、部署时间的！这时候可以来把王者！！！哈哈哈！！！
     ![](http://static.zybuluo.com/mcqlyxx/gh38qjdquwyemqz0q483h2lj/20.jpg)
    
    第三步：部署
    
     ![](http://static.zybuluo.com/mcqlyxx/y112u9dfh7q96ow015gwpkhx/21.jpg)
    
    这是刚刚训练的结果，准确率有点惨，说明了什么，说明了只要是美女那就是一样的美啦！！！接下来点击部署即可咯！！！
     ![](http://static.zybuluo.com/mcqlyxx/mhxd8y4nqy5mpmulnoepp1j8/22.jpg)
    成功，ok 我们试试效果
     ![](http://static.zybuluo.com/mcqlyxx/7gf7o7t279vhpxzmwqqb5inw/23.jpg)
    哈哈 美女容易眼盲啊
    一共也就花了二十分钟，所以，我又训练了另一种，结果就好多了！！！
     ![](http://static.zybuluo.com/mcqlyxx/k459ojew6pogz3sl124flszy/24.jpg)
    办公设备识别
    -------------------------------------------------------------------------------
    
    总结下：
    
    以往想学习了解AI，会遇到长时间、高成本、高投入、复杂繁琐的AI开发流程。
     ![](http://static.zybuluo.com/mcqlyxx/bavzqybfxe6cnms41b7rmqhf/25.jpg)
    就如本次训练华为云提供的云上硬件运行环境，这还是起步训练！
    阻挡了多少对AI有兴趣的人。AI运行的软环境就更不用说了，没有编程基础，甚至不是有几年开发经验的人能成功搭建出来？当然了你可以说没事的，你有设备，你也是高级开发人员，那么最后自问下当初的数学还有多少没有还给老师？？？本人前年开始了解AI，特别认可未来一定是AI的世界，网络的机器学习资料买了又买，最后卡在哪里？卡在数学上了，补习了概率又补习了统计，一眨眼19年来了，实现了啥?实现了我的数学梦！！！
    
    19年5月接触到了华为云下的ModelArts平台，半个月后实现了搭建在小程序上图片识别的小模型。这才开始了我的AI梦！！！话不多说了，快去倒腾吧！！！
    
    
      [1]: http://static.zybuluo.com/mcqlyxx/d59nwdga1f9ajvl2q6xuf5ow/1jpg.jpg
      [2]: http://static.zybuluo.com/mcqlyxx/ghq9wi3gksrfgjcw5wp54ris/2.jpg
      [3]: http://static.zybuluo.com/mcqlyxx/7r03nek4y4lmn9ugod1kkjt1/3.jpg
      [4]: http://static.zybuluo.com/mcqlyxx/mthnxnc6ppjyvctpoyf4780i/4.jpg
      [5]: http://static.zybuluo.com/mcqlyxx/5p95mtyn9ovqlwklvth79s7a/5.jpg
      [6]: http://static.zybuluo.com/mcqlyxx/ov70i157uxc07kmow2im94sb/6.jpg
      [7]: http://static.zybuluo.com/mcqlyxx/ualml5s3ri07lczqzlnboz04/7.jpg
      [8]: http://static.zybuluo.com/mcqlyxx/5hnsb6ucdhfy1ybzbd5fzikc/8.jpg
      [9]: http://static.zybuluo.com/mcqlyxx/5nr3z1k5xc20uaipl1ku45yx/9.jpg
      [10]: http://static.zybuluo.com/mcqlyxx/qdv61ds72qjtkrywunpyma0p/10.jpg
      [11]: http://static.zybuluo.com/mcqlyxx/uu6lj5hy9uuwbnrldecyd218/11.jpg
      [12]: http://static.zybuluo.com/mcqlyxx/ip9xy8rfbkoi16aeqhut11wu/12.jpg
      [13]: http://static.zybuluo.com/mcqlyxx/uwognfxhonmrgbpao1wkqwzp/13.jpg
      [14]: http://static.zybuluo.com/mcqlyxx/hbwh0l2nk3eb7cfaky7qslvu/14.jpg
      [15]: http://static.zybuluo.com/mcqlyxx/62kczw3onn4elz824jshh9mf/15.jpg
      [16]: http://static.zybuluo.com/mcqlyxx/47810dydzvq8ee8ztw7hc58n/16.jpg
      [17]: http://static.zybuluo.com/mcqlyxx/pbguoan7ba9bzmk63abf3dlu/17.jpg
      [18]: http://static.zybuluo.com/mcqlyxx/oyicvqd5lw3ykkt6iwllpdps/18.jpg
      [19]: http://static.zybuluo.com/mcqlyxx/9tpe7ed2gf607daz8y4uqbvo/19.jpg
      [20]: http://static.zybuluo.com/mcqlyxx/gh38qjdquwyemqz0q483h2lj/20.jpg
      [21]: http://static.zybuluo.com/mcqlyxx/y112u9dfh7q96ow015gwpkhx/21.jpg
      [22]: http://static.zybuluo.com/mcqlyxx/mhxd8y4nqy5mpmulnoepp1j8/22.jpg
      [23]: http://static.zybuluo.com/mcqlyxx/7gf7o7t279vhpxzmwqqb5inw/23.jpg
      [24]: http://static.zybuluo.com/mcqlyxx/k459ojew6pogz3sl124flszy/24.jpg
      [25]: http://static.zybuluo.com/mcqlyxx/bavzqybfxe6cnms41b7rmqhf/25.jpg