## 理论

* 好像没什么说的



## 历程



### webget

* 大概就是让你去完成webget文件里的get_url

* 那到底要干什么？

  * ```
    telnet cs144.keithw.org http
    GET /hello HTTP/1.1
    Host: cs144.keithw.org
    Connection: close
    ```

  * 先回顾一下上面的东西，我们要写的就是实现一个东西，接收这些东西，然后返回该GET的内容，流程和上面是一模一样，我们在接收host和path之后，就直接和server“沟通”，获取网页内容

  * ./apps/webget cs144.keithw.org /hello

    * host: cs144.keithw.org
    * path: /hello

* 文档中提到是用TCP，首先注意到一个有趣的地方，就是TCPSocket是继承自Socket的，Socket又继承自FileDescriptor（文件描述符）这个类

  * 那就有一个猜想：会不会实际上程序和服务器之间的“沟通”会和开一个管道，然后进行read和write是类似的（xv6里）
  
* 第一步，还是先整一个对象出来TCPSocket tcp;

  * 然后看看它能用什么函数
  * 发现了connect(), close()。read(), write()也果然有

* 然后再去看这些成员函数需要什么参数，发现connect需要传入一个Address类，然后就去看如何获取Address

  * Address( const std::string& hostname, const std::string& service );
  * 前者就是传入get_URL里的hostname，后者就是传入服务名称

* 然后就是write和read的事情了

  * write就是写入一个完整的GET请求
  * 写完关闭写通道，防止阻塞（半关闭）
  * read，传入一个string buffer，然后循环地读，直到EOF



#### ByteStream

* 首先，到底到做什么
  * 完成一个“可靠的字节流”，相当于做一个**管道**，能够读，能够写
* 数据结构是什么？
  * 首先，这个缓冲区的容器肯定是**先进先出**的
  * 然后文档的提示说是用string，而且peak函数也是返回string_view类型
  * 所以考虑用deque< char >，如果是单纯的string或者数组，那么pop和push会非常难受，性能那一块可能不行
    * pop: O(n)
    * push: O(3n)
  * 但是又有一个新的问题，就是不好peak，peak就是让调用者尽可能多的“偷看”缓冲区的内容（返回string_view），并不一定要返回整个缓冲区的数据
  * 但是deque< char >里面每个元素地址都不一样，那么就是说每次peak就只能返回一个字节，这样会导致调用者疯狂call peak，那也会让性能降低
    * 于是，数据结构就换成deque< string >，它同样能完成任务，而且每次peak时能返回更多的字节
  * 但是现在有个问题，push的时候会有一点不同，如果string data的长度大于剩余空间怎么办？
    * 直接截断，然后等待空间
    * 那些“多出来”的数据怎么办？
    * 答案就是不要了，因为这个是“尽力而为”的，而不用在因为写入的数据超出了缓冲区而进行阻塞
    * 不要了，不代表不写入，只是这次写入字节数为0，然后下次再试一试
* 整体的思路有了，那么现在可以开始写它的类的成员变量了
  * deque< string >
  * capacity，总容量
  * available_capacity，可用容量
  * bytes_pushed
  * bytes_poped
  * bytes_buffered，在缓冲区的数据的字节数
  * is_closed
* 现在又遇到一个奇怪的问题，之前写C时，不都得传入一个结构体的指针才去操作这个“对象”吗，怎么这里啥也没有？
  * 这里就是C++不一样的地方
  * 对于调用某个函数的对象，它的地址会被隐式地传入到函数中，在函数内这个指针被称为“this”，所以直接用this->就行了（也可以省略this指针）
* 然后就开始写了（逻辑不难，但是一写出来就一堆bug）
  * 注意
    * 检查**边界问题**
    * 队列是可以push空字符的，**而且空字符还占位置**（巨坑）
* 性能优化
  * 一开始写出来的时候，性能测试的`pop length 32`这里只有0.7几
  * 优化思路
    * `pop length 4096`的性能可以到8，然后length越小，性能下降严重（比砍一半还多）
    * 这很容易知道为什么，就是pop的块越小，拷贝操作越多，因为pop的块远小于在队列里的块，那么就得拷贝未pop部分，然后`pop_front`，然后再`push_front`，这就是性能下降的原因
    * 所以使用缓存push和缓存pop的思路进行优化
    * 最后`pop length 32`的速度达到2.20，可以说提升不少了，但是`pop length 4096`性能差不多，说明之前的推断没错
    * （不改变数据结构的前提下，大概就这样了）






## 零散的东西



* server版的Ubuntu，还是麻烦了不少，但是更贴近真实开发

  * SSH连接

  * 首先得把网络接通，拿到客户机的IP（艹他妈的，浪费很多时间）

  * 先把网卡打开，然后配置文件

    * ```
      sudo tee /etc/netplan/01-netcfg.yaml > /dev/null <<EOF
      network:
        version: 2  # 冒号后面也要空格
        renderer: networkd
        ethernets:
          ens33:
            dhcp4: true
      EOF
      sudo netplan apply
      ```

    * 这里一定要注意用空格缩进

  * 能ping通8.8.8.8之后，检查SSH状态

    * ```
      sudo systemctl enable ssh
      sudo systemctl start ssh
      sudo systemctl status ssh
      ```

  * 然后在宿主机上输入ssh cs144@192.168.xxx.xxx

  * 然后就美滋滋地用了

  * 下一步，在vscode上用SSH连接你的客户机

  * 虚拟机的磁盘要大一点，不然默认的8GB很快用完，然后ssh就莫名其妙打不开（坑死了，不过也可能是因为用了apt）

* git的话，推荐每关建立在上一关的基础上开一个新的分支

  * git checkout -b lab0 main
  * git checkout -b lab1 lab0
  
* 引用与指针

* 网络编程的“黑话”

  * “服务名称”
    * 一台服务器里有很多端口号，人们约定了特定的端口号做特定的任务
    * 80端口用来做http服务
    * 443端口用来做https服务
    * "http", "https", "ssh"这些就是”服务名称“
  
* C++面向对象基础

  * .hh 和.cc ，一个负责接口的声明，一个负责接口的实现

  * ``` c++
    // Socket 类继承FileDescriptor类
    // public的意思是继承所有FileDescriptor的public和protected的接口（Socket is FileDescriptor）
    // tip: private的东西不行，因为private的意思是只有定义private的那个类可以使用
    // protected，指的是自己和派生类可以用
    class Socket : public FileDescriptor{}
    ```

  * ```c++
    protected:
    	// 成员变量的规约capacity_，加一个下划线，避免混淆
      uint64_t capacity_;
    	// 空初始化，意思就是error = false
      bool error_ {};
    };
    ```

  * ```c++
    // 构造函数
    // ByteStream::声明作用域，当你在类的大括号外面写成员函数时，必须加上作用域
    // : capacity_( capacity )这是成员初始化列表，如果还有其他成员要初始化，那就继续 , xxx_()
    // 列表初始化一定要按照成员顺序
    ByteStream::ByteStream( uint64_t capacity ) : capacity_( capacity ) {}
    ```

  * ```c++
    // explicit用来修饰构造函数，禁止编译器进行隐式类型转换，强制要求用户进行显式调用
    explicit ByteStream( uint64_t capacity );
    ```

  * string_view，它存在的意义就是避免复制，只看不动内容，提高性能（本质就是一个指针还有偏移量）

  * ```c++
    // 这里的const指的是，不修改任何变量，保证只读语义
    // 因为这个函数只返回状态
    bool is_closed() const;
    ```

  * sub_str(pos, len)
  
    * 太蠢了，一开始以为是两个都是位置