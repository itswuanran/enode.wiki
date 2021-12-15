Welcome to the enode wiki!

> enode中有很多概念，信息密度比较高，上手的难度相应的也比较大，为了让开发人员更好的用起来，会把一些常见的概念和设计思路记录在此

## 核心概念
### 消息

#### 命令消息
- Command是行为，描述你做了什么
#### 事件消息
- Event是由行为引起了聚合根状态变化而产生出了业务语义事件

### EventStore
- 存储聚合根产出的事件的地方，根据事件恢复聚合根的操作叫做EventSourcing

## 隐性约定解读
### 一个命令只能修改一个聚合根
为了让同一个聚合根的操作都路由到同一个分区，是一种最大限度的利用内存（In-Memory）的设计

## 最佳实践
- [Conference](https://github.com/anruence/conference)