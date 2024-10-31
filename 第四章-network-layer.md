# 主要知识点
## subnet
子网掩码
## DHCP
动态分配IP地址给请求方
## 路由聚合
## NAT
### NAT遍历问题 traversal problem
假如主机1只知道NAT内部地址，但是这个内部地址不能用作dest
### 两个解决方案
solution 1：在NAT设置一个规则，来自主机1的信息永远发送到该内部地址

solution 2：relaying，使用Skype

## 子网地址划分
开头必须全0，这是net地址，结束必须全1，这是广播地址

# 经典例题
![image](https://github.com/user-attachments/assets/21bbe99d-3b62-404c-b9ca-b2f2046b1b2a)

注意关键点：

1.第一题是hub，hub的工作方式是广播，所以在计算最大节点时候用的是2N

2.第二题换成了switch，那么对每一侧，只用承担本身node数量和来自对面的流量，所以是N+1/2N

![image](https://github.com/user-attachments/assets/4f3c918c-841a-42da-a5bc-521430ffeadd)

第二题是N+1/4N
