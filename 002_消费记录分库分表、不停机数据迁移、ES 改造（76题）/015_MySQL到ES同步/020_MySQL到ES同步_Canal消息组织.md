# 020_MySQL到ES同步_Canal消息组织

## 1 说明

以下内容按照当前项目 `AGENTS.md` 项目级规则中规定的技术栈版本为准。

## 2 问题

Canal 采集到一次多行更新后，为什么不能按一个事务对应一条消息来编写消费者？

### 2.1 考点

1. 用一次多行更新说明事务、行事件、采集批次和消息之间的关系。
2. 说明消费者怎样识别实际消息中包含的行。

### 2.2 答题范围

承接[MySQL到ES同步](<015_MySQL到ES同步.md>)，上题讲从数据库提交到列表可查各环节的延迟。用一笔多行事务说明事务、采集批次和发送消息之间的关系，以及为什么不能只按行数推算消息数。

### 2.3 候选理由

上一级问题讲新库变更到后台可查的全过程。本题进一步考查区分事务、采集批次和消息的边界，判断能否从变更行数推断消息数。

- 项目依据　基于项目拟题。[006_MySQL到ES同步_Canal消息组织](<020_MySQL到ES同步_Canal消息组织.md>)

**专题题序** 020

**直接上级** [015 新表已经提交一笔流水，后台列表还搜不到，你会沿哪些环节定位？](<015_MySQL到ES同步.md>)

**直接下级** 无

## 3 面试口述版本

口述内容字符数：163

假设一次事务更新了两笔流水。MySQL 在行日志中记录变更，Canal 解析出来源表、操作类型和每行数据。发送端先领取一个尚未确认的批次，再把其中的行变更整理为 FlatMessage。同一条更新消息可以包含两行，后续还可能按配置分到不同队列。消费者先读消息中的库表和操作类型，再逐项遍历 data，每一项对应一行。事务最终发几条消息，要看批次、转换和分区结果。

[详细方案（第 40 行）](<../020_MySQL到ES同步_Canal消息组织.md:40>)

## 4 详细方案

上一级问题见 [直接主文档](<../015_MySQL到ES同步.md:1>)。

本组重新按单一职责拆分为 11 个主题文档。主链路见《MySQL到ES同步》，下面按部署、采集、发布和验收的顺序列出资料；具体细节分别由以下文档承担：

1. **部署拓扑**：说明单机 Canal Server、`db0`/`db1` 两个 destination、RocketMQ 和下游 ES 服务的连接关系，以及单机故障边界，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_部署拓扑](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_部署拓扑.md>)。
2. **公共配置**：说明 `canal.properties`、destination 实例配置、RocketMQ 参数和本地位点模板入口，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_公共配置](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_公共配置.md>)。
3. **源库连接与 Binlog 过滤**：说明两个 destination 的 MySQL 连接、首次 GTID 基线、已有位点恢复和库表过滤，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_源库连接与binlog过滤](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_源库连接与binlog过滤.md>)。
4. **Entry 结构与行事件解析**：说明 Binlog 如何进入 `Entry`、`RowChange`、`RowData`，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_Entry结构与行事件解析](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_Entry结构与行事件解析.md>)。
5. **事务边界与特殊事件**：说明事务标记、消息边界、DDL 和特殊事件的隔离边界，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_事务边界与特殊事件](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_事务边界与特殊事件.md>)。
6. **消息格式与字段边界**：说明 `FlatMessage` JSON、`data`、`old`、DELETE 定位信息和版本字段，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_消息格式与字段边界](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_消息格式与字段边界.md>)。
7. **Topic 路由与多行分区**：说明固定 topic、`consume_id` 分区键和多行消息拆分，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_Topic路由与多行分区](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_Topic路由与多行分区.md>)。
8. **RocketMQ 生产端实现**：说明批次获取、数据转换、消息构造和发送调用，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_RocketMQ生产端实现](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_RocketMQ生产端实现.md>)。
9. **发布与 Canal 批次确认**：说明发送结果、提交、回滚、部分成功和结果不明边界，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_RocketMQ发布与Canal批次确认](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_RocketMQ发布与Canal批次确认.md>)。
10. **本地位点与单机恢复**：说明本地进度、人工重启、主机文件故障和恢复前提，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_本地位点与单机恢复](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_本地位点与单机恢复.md>)。
11. **监控与验收**：说明监控指标、故障注入、留存窗口和端到端验收证据，见 [999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_监控与验收](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_监控与验收.md>)。

