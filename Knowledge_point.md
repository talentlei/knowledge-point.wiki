Welcome to the knowledge-point wiki!

## C/C++
指针和引用的区别?

 #include<>和#include""的区别

C++结构体和类的数据对齐？

volatile 变量的作用？
指示编译器不对变量做任何优化，每次都从内存读取。
volatile变量在多线程程序很有用，对于全局变量，任意线程都可能修改这些共享对象的变量。用volatile指示编译器不要做优化。

堆和栈的区别?

mutable 关键字？

inline 和宏的区别？

声明和定义的区别？

new和malloc的区别
http://www.cnblogs.com/fly1988happy/archive/2012/04/26/2470542.html

static静态声明和未命名的命名空间的区别？

map 和hash map的区别？

map 和 multimap的区别？

map的实现方法有哪些?

函数名的形参可以只给类型不给形参名吗？  **可以**

**析构函数可以为虚函数**， 构造函数可以为虚函数吗？

常用的垃圾回收方法？
http://blog.csdn.net/chenlei0630/article/details/44308299

类成员变量声明顺序不同 sizeof 不同？
http://m.blog.csdn.net/blog/caiyuanfa/8814476

string 的内存怎么实现？长度的动态变化怎么处理？
隐式公享写时拷贝 http://blog.csdn.net/ljianhui/article/details/22895505

虚函数和继承的关系？虚函数怎么实现？什么是虚函数，虚函数的作用，为什么要有虚函数以及虚函数的使用等等?
http://blog.csdn.net/chenlei0630/article/details/44302973
http://blog.csdn.net/chenlei0630/article/details/44275901

任意**非 static 成员函数都可以是虚函数(意即static成员函数不能是虚函数)**。保留字只在类内部的成员函数声明中出现,不能用在类定义体外部出现的函数定义上。

为什么要有虚函数机制。什么情况会使用多态机制？

有“虚函数”所在的类为抽象类，这种类可以实例化对象（定义对象），其中的虚函数可以被子类进行重写（注意不是重载）。如果一个类中存在“纯虚函数”的话这个类就是虚基类，这种类是没法实例化对象（定义对象）的，虚基类一般用于定义接口。

static的作用？const的作用？

* 定义常量，定义时必须被初始化
* 与其他变量不同,除非特别说明,在**全局作用域声明的 const 变量是定义该对象的文件的局部变量**（记住哦）。此变量只存在于那个文件中,不能被其他文件访问。

extern的作用？
extern 声明不是定义,也不分配存储空间。事实上,它只是说明变量定义在程序的其他地方。程序中变量可以声明多次,但只能定义一次。

explicit的作用？
 抑制隐士转换

友元是怎么回事？

区分const指针和指向const对象的指针
const double *ptr =&a;  //指向const对象的指针
int *const ptr =&a;   //const指针  

什么时候应使用指针形参?什么时候就使用引用形参

重载和const形参的关系？
引用和指针形参可以用来重载，其他类型是重复定义

怎么样减少编译文件依赖?
http://blog.csdn.net/lostown/article/details/664579

.h和.cpp的区别?
http://www.cnblogs.com/shelvenn/archive/2008/02/02/1062446.html

C++ set遍历时是有序的吗？set的实现？ find 和count的用法区别

multimap的实现？

有 class 关键字定义的类和用 struct 定义的类有什么不同?

## Java
1. 在try-catch-finally语句块中插入return ， finally语句块是否能够执行？
可以。
但是在以下1情况将无法执行：
1. 虚拟机在try/catch语句块退出
2. 执行try/catch语句块的线程别杀死。

2. final,finally,finalize的区别

final
a. 修饰变量，变量不可更改；
b. 修饰引用，引用变量不能指向堆上的任何其他对象
c. 修饰方法，方法不能被重写
d. 修饰类，类不能被继承

finall
try/catch/finally  finally一定被执行，可以编写资源回收代码

finalize
当垃圾回收器确定无任何对象指向某个对象实例时，会在销毁对象前调用finalize方法。


3. C++模板和java泛型有何不同。
java泛型必须要求时对象。

## Python

## 设计模式
Singleton 

factory
## Machine Learning

你最熟悉的机器学习算法

logistic 回归是线性分类器  最大似然估计学习

什么时候用最大似然估计，最大后验概率？

区分多分类和**多类分类**

KNN算法的K如何选择  交叉验证

SVM为什么要选择间隔最大分类器： 因为几何间隔和样本的误分次数间存在关系：误分次数<=(2R/o)^2

SVM如何选择核函数
http://www.zhihu.com/question/21883548

LDA 和pLSA不同的是LDA中假设了很多先验分布，且一般参数的先验分布都假设为Dirichlet分布，其原因是**共轭分布时先验概率和后验概率的形式相同**。

## 网络
tcp和udp的区别
http://feinibuke.blog.51cto.com/1724260/340272

## 操作系统
进程和线程的区别？

请描述一下进程切换时操作系统的行为？
保存原进程状态信息，初始化被执行进程的状态信息。  区分内核态和用户态，切换只发生在内核态。
被切换的进程的信息保存在任务状态段(TSS)中。
http://blog.csdn.net/nkguohao/article/details/9187381

什么是中断？进程空间？用户态？内核态？


## 海量数据处理问题

july 博客 http://blog.csdn.net/v_july_v/article/details/7382693

MapReduce  http://blog.jobbole.com/80619/

##Algorithm
二叉树遍历(前中后，递归非递归)

图的BFS，DFS遍历。

二分查找时 mid= (low+high)/2  **最好改为 mid= low+(high-low)/2 防止求和溢出**

##面试问题
自我介绍(要突出亮点)

介绍一下自己的优势，不足(这点要慎重)，以及今后的职业规划(要好好准备)

实习和项目经历中的每个细节要非常熟悉，项目中的难点

工作中遇到的问题(如何解决的？ 要回编故事)

准备一些自己的问题问他们  如：你现在的工作是什么，主要的挑战又是什么?既可以了解将来的工作，表现出对工作和技术的兴趣.

面试结束  对面试官抽出时间面试表示感谢！
