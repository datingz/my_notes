## 理论

* **TCPReceiver**，这是TCP协议中处理接收数据的部分，让我们整体地认识一下接收端
  * 完成了check0和check1之后，我们可以对它进行完整的认识了
  * ![这是图片](https://ding-dong-ji.top/static/images/CN/check2_001.png)
* 三大核心职责
  * 管理连接的**生命周期**
    * TCP有三次握手和四次挥手，TCPReceiver需要处理这些信息
  * 数据流的**重组与交付**
    * 序列转化
    * 数据重组，重组器负责
    * 数据交付，stream负责
  * 生成**反馈信号**
    * 每收到一个数据端，TCPReceiver就要发送一个确认消息ACK
    * 消息包括两个部分
      * ackno，它是**第一个未重组字节的索引**，这里的索引指的是绝对索引
      * 流量控制窗口的大小，就是available_capacity_
* 本实验聚焦于哪里？
  * 关于连接的生命周期的信息，会收到什么信息，怎么回复对应的信息？
  * 在重组器前收到的是什么样的数据？如何处理成重组器认识的数据段
  * 收到数据段要回什么，怎么回？







## 历程

* 大概要干嘛？
  * 完善TCPReceiver，完成索引转化，还有于发送端的沟通
  
* 首先，完成warp和unwarp的实现
  * warp就是让一个64位的绝对索引变成一个32位的相对索引
    * n就是绝对索引
    * zero_point的值被设为相对索引的0，用来提高程序的稳健性（就像初始化栈空间时给栈指针减去一个随机数）
  * unwarp就是将32位的相对索引还原成绝对索引
    * 如果没有别的信息，是不可能做到还原的，所以这里有一个checkpoint，就是用来告诉你大致的范围，你还原出最接近的数就是正确的绝对索引
  * 卡了好久，实际上不是很好理解，而且需要一点技巧
  
* 然后就去完成接收端的其他部分了
  * 首先明确，一个是绝对序列号（64位），一个是序列号（32位），还有一个是流索引
  
    * 绝对序列号首先被转换成序列号，然后变成序列号，经过传输，TCPReceiver收到序列号，将它转换成绝对序列号（这两个转换已经实现）
    * 绝对序列号的东西经过再次的转换变成重组器接收的流索引，这里不同的地方就在于，绝对序列号里是包含SYN和FIN的，但流索引里没有
  
  * 对于要完成的部分来说
  
    * 它的上游是TCP的发送端的数据，它会收到message，并且也要发送message
  
    * ```c++
      // 这是接收端要返回的message
      struct TCPReceiverMessage
      {
          // 发送的ackno表示期望的流索引转换成的相对索引
        std::optional<Wrap32> ackno {};
          // 滑窗大小（注意size）
        uint16_t window_size {};
        bool RST {};
      };
      ```
      
    * ```c++
      // 这是接收端收到发送端的message
      struct TCPSenderMessage
      {
          // 发过来的相对索引
        Wrap32 seqno { 0 };
      	// SYN表示流的开始
        bool SYN {};
          // data，但不包括SYN和FIN
        std::string payload {};
          // FIN表示是否结束
        bool FIN {};
      	// RST表示是否中断（error）
        bool RST {};
          
        // How many sequence numbers does this segment use?
        size_t sequence_length() const { return SYN + payload.size() + FIN; }
      };
      ```
      
    * 它的下游是重组器
    
    * 将收到的数据处理好，就传给重组器，重组器组装成可靠字节流传给stream，最后传给程序






## 零散的东西

* git部分

  * ```
    # 首先fetch上游
    git fetch upstream
    # 然后合并代码
    git merge upstream/check2-startercode
    # 然后编译文件
    cmake -S . -B build
    cmake --build build
    
    # 完成实验之后
    git add .
    git commit -m "sth"
    git push -u origin lab2
    ```

* C++部分

  * Wrap32 operator+( uint32_t n ) const { return Wrap32 { raw_value_ + n }; }
    * 重载对象加法
    * 这样op + 114就可以直接加到raw_value_ 里
  * bool operator==( const Wrap32& other ) const { return raw_value_ == other.raw_value_; }
    * 重载对象比较
