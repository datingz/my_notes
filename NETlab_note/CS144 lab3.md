## 理论

* 首先我们以更高的层次看待TCP
  * 对于每台主机，在一个TCP连接中，都是既有发送端又有接收端
  * 这个叫做**全双工**，保证了既能发送也能接收，两者彼此互不干扰
* **TCPSender **的三大核心职责
  * **发起与管理**连接的生命周期
    * 发起连接，发送SYN
    * 终止连接，发送FIN（半关闭状态）
  * 可靠数据流的**分割与发送**
    * 从发送端的上游接收到ByteStream的可靠字节流
    * 分割字节流，分成合适大小的数据段
    * 序列化数据段，然后发送
      * 给数据段分配一个绝对索引，发送时转成相对索引
      * 保留数据段**副本**，直至传输成功（不然重传不了）
  * 接收**反馈**并**适应**网络
    * 接收TCPReceiver发过来的ACK（ackno），这个证明某数据段已经安全抵达
      * 发送端“不相信网络”，为了保证可靠性，必须等到接收端发送ACK才确定数据段发送成功
      * 发送某数据段时，启动定时器，如果超时了还没等到ACK，那么就**超时重传**
      * 如果收到连续3个以上的重复的ACK，那么就判断刚刚发的数据段可能丢包了，于是重传，这就是**快速重传**
    * 遵守TCPReceiver发过来的**流量控制**信号（window_size）
      * 不发超过window_size的数据
* 更多的理论知识可以看下面的链接

http://arthurchiao.art/blog/rfc1180-a-tcp-ip-tutorial-zh/#21-%E5%9F%BA%E6%9C%AC%E7%BB%93%E6%9E%84



## 历程

* 首先，数据从哪来？
  * sender的上游是bytestream，应用程序从这个stream里写数据，sender从stream里读数据（peek）
  
* 先不考虑重传，应该如何发数据
  * 先存下数据段，作为副本
  * 组装数据，给数据的头和尾加上SYN和FIN
  * 切割数据，根据window_size还有MAX_PAYLOAD_SIZE来确定发送的数据的大小
    * 用peek获取数据，同时pop掉已经读取的数据
    * 尽力发送数据（一次发送尽可能多字节的数据段）
  * 存放副本的数据结构用什么？
    * 发送端尽力发送，实际上是按绝对索引顺序发送的，所以用deque就可以
  
* receive之后要干嘛

  * 更新未发送的绝对索引
  * 如果有新的数据发送成功，那就删除已发送的数据的副本

* 重传应该怎么传？

  * 这里的重传只实现**超时重传**
  * 设置计数器的开关
    * 每次push新数据就打开开关
    * 每次receive发现数据成功发送，重置计时器。如果发现所有副本都删除了，那就关闭

  * 使用tick来表示时间流逝，如果计时器打开，那就记录时间流逝
  * 设置超时，这里严格按照文档来就行

* 所有测试通过之后，可以进行通信测试

  * ```bash
    # 测试Linux的TCP与自身通信
    ./build/apps/tcp_native -l 0 9090
    ./build/apps/tcp_native your_machine_ip 9090
    ```

  * ```bash
    # 让自己实现的TCP与Linux的TCP通信
    sudo ./scripts/tun.sh start 144
    
    # Linux TCP server
    ./build/apps/tcp_native -l 0 9090
    # 自己写的TCP client
    ./build/apps/tcp_ipv4 your_machine_ip 9090
    ./build/apps/tcp_ipv4 169.254.144.1 9090
    
    # 自己写的TCP server
    sudo ./build/apps/tcp_ipv4 -l 0 9090
    # Linux TCP client
    ./build/apps/tcp_native 169.254.144.2 9090
    ```

  * ```bash
    ip tuntap show
    # 启用接口
    sudo ip link set dev tun144 up
    # 删除tun
    sudo ip tuntap del dev tun144 mode tun
    ```

  * 这里有一个巨坑，就是使用自己写的TCP作为server和Linux TCP作为client的时候，不能想原来那样，得有一点其他的操作

    * ```bash
      sudo ip tuntap add dev tun144 mode tun user $(whoami)
      sudo ip addr add 169.254.144.1 peer 169.254.144.2 dev tun144
      sudo ip link set tun144 up
      ```

    * 这里实际上是重新设置了tun（虚拟网卡），设置成169.254.144.1是主机，169.254.144.2是虚拟网线对端（看成虚拟出来的另一台主机）

    * 如果`./build/apps/tcp_native 169.254.144.1 9090`的话，会让TCP交流变成主机与主机内部的交流

  * “百万字节挑战”

    * ```bash
       /tmp/big.txt：dd if=/dev/urandom bs=12345 count=1 of=/tmp/big.txt
       # 建立你喜欢的sever和client，分别加上下面两个
       ... < /tmp/big.txt
       ... > /tmp/big-received.txt
      ```

    * 校验`sha256sum /tmp/big.txt` 和 `sha256sum /tmp/big-received.txt`

    * 对比值的大小是否一致
    
  * 重温webget，按照文档修改
  
* 完成了通讯测试，说明自己写的TCP组件都是可用的








## 零散的东西

* git部分

  * 照旧，省略

* C++

  * ```c++
    using TransmitFunction = std::function<void( const TCPSenderMessage& )>;
    ```

    * using fuck = int，等价于typedef，但是语义更清晰
    * std::function<>，一个通用的函数包装器，它可以存储、复制和调用任何**可调用对象**（函数指针、lambda、函数对象、bind 表达式等）
    * void( const TCPSenderMessage&）传入一个message常量的引用到一个函数里，实际上这是将message传到“外面”（TCP的东西传到IP层）
    * 这是一种设计模式，用来解耦（TCP只管发，但是不管是谁调用的）
    
  * std::optional< Wrap32 > ackno {};
  
    * std::optional< T >是一个模板类，用来表示一个类型T存在或不存在
    * 所以使用ackno之前，先判断是否存在if(ackno.value())
    * 非空的情况下才解包
  
  * MAX_PAYLOAD_SIZE，这不是宏定义，C++里尽量避免宏定义
  
    * 它是一个类里的静态常量，要这样用
    * TCPConfig::MAX_PAYLOAD_SIZE
  
* 如何调试

  * 首先找到测试文件，这在运行了cmake --build build --target check3命令之后会输出
  * 比如说找到了send_connect
  * 可以在build目录下单独运行这个测试（前面的测试都通过的话）
    * `ctest -R send_connect`
  * 进入` ~/CS144/build/tests`，使用GDB调试（建议开多一个窗口进行调试）
    * 直接b 函数名，跳过那些乱七八糟的跳转
    * 如果修改了代码，然后不想丢掉设置的断点
      * 先重新编译文件
      * 在gdb里kill掉运行中的程序
      * 然后在GDB里重新打开文件，`file send_connect`
      * 然后重新run就行了
    * 可以用watch观察某地址的变量（观察sender成员变量）
  
* 创建指定大小的随机文件

  * `dd if=/dev/urandom of=fuck.bin bs=1M count=N`
  * if 输入源
  * of 文件名（包含路径）
  * bs 块大小
  * count 复制块的数量

* 查看文件的状态

  * ```bash
    # 先查看文件是否存在
    ls -l ./build/apps/tcp_ipv4
    # 格式化输出修改时间
    stat --printf="Modify: %y\nAccess: %y\n" ./build/apps/tcp_ipv4
    ```

* tun是虚拟网卡