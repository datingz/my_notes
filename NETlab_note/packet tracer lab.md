## 基础入门



#### PC直连通信

* 设备：2台PC
* 两台PC直连
* 设置IP地址，设置子网掩码
* 其中一台去ping另外一台



#### 交换机局域网通信

* 设备：2台PC+1台交换机
* 用直通线把两台PC连接到交换机
* ping测试
* 使用simulation模式，可以清晰的看到每一步数据包是怎么发的
  * 相当于debug模式



#### 跨交换机通信

* 设备：4台PC+2台交换机
* PC0，PC1连switch0，PC2，PC3连switch1
* 两台switch用交叉线连接



#### 静态路由实验

* 设备：4台PC+2台交换机+2台路由
* 划分成2个网段
* 每个子网连一台路由器
* 配置接口，然后添加静态路由(CLI)
* 使用simulation模式，去ping另外的网段的PC
  * 观察第一次ping的行为
  * 第一次ping成功了，那就再ping一次，观察有什么不同

* 思考
  * 为什么前后不一样？（ARP）
  * 为什么要广播

* 扩展
  * 清除APR缓存（路由，交换机，PC）
  * 思考什么时候会广播
  * 思考有了IP地址，ARP为什么还记录MAC地址




#### DHCP实验

* 设备：多台PC+1台交换机+1台路由
* 多台PC连接交换机，交换机连路由
* 首先，给路由设置一个端口
* 然后，给路由配置DHCP
* 然后点击PC的DHCP选项，发现IP什么的都自动分配了
* 最后ping一下
* 思考
  * DHCP怎么做到“自动分配”的
    * 用simulation模式，然后先将PC设置为static，然后再设置成DHCP
    * 然后就观察
  * DNS是什么，为什么是8.8.8.8



#### DNS + Web服务器实验

* 设备：1台PC+1台server+2台交换机+2台路由器
* 首先，先参照静态路由实验先将它们连起来
* 然后开始设置
  * 设置server的HTTP，编辑index.html，写一些你想写的html内容
  * 设置server的DNS，添加www.test.com域名
  * 设置PC的DNS的地址

* 设置完之后，我们就可以在PC上的浏览器去浏览http://www.test.com了
* simulation模式观察访问一个网站会经历什么
* 思考
  * DNS是用来干嘛的
  * 为什么要“三次握手”“四次挥手”
  * 第三次握手和HTTP请求是同时发出的






## 进阶实验



> tip: 尽量手动接线



#### 动态多部门网络

