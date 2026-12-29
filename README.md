# Xuxintttt

我在研究网络系统失效时，程序能知道什么，以及它能在什么时候真正阻止一次传输。这里有数学推导、工程实现和可以复算的实验记录。

## 关于我

我出生在一个数学世家。姐姐在上海交通大学读了数学专业的本科和硕士，哥哥在北京大学化学系。我从小受他们影响，自己却不怎么爱学习。小时候，我更喜欢看动画片、打球、往山里跑。我也喜欢射击和射击游戏。

我的成绩不算好。奥数我也学过，半途而废了。那时我不大在意自己学得怎么样，老师讲一道题，我听个大概就觉得够了。

上了初中，我开始怀疑这种学法。**听懂了老师的解法，就算我自己想明白了吗？** 我的班主任也是数学老师。在这位老师的引导下，我慢慢学会了跟一道题较真，追问最关键的那一步为什么成立。我也开始重新审视自己。有一阵子，我觉得自己的世界一下子塌了，整个人很抑郁。

高中时，我经常旷课、打游戏，还研究过游戏外挂。到了大学，我也算不上一个循规蹈矩的学生。

我的兴趣一直很杂。现在做网络实验，看到屏幕上写着“检查通过”，我还是会多问一句，这次检查到底证明了什么？

## [第九条 SSH 连接值多少？](https://github.com/Xuxintttt/network-research-notes/blob/v1.2/studies/ssh-sensitivity/review.md)

在原稿的一个假设情景中，九条比八条每次请求只省 5.31 微秒的模型成本。重新划分下载窗口，答案就变了。这篇工程研究笔记保留了原始预印本的计算，补上稳健性证明，并用 432 次本机 SSH 小消息比较共享、独立预热和逐次新建。

[十页 PDF](https://github.com/Xuxintttt/network-research-notes/blob/v1.2/studies/ssh-sensitivity/sensitivity.pdf)　·　[实验过程与原始数据](https://github.com/Xuxintttt/network-research-notes/blob/v1.2/studies/ssh-sensitivity/DATA.md)　·　[交互演示下载](https://github.com/Xuxintttt/network-research-notes/releases/download/v1.2/ssh-sensitivity.html)　·　[原始预印本](https://github.com/Xuxintttt/ssh-multiplexing-study/tree/ba6706e5f4c2c0e01046895fa690694ae9d7e5fe)

## [第十问](https://github.com/Xuxintttt/network-research-notes/blob/v1.1/notes/10.md)

MiniGate Solo 到 4.7.4 只有三次公开提交，我能从本地档案讲清哪些修改？一次 AI 辅助修复通过了旧测试，为什么我还要追问？如果明年不能再用 AI，我最没把握独立维护哪一块？

[五页开发复盘](https://github.com/Xuxintttt/network-research-notes/blob/v1.1/papers/10.pdf)　·　[一个函数的六次变化](https://github.com/Xuxintttt/network-research-notes/blob/v1.1/history/changes.diff)　·　[源码与复验](https://github.com/Xuxintttt/network-research-notes/blob/v1.1/history/README.md)

## [一条连接，九个问题](https://github.com/Xuxintttt/network-research-notes)

下载还在走，小请求为什么会卡住？许可已经过期，旧连接为什么还会收到回显？从这些具体问题出发，我把原始观察、模型假设、反例和复验结果整理成四篇研究稿。

[**阅读合订本**](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/papers/collection.pdf)　·　[九问短答](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/DEFENSE.md)　·　[开发记录与人机分工](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/RECORD.md)　·　[数据与复算](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/REPRODUCE.md)

1. [SSH 跨流等待与连接数选择](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/papers/01.pdf) · 共享传输、整数优化与配对推断
2. [许可到期后，旧连接还能传数据吗？](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/papers/02.pdf) · PF、nftables、WFP 与热点恢复
3. [远程更改网络策略时，怎样知道已提交？](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/papers/03.pdf) · 文件信任、回执丢失与回滚
4. [过期的观测还能支持多长的许可？](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/papers/04.pdf) · 部分观测、故障轮换与期限

## 原始研究与软件

[SSH 复用预印本](https://github.com/Xuxintttt/ssh-multiplexing-study)　·　[网络隔离许可预印本](https://github.com/Xuxintttt/network-isolation-leases)

[DuskRain NetworkFix](https://github.com/Xuxintttt/duskrain-networkfix)　·　[MiniGate Solo](https://github.com/Xuxintttt/MiniGate-Solo)　·　[Windows 内核实验](https://github.com/Xuxintttt/MiniGate-Solo-Windows)　·　[项目沿革](https://github.com/Xuxintttt/network-research-notes/blob/v1.0/RECORD.md)

这些研究稿使用 AI 辅助整理、推导、编程与排版，未经同行评审。欢迎围绕固定连接池的随机化实验、存量流撤销和延迟观测下的许可边界讨论合作。
