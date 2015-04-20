#effective C++

### 2 尽量以const,enum,inline替换#define
* 对于单纯变量 ， 最好以const对象或enums替换#define
* 对于形似函数的宏(macros)，最好改用inline函数替换#define

const 可以容易发现错误;enums更像#define 不能够取地址;

### 3 尽可能使用const
将某些东西声明为const可以帮助编译器侦测出错误用法。const可被施加于在任何作用域内的对象，函数参数，函数返回类型，成员函数本体。
