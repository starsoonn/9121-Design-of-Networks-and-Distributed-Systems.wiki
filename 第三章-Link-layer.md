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