这些文档共同覆盖“部署配置→源库读取→事件解析→事务边界→消息转换→Topic 分区→RocketMQ 发布→Canal 批次确认→本地位点恢复→监控验收”的完整实现链路。设计确认、源码静态核对、实际实现和运行验证仍分别记录，不能由文档存在互相替代。

本例仅示意同一批次中有 INSERT、UPDATE、DELETE 三类行事件，假设两条 UPDATE 在同一事件中；事务标记暂不展开。Entry 是事件容器，RowChange 是行变更描述，RowData 对应一行前后列值。批次大小和事件数不是固定对应关系。

### 4.1 MySQL 提交业务变化

- **输入数据：**
  - `c-1001`：不存在。
  - `c-1002`：`status=异常（未确定）`。
  - `c-1003`：已存在。
  - `c-1004`：`status=异常（未确定）`。
- **执行动作：** 以下仅列业务变更，不表示执行顺序；本例假设两条 UPDATE 来自同一行事件。
  - INSERT `c-1001`。
  - UPDATE `c-1002` 的 status 为“成功”。
  - DELETE `c-1003`。
  - UPDATE `c-1004` 的 status 为“成功”。
- **处理后数据：** 形成四条行变化：一条 INSERT、两条 UPDATE、一条 DELETE，并写入 Binlog。
- **下一步输入：** Canal Server 读取到 Binlog 事件。

### 4.2 Binlog 解析为 Canal 事件

- **输入数据：** Binlog 二进制事件。
- **执行动作：** Canal Server 解析事件，形成 `Entry`、`RowChange`、`RowData`。
- **处理后数据：**
  - INSERT Entry 携带 `c-1001`。
  - 本例假设同一 UPDATE Entry 含两条 RowData，分别对应 `c-1002` 和 `c-1004`；实际 Entry 数由源事件决定。
  - DELETE Entry 携带 `c-1003`。
- **下一步输入：** `CanalMQStarter` 的 worker 可拉取的批次。

### 4.3 worker 拉取批次

- **输入数据：** 包含上述 Entry 的 Canal 未确认批次。
- **执行动作：** `CanalMQStarter` 的常驻 worker 循环调用 `getWithoutAck(...)`，不是固定周期定时任务。
- **处理后数据：** 得到一个 `batchId` 和对应的 Entry 列表；业务行数据尚未变成 RocketMQ JSON。
- **下一步输入：** `CanalRocketMQProducer.send(...)` 收到批次。

### 4.4 准备转换数据

- **输入数据：** Canal 批次中的 Entry、每个 Entry 的 RowChange、每个 RowChange 的 RowData。
- **执行动作：** `send(...)` 调用 `buildMessageData(...)`，整理成 `EntryRowData[]`。
- **处理后数据：**
  - INSERT 行数据：`c-1001`。
  - UPDATE 行数据：`c-1002`、`c-1004`。
  - DELETE 行数据：`c-1003`。
- **下一步输入：** `messageConverter(...)` 收到 `EntryRowData[]`。

### 4.5 组装 FlatMessage

- **输入数据：** `EntryRowData[]`。
- **执行动作：** `MQMessageUtils.messageConverter(...)` 按事件类型创建 FlatMessage。
  - UPDATE 的更新后行放入 `data`。
  - UPDATE 的变化字段旧值放入 `old`。
- **处理后数据：**
  - INSERT FlatMessage：包含 `c-1001`。
  - UPDATE FlatMessage：包含 `c-1002`、`c-1004` 两行。
  - DELETE FlatMessage：包含 `c-1003`。
