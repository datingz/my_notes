## 理论



* TCP的特性，先不具体了解原理
  * TCP协议栈是一个分层结构，每一层对上一层提供服务
  * 接收方的处理能力是有限的，不能被一个速度过快的发送方淹没。TCP通过**滑动窗口** 机制来实现流量控制
  * **超时重传**和**快速重传**

* 对于接收端来说，应用程序期望的是可靠的字节流 **Byte Stream**
  * 这个在上一个实验里已经实现了，它的职责就是将顺序正确的字节流传输到信息传递的终点

* 而本实验要实现的**Reassembler **则是接收端Byte Stream的**上游**
  * 在它之前，字节流是乱序的，充满不确定性
  * 这是因为一个长串的字节流被拆分成一段一段的，经过那么不可靠的数据报网络，每个数据段都不是按原有顺序到大，可能后发出的数据段先到达
  * 此时就需要Reassembler 将收到的数据包重组起来，形成可靠字节流

* **Reassembler **的特性
  * 处理乱序
    * 发送端发送数据段，同时发出其在字节流中的索引

  * 处理重叠
    * 由于超时重传和快速重传机制，数据可能会重叠
    * 此时要去掉重叠部分，其他数据都保留好

  * 处理EOF
    * TCP实验特殊的标志位FIN来表示发送方发完所有数据
    * 任何超过EOF标志的数据都应当丢弃

  * 容量限制
    * 它的容量和Byte Stream的容量是固定的，形成一个接收端的**滑动窗口**




## 历程

> 前面的直接跳过，开始 Reassembler 的实现 