* 设备：3台路由器(2911)+3台交换机+多台PC
* 拓扑图：![这是图片](https://ding-dong-ji.top/static/images/CN/lab2_001.png)
* 背景：
* 假如你开了一家公司里面有
  * 研发部
  * 市场部
  * 行政部
* 你的需求是
  * 一般三个部门分隔开
  * 在有需要时，部门之间可以互相通信
  * “自愈能力”，不能因为一点故障就整个网络都不行了
* 首先，配置路由器和交换机的连接
* 配置PC，设置IP和默认网关（为了简单，不用自动分配先）
* 然后，难点来了，路由器的环状连接应该如何配置？
  * R0连R1，R2
  * R1连R0，R2
  * R2连R1，R0
* 连完就配置RIP
* 使用simulation观察刚刚配置好的RIP是怎么运作的
* 制造故障，并观察RIP如何有“自愈”功能
  * 关闭R0连R1的接口，然后用R0下的PC ping R1下的PC
  * 观察到，关闭后立刻ping是ping不通的，过了一会，又神奇的可以ping了
* 思考：
  * RIP的原理是什么，怎么做到“动态”的
  * 为什么3个路由用环状连接？（“自愈”的根本条件）
  * 制造故障后，过多久会“自愈”
  * 有环状连接的路由，那有没有网状的？

（进阶版，先隔离每个部门，然后给出部门间通信的渠道）





#### VLAN与单臂路由

* 设备：1台路由器+1台交换机+4台PC
* 拓扑：路由连交换机（Trunk模式），交换机连4台PC
* 背景：同样是有3个部门，需求同样是既相互隔离又能有一定的沟通能力
* 首先，创建两个VLAN，然后给每个连接PC的接口设置VLAN
* 然后，设置PC，用某个VLAN下的PC去ping另一给VLAN下的PC
  * 结果是ping不通的
* 给连接路由器的交换机的接口设置trunk
* 打开路由接口g0/0
* 配置单臂路由
  * 给VLAN10和20设置子接口
  * 设置PC的IP地址和默认网关

* 思考：
  * 为什么要划分VLAN
  * 路由器是如何做到在“自己内部”划分出“部门网关”的
  * 单臂路由的好处是什么
  * 子接口是怎么一回事




#### NAT与ACLs

* 设备：公司内网（复用上一个实验）+边界路由器+ISP路由器+公网服务器
* 拓扑图：![这是图片](https://ding-dong-ji.top/static/images/CN/lab3_001.png)
* 首先，配置端口，使得它们之间的可以跑通
* 然后配置静态路由（R0，R1要配置，接发都要设置，为了简便，不用动态路由）
* 配置边界路由器R1，它负责将内网地址转成公网地址
* 配置ISP路由器R2
* 配置公网环境
  * ISP路由器就负责和服务器的连接
  * 服务器设置IP地址和默认网关（ISP）

* 先做到将服务器ping通，然后测试HTTP访问，测试FTP（PC上用cmd，ftp 203.0.0.1之类的）
  * HTTP和FTP都通

* 然后设置ACL拦截，配置边界路由器
  * HTTP通，但是FTP不通

* 思考
  * 为什么要内网转公网
  * 内网转公网之后，数据包发回时，边界路由器怎么“知道”发回的IP地址
  * 为什么要设置ACL拦截
  * 端口是什么




> 做完这些实验，也没感觉到“分层”啊，最多分两层，哪来那么多层？
>
> 别急，可以先去看一下网络怎么分成五层的
>
> 然后做最后一个实验



#### 数据包的视角

* 设备：服用静态路由实验的拓扑
* 使用simulation模式，然后点击信封图标（add simple PDU）
* 然后一路观察“OSI Model”标签页还有“Outbound PDU Details”标签页
  * 层级亮就说明是设备关注这个层级
  * 关注数据包是如何被层层打包，然后被层层拆包的



## 零散的东西

* CLI

  * ```
    Router> enable				! 进入特权模式
    Router# configure terminal	! 进入配置界面
    
    ! 配置连接 PC0 的接口
    Router(config)# interface gig0/0	! 指定接口
    ! 给该接口分配IP地址并附上掩码，这个地址是PC0的默认网关
    ! 可以把路由看成“多网卡主机”，每个接口看作是一个具有转发数据功能的网卡
    Router(config-if)# ip address 192.168.1.1 255.255.255.0 
    Router(config-if)# no shutdown		! 接口默认关闭，现在要开启
    Router(config-if)# exit				! CLI是逐级返回的，退出interface那一层
    
    ! 配置连接 R1 的接口
    Router(config)# interface gig0/1
    ! 252的二进制是1111 1100
    Router(config-if)# ip address 10.0.0.1 255.255.255.252
    Router(config-if)# no shutdown
    Router(config-if)# exit
    
    ! 添加静态路由
    ! 告诉路由，如果要访问192.168.2.0的话，下一跳的地址是IP为10.0.0.2的路由
    Router(config)# ip route 192.168.2.0 255.255.255.0 10.0.0.2	
    
    Router(config)# end
    ! 烧录的意思
    Router# write
    ```
    
  * ```
    ! 如果配错了接口就这样
    interface g0/0
    no ip address
    ```
  
  * ```
    ! 检查接口和路由表
    Router# show ip interface brief
    Router# show ip route
    ! 查看配置的静态路由
    Router# show running-config | include ip route
    ```
    
  * ```
    ! 查看APR缓存表
    Router# show ip arp
    
    ! 清除缓存
    Router# clear arp-cache
    ```
  
  * ```
    ! 配置DHCP
    ! 定义一个名为“LAN”的地址池
    Router(config)# ip dhcp pool LAN
    ! 告诉路由器LAN属于哪个IP
    Router(dhcp-config)# network 192.168.10.0 255.255.255.0
    ! 设置网关
    Router(dhcp-config)# default-router 192.168.10.1
    ! 设置DNS地址
    Router(dhcp-config)# dns-server 8.8.8.8
    ! 附加信息（可选）
    Router(dhcp-config)# domain-name test.local
    ! 排除地址（不分配给PC）
    Router(dhcp-config)#ip dhcp excluded-address 192.168.10.1 192.168.10.10
    
    ```
  
  * ```
    ! 查看DHCP绑定
    show ip dhcp binding
    ```
  
  * ```
    ! 启用RIP协议
    Router(config)# router rip
    Router(config-router)# version 2        ! 推荐用RIPv2，因为支持子网掩码
    ```
  
  * ```
    ! 宣告哪些网段需要“学习”，route0为例
    Router(config-router)# network 192.168.1.0
    Router(config-router)# network 10.0.12.0
    Router(config-router)# network 10.0.31.0
    Router(config-router)# no auto-summary    ! 关闭自动汇总，更精确控制路由
    ```
  
  * ```
    ! 让路由器打印RIP路由更新包的内容
    Router# debug ip rip
    ```
  
  * ```
    ! 创建VLAN
    Switch# conf t
    Switch(config) #vlan 10
    Switch(config-vlan)# name fuck
    Switch(config-vlan)# exit
    Switch(config)# vlan 20
    Switch(config-vlan)# name shit
    Switch(config-vlan)# exit
    ! 看看VLAN有没有创建成功
    Switch#show vlan brief
    ```
  
  * ```
    ! 给接口划分VLAN
    Switch(config)#int fa0/1
    Switch(config-if)#switchport mode access
    Switch(config-if)#switchport access vlan 10
    Switch(config-if)#no shutdown
    Switch(config-if)#exit
    ```
  
  * ```
    ! 设置trunk链路
    Switch(config)#int fa0/5
    Switch(config-if)#switchport mode trunk
    Switch(config-if)#switchport trunk allowed vlan 10,20
    Switch(config-if)#no shutdown
    Switch(config-if)#exit
    Switch(config)#exit
    ! 查看是否设置成功
    Switch#show interfaces fa0/5 switchport
    ```
  
  * ```
    ! 为VLAN10创建子接口，相当于虚拟出的“部门网关”
    Router(config)#int g0/0.10
    ! dot1Q 10表示VLAN10的数据包打上标签Tag=10，通过 Trunk 发到路由器（交换机来打标签，然后路由器识别）
    Router(config-subif)#encapsulation dot1Q 10
    Router(config-subif)#ip address 192.168.10.1 255.255.255.0
    Router(config-subif)#exit
    ```
    
  * ```
    ! 配置边界路由器
    Router(config)#int g0/0
    ! 描述这个接口
    Router(config-if)#description Inside (to Company)
    ! 添加内网连公网的默认网关
    Router(config-if)#ip address 192.168.99.1 255.255.255.0
    ! 标记NAT方向
    Router(config-if)#ip nat inside
    Router(config-if)#no shutdown
    
    Router(config)#int g0/1
    Router(config-if)#description Outside (to ISP)
    ! 配置公网IP（/30，说明是点对点连接）
    Router(config-if)#ip address 202.100.10.1 255.255.255.252
    Router(config-if)#ip nat outside
    Router(config-if)#no shutdown
    ```
    
  * ```
    ! 在边界路由器上，匹配出要出网的私有地址的范围
    Router(config)#access-list 1 permit 192.168.0.0 0.0.255.255
    ! 指定匹配这些地址的流量，全部转换成外网口（g0/1）的IP
    Router(config)#ip nat inside source list 1 int g0/1 overload
    ```
  
  * ```
    ! 查看边界路由器翻译情况
    show ip nat translations
    ```
  
  * ```
    ! 在边界路由器上设置“保安”
    ! 只允许HTTP（TCP/80）访问外部网站，禁止FTP（TCP/21）
    Router(config)#access-list 100 permit tcp any any eq 80
    Router(config)#access-list 100 deny tcp any any eq 21
    Router(config)#access-list 100 permit ip any any
    ! 将设置绑定到特定接口
    Router(config)#int g0/1
    Router(config-if)#ip access-group 100 out
    ```
  
  * 
  
* Windows cmd里关于网络的命令行

  * ```
    # 查看本机IP地址
    ipconfig
    ```

  * 
  
* 局域网（以10.0.0.0，掩码255.255.255.252为例）

  * 网络地址：10.0.0.0
  * 广播地址：10.0.0.3
  * 其他可分配IP，10.0.0.1和10.0.0.2
  * （所以address/30格式通常被用于点对点连接）

* 关于数据包

  * 源IP（从哪里来，方便回包）+目的IP（到哪里去）

* RIP协议，是一种动态路由协议

  * 原理：路由器每30秒广播自己的路由表，同时也接受相连的路由器的广播，但是跳数会加1

* NAT（网络地址转换）

  * 能把你的内部私网地址（192.168.x.x）在出网时转换成一个公网地址（202.100.10.1）