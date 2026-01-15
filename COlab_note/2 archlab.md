## archlab



### 理论

* Y86架构（ATT风格）

  * movq被拆成4个
    * irmovq rrmovq mrmovq rmmovq
    * (i立即数，r寄存器，m内存，用以指代src和dst)
  * 4个整数操作指令
    * addq subq andq xorq
    * 只能对寄存器数据进行操作
    * 操作之后回设置三个操作码ZF（零），SF（符号），OF（溢出）
    * 这三个操作符是根据结果来的
    * ZF = (RES == 0), SF = (RES符号位 == 1), OF = 有符号运算时溢出
  * 7个跳转指令
    * jmp jle jl je jne jge jg
  * 6个条件传送指令（mov）
  * call pushq popq
  * halt暂停指令执行
  * 寄存器
    * 数量少一点
    * 同样遵循规约
  
* 指令编码（长度为1-10字节，与x86相比大大简化）

  * 指令代码icode（4bit）+指令功能ifun（4bit）+寄存器标识符（4bit+4bit）+常数（小端，8字节）
    * 一种指令代码指代是某类指令
    * 指令功能则是指代某类指令中的具体的指令（功能不一样）
    * 比如addq subq andq xorq的指令代码都是6，指令功能从0，1，2，3分别对应不同的指令
    * ![这是图片](https://ding-dong-ji.top/static/images/CO/lab2_001.png)
  * 寄存器标识符
    * 用一个数字（占4bit）对应一个寄存器
    * 两个数字表示rA rB，前者是源寄存器，后者是基址寄存器
    * （%r15被删去就是为了用f来表示无寄存器）
    * <img src="https://ding-dong-ji.top/static/images/CO//lab2_002.png" alt="这是图片" style="zoom:150%;" />
  * 异常

* 顺序实现

  * （下面说的操作不一定都是要执行的，是指令中有就会执行）
  * 取指
    * 取出icode和ifun
    * 如果有rA/rB，取出（rA=寄存器标识符，rB=...）
    * 如果有常数数字，也取出（valC=$imm）
    * 计算得到下一条指令地址
  * 译码
    * srcA和srcB存放对应的寄存器
    * 读取rA/rB字段指明的寄存器（valA=rA存的寄存器里面的值，valB=...）
  * 执行
    * 执行指令指明的操作（比如valE=valA+valB，valE=valB+valC）
    * 计算内存引用的有效地址
    * +/-栈指针（pop/push）
    * 设置条件码访存
    * 如果指令是条件传送指令，那么就根据条件码取更新寄存器
    * 如果指令是跳转指令，在这里也会选择分支，设置状态
  * 访存
    * 读内存的数据
    * 写数据到内存
  * 写回
    * 写回寄存器
  * 更新PC
    * 地址更新为下一条指令地址（操作PC硬件）
    * 如果是跳转指令，那么会根据条件的结果判断，如果要跳转，就设置成跳转地址，否则和上面一样

* <img src="https://ding-dong-ji.top/static/images/CO//lab2_003.png" alt="这是图片" style="zoom: 50%;" />

* 这个是对应的硬件设计

  * 寄存器文件（file在这里实际上是“一组有序排列的存储单元”的意思，tmd翻译的不明所以）
    * 它是CPU内部的高速的存储单元
    * srcA & srcB，分别存放rA & rB，如果没有寄存器，就存0xf
    * 从srcA & srcB中可以读出寄存器对应的值(valA & valB)
    * dstE，指定存放计算结果valE的寄存器，比如说rrmovq中，dstE就是rB
    * dstM，指定用来存放访存阶段的读取的数据valM的寄存器
    
  * CC
    * cond根据条件码和功能码来生成cnd信号，设置条件传送

  * stat

* CPU流水线

  * **打个比方**
  * 在此之前，让我们了解一下什么是流水线，自助餐厅应该都去过吧，假设菜品分为A：主食，B：主菜，C：甜品，D：饮料，E：水果
  * 这些菜品按ABCDWE依次排列
  * 在流水线的设计中，通常让顾客排成一条队伍，就按找ABCDE的顺序通过，而不是每次就让一个人走完ABCDE才让下一个人进入
  * 流水线提高了吞吐量，本来同样时刻只有1个人，现在可以有5个人
  * 但是也稍微增加了延迟，只需要水果的人和需要所有菜的人通过的时间一致
  * **计算流水线**
  * 一个指令已经被我们分成了6个阶段，指令完成取指的时候，取指的电路就是“空的”，我们同样可以将指令的执行流水线化
  * <img src="https://ding-dong-ji.top/static/images/CO//lab2_004.png" alt="这是图片" style="zoom: 67%;" />
  * 可以看到，在一个时钟周期内，可以同时让5个阶段的电路都得到利用
  * **流水线冒险（说实话，称之为冒险有点奇怪）**
    * **数据冒险**
    * <img src="https://ding-dong-ji.top/static/images/CO//lab2_005.png" alt="这是图片" style="zoom: 67%;" />
    * 此时rrmovq指令在译码阶段，需要读取%rcx寄存器的值，但是此时上一条指令实际上还没有执行完成，它需要在W（写回）阶段才将计算的值写回寄存器
    * 这种情况出现的本质就是两条相邻指令的寄存器存在id值相等的情况
      * 具体来说是指令1的rB要在指令2里的rB相同
    * 此时有两种解决方法，第一种就是遇到这种情况就在两条指令间插入3个nop指令
    * 这样iaddq的W阶段结束后，就轮到rrmovq的D阶段
    * 但是这个暂停会严重影响性能，因为数据冒险经常出现，每次出现都空转3个周期
    * 所以有第二种方法，**数据转发**
    * 就是将iaddq中E的计算结果转发到rrmovq，这样就不用暂停指令了
    * 但不是所有的情况都是这样，涉及内存读写的，比如mrmovq 0x8(%rcx), rax iaddq $0x114, %rax
    * mrmovq必须要到M阶段完成才能读内存从而得到正确的计算结果
    * 这时候就要插入一个气泡再数据转发
    * 这种情况本质就是第一条指令涉及内存读写
    * **控制冒险**
    * 对于条件跳转指令，标志位的设置要等到E阶段才能知道
    * 而后面绝对正确的指令要到该指令过了E阶段才能知道
    * 也就是说，如果使用最保守的策略，是在跳转指令后面加2个空转指令
    * 这样正确的指令就在条件跳转指令的M阶段取指
    * 但是这同样造成CPU的浪费
    * 这里用最简单的策略，就是永远假设跳转
    * 如果在E之后发现是不跳转，那就用两个气泡把不正确的那两条指令挤出去
    * 如果是跳转，那就美滋滋了
  
  

### 零散的东西

* HCL语法

  * bool布尔信号

  * `F`, `D`, `E`, `M`, `W`：对应流水线五个阶段

  * _stall 保持当前寄存器内容不变

  * _bubble 气泡，将该流水线寄存器清空为气泡（无效指令）

  * ```
    word d_dstE = [
    	D_icode in { IRRMOVQ, IIRMOVQ, IOPQ, IIADDQ} : D_rB;
    	上面的意思是如果满足条件，那么d_dstE = D_rB
    	D_icode in { IPUSHQ, IPOPQ, ICALL, IRET } : RRSP;
    	1 : RNONE;  # Don't write any register
    	上面的意思是默认情况（就像if-else if里面最后的else）
    ];
    ```

  * 关于大小写前缀

    * 比如说，d_xxx 是 D 阶段组合逻辑的输出，它将在下一个时钟上升沿被写入 D/E 流水线寄存器，变成 E_xxx




#### Part A

* 这个部分是干嘛的？

* 阅读了文档，大概知道它是让你用Y86的指令去“翻译”三个C语言程序

* 然后再去用Y86模拟器去验证

* 之前的实验差不多都是让你看汇编语句，现在真正开始写汇编（为PartB的流水线打基础）

* 第一个遇到的疑问就是，如何写那些乱七八糟的“开头”，要先写一个完整的框架，不能只写函数里面的内容

  * ```
    # 这个是最简单的Y86程序
    .pos 0
    halt
    ```

  * ```
    # 现在加上main函数
    .pos 0
    call main
    halt
    
    main:
    	ret
    ```

  * 现在可以尝试编译&模拟运行

  * ```
    ./yas test.ys   # 编译
    ./yis test.yo   # 模拟运行
    ```

  * ```
    # 这里给出了骨架参考
    
    	.pos 0
    	irmovq stack, %rsp
    	call main
    	halt			# 结束程序
    
    # 这里是文档给出的链表
    
        .align 8
    ele1:
        .quad 0x00a
        .quad ele2
    ele2:
        .quad 0x0b0
        .quad ele3
    ele3:
        .quad 0xc00
        .quad 0
    
    main:
        irmovq ele1, %rdi
        call sum_list
        ret
    
    sum_list:
        # 程序在这里写
    
    
    # 设置栈起始位置
        .pos 0x200
    stack:
    
    ```
  
  * rsum，首先得了解汇编中的递归是什么样的
  
  * ```
    rsum_list:
    	# 前面的部分h，出口也在h
        andq %rdi, %rdi
        je out
        mrmovq (%rdi), %rcx
        mrmovq 0x8(%rdi), %rdi
        pushq %rcx
        
        # 后面的部分t，以call指令为分界
        call rsum_list
        popq %rcx
        addq %rax, %rcx
        rrmovq %rcx, %rax
        ret
    out:
        xorq %rax, %rax
        ret
    ```
  
  * ```
    这个就是递归的“完全体”，指令实际上就是走了这么多次
    h1
    h2
    h3
    h4->out, 然后执行ret，实际上程序从在h3时call的下一条指令开始执行，也就是从t3开始
    t3->ret，程序来到t2
    t2->以此类推
    t1->ret到main函数了
    从h1到h4就是“递”，从t3到t1就是“归”
    ```
  
  * 汇编中的递归与高级语言的有一点不一样，就是要手动保存，就是上面的pushq %rcx & pop %rcx
  
  * copy，太简单了，不说了



#### Part B

* 首先学习Y86顺序实现
  * iaddq在顺序实现里是怎么样的？
  * 先想一想addq iaddq之间的区别
  * 区别就是，addq将rA寄存器的数加到rB寄存器，iaddq是将立即数加到rB寄存器，从具体步骤看，它们之间的区别
  * 取指
    * addq指令长度是2个字节，读出2个寄存器
    * 因为有立即数，所以iaddq指令长度是10个字节，先读出1个寄存器，然后从后八位读取立即数(valC)
  * 译码
    * addq从2个寄存器中读出2个数据
    * iaddq从1个寄存器中读出1个数据
  * 执行
    * 都是执行加法
  * 哪一步让它们有本质区别？实际上细节在于执行
    * addq中，valE=valA+valB
    * iadd中，valE=valC+valB
* 然后学一下hcl语法
  * 这看起来和C语言有点像
  * 但是它不是过程式语言，不是从上到下执行
  * 它是一种声明式的语言，相当于在描述物理电路
  * 根据注释就能知道这么修改了

> tips: 直接make VERSION=full会报错，因为matherr函数不用了，所以直接声明一个空函数就OK了



#### Part C

* 首先得知道CPU流水线
* 然后就是流水线冒险
* 一开始什么也没修过的性能是这样的：15.18
* 性能优化技术
  * 代码层面的优化，指令越少越好，跳转和条件判断越少越好
    * 先看看copy的代码是怎么样的
      * 它将一个一个数组里的值搬到另一个数组里，然后统计并返回其中正数的数量
    * 首先能优化的就是使用iaddq，直接把两条指令变成1条
      * 优化完之后变成12.70
    * 还可以循环展开（一开始都不知道是什么意思）
      * 因为条件判断和跳转指令会导致冒险，所以会大大降低指令执行速度，所以条件判断和跳转指令越少越好
      * 又因为这里的len是不确定的，所以只能尽可能展开循环而不能全部展开
      * 这里选择展开成一次循环搬运两次
        * len得分奇偶数，可以一开始先判断，然后如果是奇数那就先执行一次
        * 为了进一步减少跳转，使用条件传送
      * 12.15，感觉优化的不多，可能是展的有问题
  * 流水线优化（已经完成，但是可以参考它是如何优化的）
  
    * 首先，SEQ变成SEQ+，已经将PC更新放到了取指阶段，所以只剩下5个阶段
    * 优化数据冒险
      * 在D阶段拿到上一条指令E阶段的计算结果
    * 优化控制冒险
      * 跳转策略以及预测分支失败后的补救

```
#/* $begin ncopy-ys */
##################################################################
# ncopy.ys - Copy a src block of len words to dst.
# Return the number of positive words (>0) contained in src.
#
# Include your name and ID here.
#
# Describe how and why you modified the baseline code.
#
##################################################################
# Do not modify this portion
# Function prologue.
# %rdi = src, %rsi = dst, %rdx = len
ncopy:

##################################################################
# You can modify this portion
	# Loop header
	xorq %rax,%rax		# count = 0;
	andq %rdx,%rdx		# len <= 0?
	jle Done		# if so, goto Done:

Loop:	
	mrmovq (%rdi), %r10	# read val from src...
	rmmovq %r10, (%rsi)	# ...and store it to dst
	andq %r10, %r10		# val <= 0?
	jle Npos		# if so, goto Npos:
	irmovq $1, %r10
	addq %r10, %rax		# count++
Npos:	
	irmovq $1, %r10
	subq %r10, %rdx		# len--
	irmovq $8, %r10
	addq %r10, %rdi		# src++
	addq %r10, %rsi		# dst++
	andq %rdx,%rdx		# len > 0?
	jg Loop			# if so, goto Loop:
##################################################################
# Do not modify the following section of code
# Function epilogue.
Done:
	ret
##################################################################
# Keep the following label at the end of your function
End:
#/* $end ncopy-ys */
```