* 大概要干的事，就是实现一个Reassembler，把网络上收到的零散的字串重新拼接成一个连续的字节流（这些字串带有索引），然后把整理好的字节流输出到check0完成的ByteStream
* 要用什么数据结构实现呢？
* 这得看的更加清晰一些
  * 相当于有一个巨大的数据，里面按顺序存放数据，然后发送方将数据分割成一段一段的发过来，由于网络的不可靠性，数据可能是乱序或者重复发过来，所以得有Reassembler对数据进行整理
    * 不仅仅是重复，还会重叠，就比如发了index = 30, len = 100, 然后又发index  = 50, len = 100的数据，它们就重叠了
    * TCP为什么要这样做？太艹蛋了吧（之后就会明白）
  * 这个Reassembler是在writer的前端的，它先整理数据，然后按顺序发给write端
  * 发的数据有3个部分
    * data（数据）
    * first_index（索引）
    * is_last_substring（是否是最后一个数据）
  * 如果网络很差，传过来的数据完全有可能是被切的非常碎，同时index不连续
  * Reassembler 的容量是怎么样的？
    * 根据文档的意思，总容量应该是capacity（available_capacity的最大值），但是每次输出数据到writer的时候，都要考虑到available_capacity
    * ![这是图片](https://ding-dong-ji.top/static/images/CN/check1_001.png)
    * 虽然文档里这个图画的史的不行，但是这个图非常重要
* 由此，应该是怎么样的数据结构呢？
  * 能存储键值对的（set, stack, queue,list都排除了）
  * 实际上由于容量的限制，还有数据的顺序，实际上就相当于一个滑窗
    * 我们要在滑窗内接收乱序的字节流
  * 看看数组
    * 插入，查找是O(N )级别的，扩容的时候也是要搬运旧数据
    * 更重要的一点，滑窗滑动的时候会很难受（就是说删除前面的数据时）
    * 基本排除了
  * map
    * 插入，查找，删除是O(logN )级别的
    * 能够承接“稀疏”的数据
  * 双deque（一个存data，一个存index，这也是看别人写才知道可以这样）
    * 插入速度不行，写入快
* 最终还是选择map（红黑树作为底层，索引不重复，自动排序）
  * 重叠的问题应该怎么解决？
    * 插入新元素是，有几种重叠的情况呢？
    * 是应该切割丢弃数据还是把两个数据合并到一起？
* hints
  * 正确处理空字符
    * 在is_last_substring == true的情况下，data可能为空，也可能不为空
    * 在is_last_substring == false的情况下，data可能为空，也可能不为空，但是data为空时，不占用索引
  * 严格的容量限制
    * Reassembler 和stream中的buffer的总和不能超过capacity
    * Reassembler 缓冲区里不能有重复的数据
    * 
  * is_last_substring的串也可能重叠，所以所有的串都按照同一个逻辑处理
  * 重叠逻辑
    * 不能丢掉不该丢的字节，比如说，如果一个串中间重叠了，那么把中间的重叠拿掉就行了
* （实际上很快写出了完善的逻辑，但是操蛋的是debug花了大量的时间，搞到后面都没信心了，程序写出了大量的漏洞，非常多“空洞”，到后面不得不找AI debug，气死我了）
  * 还有一个原因就是文档中有看不懂的地方，误解了很多信息
    * 容量那里
    * is_last_substring 那里

  * 回到代码上，怎么写成bug更少的代码？
    * 语言基础，熟悉该语言的编程规范
    * 善用卫语句，把不合法不需要的情况通通干掉
    * 选择情况分支最少的逻辑，避免不必要的边角漏洞的考虑
    * 调试，项目级的文件的调试和之前的都不一样






## 零散的东西

* 首先得合并远端分支，添加新文件

  * 确保本地在新的分支，避免污染check0

  * 添加官方仓库作为上游

    * ```
      git remote add upstream https://github.com/cs144/minnow.git
      git fetch upstream
      ```

  * 根据文档，合并（origin换成upstream就行）

    * ```
      git merge upstream/check1-startercode
      ```

    * 本实验要的merge

* C++

  * ```c++
    // 这是重组器的构造函数
    // 意思就是拿到一个完成初始化的ByteStream的引用，然后作为Reassembler初始化的参数
    // &&，右值引用
    explicit Reassembler( ByteStream&& output ) : output_( std::move( output ) ) {}
    ```

  * ```c++
    // 为什么调用writer的时候是writer()，writer不也是一个对象吗
    // 这里实际上就是在调用函数，调用的是返回writer对象引用的函数
    this->output_.writer().push(data);
    ```
  
  * return {}，返回函数返回类型的初始化的值
  
  * map.erase(l, r)，l & r组成左闭右开的
  
  * this->buffer_.emplace( first_index, std::move(data) )；
  
    * 骚操作，减少拷贝



```
#include "reassembler.hh"
#include "debug.hh"

using namespace std;

void Reassembler::insert( uint64_t first_index, string data, bool is_last_substring )
{

  if ( is_last_substring ) {
    this->received_last_substring_ = true;
    if ( data.empty() ) {
      this->EOF_index_ = first_index;
      if ( this->expected_index_ == first_index ) {
        this->output_.writer().close();
        this->buffer_.clear();
      }
      return;
    } else {
      this->EOF_index_ = first_index + data.size();
    }
  } else {
    if ( data.empty() )
      return;
  }

 // insert except the index out of range
  uint64_t exp_index = this->expected_index_;
  uint64_t tail_index = first_index + data.size();
  uint64_t bound_index = exp_index + this->output_.writer().available_capacity() - 1;
  // cut the overflow part
  if(first_index > bound_index || (this->received_last_substring_ && first_index >= this->EOF_index_)){
    return;
  }
  if ( tail_index > bound_index) {
    data = data.substr( 0, bound_index - first_index + 1 );
    if ( data.empty() ) {
      return;
    }
  }

  if ( tail_index < exp_index + 1 && !is_last_substring ) {
    return;
  } else if ( first_index < exp_index ) {
    data = data.substr( exp_index - first_index );
    first_index = exp_index;
  }

  auto it = this->buffer_.upper_bound( first_index );
  // cut right
  if ( it != this->buffer_.end() ) {
    uint64_t r_index = it->first;
    while(first_index + data.size() > r_index + it->second.size()){
      auto temp_it = it;
      it++;
      this->buffer_.erase(temp_it);
      if(it != this->buffer_.end()){
        r_index = it->first;
      } else{
        break;
      }
    }

    if( it != this->buffer_.end()){
      r_index = it->first;
      data = data.substr( 0, r_index - first_index );
    }
  }
  
  if ( it != this->buffer_.begin() ) {
    it = std::prev( it );
    uint64_t l_index = it->first;
    uint64_t len = it->second.size();
    // cut left
    if ( first_index >= l_index && first_index + data.size() <= l_index + len ) {
      return;
    } else if( first_index < l_index + len ){
      data = data.substr( l_index + len - first_index);
      first_index = l_index + len;
    }
  }

  if(!data.empty()){
    this->buffer_.emplace( first_index, std::move(data) );
  } else{
    return;
  }

  // find the minimun index
  // decide push or not
  while ( !this->buffer_.empty() ) {
    if ( this->received_last_substring_ && this->EOF_index_ <= exp_index ) {
      this->output_.writer().close();
      this->buffer_.clear();
      return;
    }

    uint64_t min_index = this->buffer_.begin()->first;
    uint64_t len = this->buffer_.begin()->second.size();
    if ( exp_index == min_index ) {
      if(this->received_last_substring_ && min_index + len > this->EOF_index_){
        this->buffer_.begin()->second = this->buffer_.begin()->second.substr(0, this->EOF_index_ - min_index);
        len = this->buffer_.begin()->second.size();
      }
      uint64_t a = this->output_.writer().available_capacity();
      if ( len <= a ) {
        this->output_.writer().push( this->buffer_.begin()->second );
        this->buffer_.erase( this->buffer_.begin() );
        exp_index += len;
      } else {
        std::string temp = this->buffer_.begin()->second.substr( a );
        this->output_.writer().push( this->buffer_.begin()->second.substr( 0, a ) );
        this->buffer_.erase( this->buffer_.begin() );
        this->buffer_.emplace( min_index + a, temp );
        exp_index += a;
        break;
      }
    } else {
      break;
    }
  }

  this->expected_index_ = exp_index;

  // delete garbage
  if (received_last_substring_) {
      auto it_garbage = buffer_.lower_bound(EOF_index_);
      buffer_.erase(it_garbage, buffer_.end());
  }

  // EOF
  if ( this->received_last_substring_ && this->expected_index_ == this->EOF_index_ ) {
    this->output_.writer().close();
    this->buffer_.clear();
  }
}

// How many bytes are stored in the Reassembler itself?
// This function is for testing only; don't add extra state to support it.
// that mean u have to count the bytes but not return a state for counting
uint64_t Reassembler::count_bytes_pending() const
{
  // debug( "unimplemented count_bytes_pending() called" );
  if ( this->buffer_.empty() ) {
    return {};
  }
  uint64_t res = 0;
  for ( auto it = this->buffer_.begin(); it != this->buffer_.end(); it++ ) {
    res += it->second.size();
  }
  return res;
}

```

```
#include "reassembler.hh"
#include "debug.hh"

using namespace std;

void Reassembler::insert( uint64_t first_index, string data, bool is_last_substring )
{

  if ( is_last_substring ) {
    this->received_last_substring_ = true;
    if ( data.empty() ) {
      this->EOF_index_ = first_index;
      if ( this->expected_index_ == first_index ) {
        this->output_.writer().close();
        this->buffer_.clear();
      }
      return;
    } else {
      this->EOF_index_ = first_index + data.size();
    }
  } else {
    if ( data.empty() )
      return;
  }

  // insert except the index out of range
  uint64_t exp_index = this->expected_index_;
  uint64_t tail_index = first_index + data.size();
  uint64_t bound_index = exp_index + this->output_.writer().available_capacity() - 1;
  uint64_t end_start = 0;
  uint64_t end_size = data.size();
  // cut the overflow part
  if(first_index > bound_index || (this->received_last_substring_ && first_index >= this->EOF_index_)){
    return;
  }
  if ( tail_index > bound_index) {
    // data = data.substr( 0, bound_index - first_index + 1 );
    end_size = bound_index - first_index + 1;
    if ( end_size == 0 ) {
      return;
    }
  }

  if ( tail_index < exp_index + 1 && !is_last_substring ) {
    return;
  } else if ( first_index < exp_index ) {
    // data = data.substr( exp_index - first_index );
    uint64_t old = end_start;
    end_start = exp_index - first_index;
    end_size -= end_start - old;
    first_index = exp_index;
  }


  auto it = this->buffer_.upper_bound( first_index );
  // cut right
  if ( it != this->buffer_.end() ) {
    uint64_t r_index = it->first;
    //auto old_it = it;
    while(first_index + end_size > r_index + it->second.size()){
      auto temp = it;
      it++;
      this->buffer_.erase(temp);
      if(it != this->buffer_.end()){
        r_index = it->first;
      } else{
        break;
      }
    }

    // if(old_it != it){
    //   this->buffer_.erase(old_it, it);
    // }

    // cut right
    if( it != this->buffer_.end()){
      r_index = it->first;
      // data = data.substr( 0, r_index - first_index );
      end_size = (r_index - first_index) < end_size ? (r_index - first_index) : end_size;
    }
  }
  
  if ( it != this->buffer_.begin() ) {
    it = std::prev( it );
    uint64_t l_index = it->first;
    uint64_t len = it->second.size();
    // cut left
    if ( first_index >= l_index && first_index + end_size <= l_index + len ) {
      return;
    } else if( first_index < l_index + len ){
      //data = data.substr( l_index + len - first_index );
      if( l_index + len - first_index > end_start ){
        uint64_t old = end_start;
        end_start = l_index + len - first_index;
        end_size -= end_start - old;
      }

      first_index = l_index + len;
    }
  }

  // insert
  if(end_start != 0 || end_size != data.size()){
    data = data.substr(end_start, end_size);
  }
  if(!data.empty()){
    this->buffer_.emplace( first_index, std::move(data) );
  } else{
    return;
  }

  // find the minimun index
  // decide push or not
  while ( !this->buffer_.empty() ) {
    if ( this->received_last_substring_ && this->EOF_index_ <= exp_index ) {
      this->output_.writer().close();
      this->buffer_.clear();
      return;
    }

    uint64_t min_index = this->buffer_.begin()->first;
    uint64_t len = this->buffer_.begin()->second.size();
    if ( exp_index == min_index ) {
      if(this->received_last_substring_ && min_index + len > this->EOF_index_){
        this->buffer_.begin()->second = this->buffer_.begin()->second.substr(0, this->EOF_index_ - min_index);
        len = this->buffer_.begin()->second.size();
      }
      uint64_t a = this->output_.writer().available_capacity();
      if ( len <= a ) {
        this->output_.writer().push( this->buffer_.begin()->second );
        this->buffer_.erase( this->buffer_.begin() );
        exp_index += len;
      } else {
        std::string temp = this->buffer_.begin()->second.substr( a );
        this->output_.writer().push( this->buffer_.begin()->second.substr( 0, a ) );
        this->buffer_.erase( this->buffer_.begin() );
        this->buffer_.emplace( min_index + a, temp );
        exp_index += a;
        break;
      }
    } else {
      break;
    }
  }

  this->expected_index_ = exp_index;

  // delete garbage
  if (received_last_substring_) {
      auto it_garbage = buffer_.lower_bound(EOF_index_);
      buffer_.erase(it_garbage, buffer_.end());
  }

  // EOF
  if ( this->received_last_substring_ && this->expected_index_ == this->EOF_index_ ) {
    this->output_.writer().close();
    this->buffer_.clear();
  }
}

// How many bytes are stored in the Reassembler itself?
// This function is for testing only; don't add extra state to support it.
// that mean u have to count the bytes but not return a state for counting
uint64_t Reassembler::count_bytes_pending() const
{
  // debug( "unimplemented count_bytes_pending() called" );
  if ( this->buffer_.empty() ) {
    return {};
  }
  uint64_t res = 0;
  for ( auto it = this->buffer_.begin(); it != this->buffer_.end(); it++ ) {
    res += it->second.size();
  }
  return res;
}

```