- **下一步输入：** 分区方法或序列化步骤收到 FlatMessage 对象。

### 4.6 分区并序列化

- **输入数据：** FlatMessage 对象。
- **执行动作：**
  - 配置按键分区时，`messagePartition(...)` 按行计算分区，并保持行与旧值配对。
  - `JSON.toJSONBytes(...)` 序列化。
- **处理后数据：**
  - INSERT JSON 字节。
  - UPDATE JSON 字节。
  - DELETE JSON 字节。
  - UPDATE 可能是一条消息，也可能拆成多条消息。
- **下一步输入：** Canal RocketMQ 生产端构造 `Message`。

### 4.7 写入 RocketMQ

- **输入数据：** JSON 字节、topic、目标队列。 [发布确认与重复投递](<../021_MySQL到ES同步_消息发布与位点提交.md:45>)
- **执行动作：** 生产端先构造 RocketMQ `Message`，再调用 `sendMessage(...)` 发送。
- **处理后数据：** RocketMQ 消息体仍是对应 FlatMessage JSON；Broker 不解析或修改 `data` 数组。
- **下一步输入：** RocketMQ Broker 保存消息，并向消费组投递。

### 4.8 消费并同步 ES

- **输入数据：** 消费端取到的 FlatMessage JSON。
- **执行动作：** 消费端解析 `type`、`data` 和业务字段，按 INSERT、UPDATE、DELETE 分派。
- **处理后数据：**
  - INSERT：新增 `c-1001`。
  - UPDATE：用完整行更新 `c-1002`。
  - UPDATE：用完整行更新 `c-1004`。
  - DELETE：处理 `c-1003` 删除事件，项目不将其转换为 ES 逐条 Delete；保留删除前定位信息。
- **最终输出：** ES 同步结果。

完整 JSON 及字段解释见 [消息格式与字段边界](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_消息格式与字段边界.md>)。发送返回后还要进入 Canal 提交或回滚，见 [RocketMQ发布与Canal批次确认](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_RocketMQ发布与Canal批次确认.md>)；本地位点落盘及重启恢复见 [本地位点与单机恢复](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_本地位点与单机恢复.md>)。这些状态都不等于 ES 已写入。

直接主文档：[MySQL到ES同步](<../015_MySQL到ES同步.md:1>)

## 5 已确认规则

- 本组文档按“部署配置→源库读取→事件解析→消息转换→分区发送→批次确认→位点恢复→验收”组织。每个技术细节只有一个主要讲解位置，其他文档用链接交接。
- 面向 Canal 初学者，步骤与数据逐项换行，采用纯 Markdown；保留多条记录、不同操作类型的示例。
- 单机 Server 承载 db0、db1 两个 destination，固定采用 FlatMessage JSON；配置、源码静态判断和运行验证分开记录。
- 拆分可调整篇数、名称和编号，冲突的后续编号顺延，标题及链接同步更新；保留参考对比、待验证事项、来源和复核记录。

## 6 待确认或待验证事项

各专题记录自身缺口；完整联调清单见 [监控与验收](<../999_参考资料/999_ES改造_Canal Server_Canal Server 同步 binlog 到 RocketMQ_监控与验收.md>)。本文只给阅读入口，不把设计链路表述为已部署结果。

## 整理结果

2026-12-09 20:01:28 现有口述已覆盖本题判断，保留原文。

## 复核结果

2026-12-09 20:01:28 对照正式题目复核口述及关联材料。本题的判断依据是：事务、Canal 批次、队列消息及 data 行的边界分别判断。

## Skill 执行记录

1. 2026-12-09 20:01:28 java-interview-single-doc-revision
2. 2026-12-09 20:01:28 java-interview-fact-check
3. 2026-12-09 20:01:28 java-interview-doc-edit
4. 2026-12-09 20:01:28 java-interview-writing-rules
5. 2026-12-09 20:01:28 java-interview-skill-log
6. 2026-12-09 20:01:28 java-interview-doc-review
7. 2026-12-09 20:01:28 java-interview-answer-self-check
