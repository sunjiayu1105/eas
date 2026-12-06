# 007_批次执行锁_分布式锁机制与Redisson应用

## 1 说明

以下内容按照当前项目 `AGENTS.md` 项目级规则中规定的技术栈版本为准。

直接主文档为[批次执行锁](<002_批次执行锁.md>)。

## 2 问题

批次启动对分布式锁有哪些要求？Redis 分布式锁怎样工作，Redisson 的 RLock 又怎样满足这些要求？

### 2.1 考点及答题范围

先说明 Redis 分布式锁怎样用共享键、持有者标识、过期时间和原子操作实现互斥，再说明本功能怎样按批次 ID 使用 Redisson `RLock`，以及立即抢锁、watchdog 续期和安全释放分别解决什么问题。

## 3 面试口述版本

口述内容字符数：409

Redis 分布式锁的核心是把锁状态放在所有实例都能访问的 Redis 中。同一把锁对应一个共享键，获取时要用原子操作判断锁是否不存在并写入持有者标识和过期时间。已经持有锁的线程再次获取时可以增加自己的重入次数，其他线程获取失败。释放锁时要先核对持有者身份，只减少自己的重入次数，计数归零后删除锁并通知等待者，避免一个实例误删另一个实例的新锁。锁还必须有过期时间，持有者异常退出后，其他实例才能在租期结束后接手。

本功能用批次 ID 生成 Redis 锁键，同一批次的多个实例因此竞争同一把锁，不同批次使用不同锁键。迁移线程调用 Redisson `RLock.tryLock()` 立即尝试获取，拿不到就退出。批次可能运行很久，所以使用无参数 `tryLock()`，由 Redisson watchdog 在客户端仍正常运行且能连接 Redis 时续期。持锁线程把初始化、分页和收尾放在锁的保护范围内，正常结束或异常退出时在 `finally` 中释放自己持有的锁。实际接入、续期停止、Redis 不可达和解锁异常仍需联调验证。

## 4 详细方案

**Redis 分布式锁的工作机制**

锁键放在 Redis 中，所有实例通过同一键竞争。获取锁时，客户端需要在一次原子操作中完成“没有锁就写入持有者和租期，已有锁则判断是否为当前持有者并增加重入计数”。其他持有者不能覆盖这把锁。释放时再次核对持有者标识，只有当前持有者才能减少重入计数或删除锁。租期用于处理持有者宕机，续期则用于避免长任务在持有者仍正常工作时提前失去锁。[Redisson 3.17.7 锁实现](https://github.com/redisson/redisson/blob/redisson-3.17.7/redisson/src/main/java/org/redisson/RedissonLock.java)

**本功能对分布式锁的应用**

批次 ID 生成锁键，例如 `migration:batch:{batchId}`。两个实例同时请求同一批次时使用相同锁键，只有一个实例能继续执行。获取失败立即退出，避免两个实例同时搬运同一批次。锁的保护范围从初始化完成后延续到分页搬运和收尾结束，持锁线程在 `finally` 中释放锁。

无参数 `tryLock()` 采用 Redisson watchdog 自动续期，不需要预估十几个小时的固定租约。客户端进程宕机或与 Redis 失去连接后，续期可能停止，锁在剩余有效期结束后才允许其他实例竞争。网络分区时旧实例是否仍能写数据库，以及新实例拿锁后能否完全隔离旧写入，由[追问｜实例和 Redis 断开连接，但还能写数据库，另一台拿到锁意味着什么？](<003_批次执行锁_续期中断.md>)展开。

```java
RLock lock = redissonClient.getLock("migration:batch:" + batchId);
if (!lock.tryLock()) {
    return;
}
try {
    runBatchOnCurrentThread(batchId);
} finally {
    lock.unlock();
}
```

实际接入、watchdog 续期停止到锁过期的时间、Redis 不可达时的行为和解锁异常处理待验证。

## 5 待验证事项

1. 实际接入 Redisson 3.17.7 后，核实同一批次的竞争、重入、watchdog 续期和持有者校验行为。
2. 演练进程宕机或 Redis 连接中断，核实续期停止、剩余租期和其他实例接手的时间关系。
3. 核实旧实例仍能写数据库时，新实例拿锁后的隔离能力。

## 6 Skill 执行记录

- 2026-12-06 12:18:49 java-interview-doc-workflow
- 2026-12-06 12:18:49 java-interview-cross-topic-rules
- 2026-12-06 12:18:49 java-interview-fact-check
- 2026-12-06 12:18:49 java-interview-skill-log
- 2026-12-06 12:18:49 java-interview-doc-organization
- 2026-12-06 12:18:49 java-interview-topic-organization
- 2026-12-06 12:18:49 java-interview-material-draft
- 2026-12-06 12:18:49 java-interview-single-doc-revision
- 2026-12-06 12:18:49 java-interview-doc-edit
- 2026-12-06 12:18:49 java-interview-doc-review
- 2026-12-06 12:18:49 java-interview-answer-self-check
- 2026-12-06 12:18:49 self-check

## 7 整理结果

2026-12-06 12:18:49 新增 Redis 分布式锁机制与 Redisson `RLock` 应用的独立追问，按“先讲通用机制，再讲批次执行锁应用”的顺序整理。

## 8 复核结果

2026-12-06 12:18:49 已核对锁键、持有者标识、租期、重入、watchdog 续期和安全释放与批次 ID、`tryLock()`、持锁范围及异常边界的对应关系。实际接入和断连行为待验证。
