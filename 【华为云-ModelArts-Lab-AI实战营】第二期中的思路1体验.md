> 我个人理解第二期的训练主要是理解如下三个参数：
batch_size、max_epochs、learning_rate。
因为，这本次训练华为提供的训练代码里面，如图：

![代码截图](http://static.zybuluo.com/mcqlyxx/2c0q9lbnt1c74uuv7asu7z0z/QQ%E6%88%AA%E5%9B%BE20190624200628.png)

同时在ModelArts-Lab平台上也提供了修改参数的路径，如图：

![](http://static.zybuluo.com/mcqlyxx/qx03xdkojawhl4oiwfl0i0ot/QQ%E6%88%AA%E5%9B%BE20190624200809.png)

所以，我理解本次实战主要是帮助学员理解和实操如何通过ModelArts-Lab的训练作业模块提高自己的训练模型的准确率。
首先，搬运下这个三个参数的独立意义。为啥是独立的，因为，我目前也知道理解到这些，至少是我在网上找到我感觉我理解的。更深刻的我就不搬运了。
## batch_size：
简单理解一次训练所选取的样本数。 
本次训练的考虑：
Batch Size从小到大的变化对网络影响 
1、没有Batch Size，梯度准确，只适用于小样本数据库 
2、Batch Size=1，梯度变来变去，非常不准确，网络很难收敛。 
3、Batch Size增大，梯度变准确， 
4、Batch Size增大，梯度已经非常准确，再增加Batch Size也没有用。
结论往大的填，不要怕华为卡，23333.
## max_epochs
epoch：1个epoch就是将所有的训练图像全部通过网络训练一次。
## learning_rate
目前就知道中文名字学习率。个人理解就是在确定了Batch Size和max_epochs后，就是开始折腾它了，大了小了都不行。放上两个图感觉下

![](http://static.zybuluo.com/mcqlyxx/a5vbnfrm2rfteop9io0w9yu9/QQ%E6%88%AA%E5%9B%BE20190624202103.png)

![](http://static.zybuluo.com/mcqlyxx/sjozgel8o950n0sn77s2v127/QQ%E6%88%AA%E5%9B%BE20190624202121.png)

# 接下来我们实际操作下
进到训练打开之前训练好的训练作业，点击进入

![](http://static.zybuluo.com/mcqlyxx/dh7abgitui25kdp1ldfxkli2/QQ%E6%88%AA%E5%9B%BE20190624202810.png)

点击右上角的修改

![](http://static.zybuluo.com/mcqlyxx/jp44c11ga1dhfjitw7zf5yhn/QQ%E6%88%AA%E5%9B%BE20190624203014.png)

找到修改的地方进行三个参数修改

![](http://static.zybuluo.com/mcqlyxx/25f14cb3mkj8l9biye47thzt/QQ%E6%88%AA%E5%9B%BE20190624203153.png)

## 如何调整准确率的思路

打开运行TensorBoard观察比对你设置的不同值的曲线，如图这个值约高越好

![](http://static.zybuluo.com/mcqlyxx/p4tjsoddt6fts8ivdzd2all3/QQ%E6%88%AA%E5%9B%BE20190624201123.png)

同时结合训练的版本信息对比查看

![](http://static.zybuluo.com/mcqlyxx/x615cdx81lqhw8a1ukycie3s/QQ%E6%88%AA%E5%9B%BE20190624203646.png)

就这样自己慢慢调、慢慢理解、这三个参数的意义，最后一定能上84的。如图：

![](http://static.zybuluo.com/mcqlyxx/mmxfbli22qia6rcu18dc39gj/QQ%E6%88%AA%E5%9B%BE20190624203014.png)

嘿嘿，一知半解的体验了下，还是有点收获的，坚持就是胜利！





