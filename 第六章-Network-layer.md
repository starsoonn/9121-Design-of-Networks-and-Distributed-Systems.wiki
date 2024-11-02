# 主要知识点
## inter-AS 
inter-AS 是指 AS之间的规则，主要用eBGP
## intra-AS
intra-AS 是指一个AS内，是iBGP,主要依靠OSPF
## 选择AS路线的原则
先选经过AS最少的，在一个AS内部根据热土豆法则，即选最近的gateway router，如果一样就都可以

在经过AS时，如果出发点和到达点都不是某个AS的customer，那么不可以经过它

AS之间也不可以通过某个customer，比如x是AS1和AS2的customer，AS1到X到AS2不可以

## ARP 地址解析协议
工作方式是，通过IP地址发出ARP询问MAC地址

从一台主机到另一台主机，源IP和目的IP始终不变，但是MAC会改变

因为MAC地址是局域网内同一条链路上的，所以会随着router和局域网的不同而改变

比如从主机到router1，MAC源是主机MAC，目的MAC是router1的入口

之后从router1到router2，源MAC是router1的出口，目的MAC是router2的入口