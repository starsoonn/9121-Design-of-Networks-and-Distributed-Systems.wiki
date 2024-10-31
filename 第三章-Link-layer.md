# 主要知识点
## CSMA
### 1-persistent
一直监听

等到有空信道，立刻发送（容易冲突）

### Non-persistent
如果busy，随机时间后再来监听

如果有空，立刻发送

### p-persistent 
如果busy，一个slot后又来监听

如果有空，以p的概率发送,1-p的概率不发

## CSMA/CD
### CSMA/CD只用于有线以太网，不能用于wireless LAN
因为wireless LAN收到的信号会被本地发送的信号引导，就没办法判断检测冲突
### binary(exponential) backoff
第m次冲突后，退避k*512 bit时间，k at {0,1,2,...2^m-1}
### CSMA/CD 效率公式
efficiency = 1/ 1+(5 t prop /t trans)
## MAC 地址
## Hubs and Switches