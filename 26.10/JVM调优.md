# JVM调优

新人特惠，一个月体验期的轻量服务器要过期了，在上面部署自己的Java项目，感受一下JVM调优。

其实JVM的默认行为就已经足够应对绝大多数场景了，务必在知晓一切参数的作用后，了解修改可能会导致的后果后，再决定是否真的要进行JVM调优。

## 一.目录结构
```bash
——virtualaibox/
————VirtualAIBox-0.0.1-SNAPSHOT.jar
————logs/
————dumps/
```

## 二.systemd
编写系统服务文件，并通过systemctl来管理。

### 1.创建一个服务文件
```bash
sudo vim /etc/systemd/system/virtualaibox.service
```

### 2.写入配置内容
```bash
[Unit]
Description=VirtualAIBox Spring App
After=network.target

[Service]
User=ubuntu
WorkingDirectory=/home/ubuntu/virtualaibox
ExecStart=/usr/bin/java -Xms256m -Xmx256m -XX:+UseG1GC -Xlog:gc*:file=/home/ubuntu/virtualaibox/logs/gc-256m-g1.log:time,uptime:filecount=5,filesize=20M -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/home/ubuntu/virtualaibox/dumps/ -jar VirtualAIBox-0.0.1-SNAPSHOT.jar
SuccessExitStatus=143
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

### 3. 启动并设置开机自启
```bash
sudo systemctl daemon-reload          # 让 systemd 重新加载配置
sudo systemctl start aivirtualbox     # 立即启动服务
sudo systemctl enable aivirtualbox    # 开机自动启动
```

### 4.日常管理命令
```bash
sudo systemctl status virtualaibox    # 看状态
sudo journalctl -u virtualaibox -f    # 看日志
sudo systemctl stop virtualaibox      # 停止
sudo systemctl restart virtualaibox   # 重启（比如改完 JVM 参数后）
```

## 三.JVM参数设置。
### 1.堆内存
```bash
-Xms256m	堆初始大小，设成和 -Xmx 一样，避免运行中扩缩容抖动
-Xmx256m	堆最大大小，决定 JVM 最多能用多少堆内存
-Xmn	    新生代大小，G1 下不推荐手动设，交给 G1 自适应
-XX:MaxMetaspaceSize=256m	元空间上限，不设则理论上可无限扩，设上限防极端情况
```

### 2.垃圾收集器
```bash
-XX:+UseG1GC	    使用 G1 收集器（JDK 9+ 默认）
-XX:+UseParallelGC	并行收集器，吞吐高但停顿长
-XX:+UseSerialGC	串行收集器，小堆单核简单场景
```

### 3.GC停顿目标
```bash
-XX:MaxGCPauseMillis=200	G1 目标暂停时间，非强制，设太激进会导致 GC 更频繁
```

### 4.GC日志
```bash
-Xlog:gc*:file=/home/ubuntu/virtualaibox/logs/gc-256m-g1.log:time,uptime:filecount=5,filesize=20M

gc*	            记录所有 GC 相关事件
file=...	    日志路径（用绝对路径）
time,uptime	    每行加时间戳和 JVM 运行时长
filecount=5	    最多保留 5 个归档文件
filesize=20M	单文件写满 20MB 轮转，
```

### 5.OOM 诊断
```bash
-XX:+HeapDumpOnOutOfMemoryError	                    OOM 时自动 dump 堆
-XX:HeapDumpPath=/home/ubuntu/virtualaibox/dumps/	dump 文件目录（末尾带 /）
-XX:+ExitOnOutOfMemoryError	                        首次 OOM 直接退出，配合 systemd 自动重启
```

### 6.其他可选
```bash
-XX:+DisableExplicitGC	       忽略代码里的 System.gc()	。可选，消除不确定停顿
-XX:+UseStringDeduplication    G1 字符串去重	先看直方图再决定，有 CPU 开销
```

## 四、调优用到的 JDK 命令

### 1. 找进程 PID
```bash
jps -l
# 或
pgrep -f VirtualAIBox
```

### 2. jstat：实时看 GC 和内存

```bash
jstat -gcutil <PID> 1000      # 每秒一次，百分比形式
jstat -gc <PID> 1000          # 每秒一次，KB 原始值
jstat -gcutil <PID> 1 1       # 只打印 1 次就退出
```

`-gcutil` 关键列：

- `E`：Eden 使用率
- `O`：老年代使用率
- `YGC` / `YGCT`：Young GC 次数 / 总耗时
- `FGC` / `FGCT`：Full GC 次数 / 总耗时
- `GCT`：GC 总耗时

### 3. jcmd：多功能诊断

```bash
jcmd <PID> VM.flags              # 查看所有生效参数
jcmd <PID> GC.heap_info          # 堆各区实际容量和使用量
jcmd <PID> GC.class_histogram    # 类直方图，看谁在吃内存
jcmd <PID> GC.run                # 手动触发一次 GC
jcmd <PID> Thread.print          # 抓线程栈，排查锁竞争/IO 阻塞
```

### 4. jmap：堆快照

```bash
jmap -histo:live <PID> | head -20                              # 存活对象直方图
jmap -dump:live,format=b,file=/home/ubuntu/virtualaibox/dumps/heap.hprof <PID>   # 抓堆快照
```

堆快照用 Eclipse MAT 或 VisualVM 打开，看 Dominator Tree 找"谁持有了对象不放"。

### 5. 系统层面

```bash
free -h          # 内存总量/已用/可用，重点看 swap 的 si/so
top              # 按 Shift+M 按内存排序
vmstat 5         # 动态看内存和 swap 变化
ss -tlnp         # 看端口监听
```

### 6. 日志文件

```bash
tail -f /home/ubuntu/virtualaibox/logs/gc-256m-g1.log   # 实时看 GC 日志
sudo journalctl -u virtualaibox -f                      # 看 systemd 收走的服务输出
```

GC 日志轮转后会出现 `gc-256m-g1.log.0`、`.1`……数字越小越新，`filecount=5` 最多保留 5 个归档。