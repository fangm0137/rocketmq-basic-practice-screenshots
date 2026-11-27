# RocketMQ 基础实践截图

Apache RocketMQ 开源实践课 · 九项基础实践 · 27 张截图

截图按课程任务编号组织。带来源说明的图片为原实验日志回放。带学号的收发图来自复跑时的终端。

| 任务 | 截图数 | 验证点 |
| --- | ---: | --- |
| [01 源码编译](01_%E6%BA%90%E7%A0%81%E7%BC%96%E8%AF%91/README.md) | 2 | 源码提交版本与 Maven Reactor 构建结果，最后显示 BUILD SUCCESS。 |
| [02 搭建NameServer与Broker](02_%E6%90%AD%E5%BB%BANameServer%E4%B8%8EBroker/README.md) | 1 | NameServer 和 Broker 启动成功，并通过集群列表核对 Broker 状态。 |
| [03 创建Topic](03_%E5%88%9B%E5%BB%BATopic/README.md) | 2 | 五个业务 Topic 与 TestTopic 的八队列配置。 |
| [04 普通消息发送](04_%E6%99%AE%E9%80%9A%E6%B6%88%E6%81%AF%E5%8F%91%E9%80%81/README.md) | 2 | 普通消息发送结果及带学号消息的十条收发复验。 |
| [05 顺序消息发送](05_%E9%A1%BA%E5%BA%8F%E6%B6%88%E6%81%AF%E5%8F%91%E9%80%81/README.md) | 3 | 同一订单进入同一队列，并按创建、支付、发货顺序消费。 |
| [06 延时与事务消息](06_%E5%BB%B6%E6%97%B6%E4%B8%8E%E4%BA%8B%E5%8A%A1%E6%B6%88%E6%81%AF/README.md) | 7 | 延时消息实际消费时间差，以及事务提交、回滚和回查记录。 |
| [07 同步异步与单向发送](07_%E5%90%8C%E6%AD%A5%E5%BC%82%E6%AD%A5%E4%B8%8E%E5%8D%95%E5%90%91%E5%8F%91%E9%80%81/README.md) | 2 | 同步、异步、单向三种发送方式及九条消息的消费结果。 |
| [08 Push消费者](08_Push%E6%B6%88%E8%B4%B9%E8%80%85/README.md) | 3 | Push 消费结果及发送、消费逐条核验记录。 |
| [09 Tag过滤与幂等](09_Tag%E8%BF%87%E6%BB%A4%E4%B8%8E%E5%B9%82%E7%AD%89/README.md) | 5 | Tag 过滤结果、重复消息拦截和幂等处理结果。 |
