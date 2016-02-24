80 列宽

### Style-Assembly

Wheel 的汇编使用 Yasm 汇编器，Intel 语法，每个指令前空4格，指令的操作数对齐。

汇编程序中如果导出了符号，需要将global伪指令写在文件开头。

> 关于内联汇编还是汇编程序。某些模块不能简单地划分为 `*.c` 和 `*.h`，还要加上汇编文件 `*.asm`。对于一些指令比较少的汇编实现，倾向于实现为内联汇编的内联函数；其他大型一些的函数，就以汇编文件的形式写成。

### Style-C

使用 C 语言，使用 Linux 风格的变量命名法，即所有变量名均用小写，单词之间使用下划线分隔开。所有的类型都以 `_t` 结尾。

Wheel 使用 C99 标准，新标准给了 C 语言许多类似 C++ 的特性，同时还不失 C 语言的灵活性。

### Struct

在 C 语言中创建结构体变量的时候，需要 struct 关键字（即使 C99 标准也这样）。为了方便，使用下面的方式：

``` c
struct some_type {
    int body;
    struct some_type *self;
} __attribute__((packed));
typedef struct some_type some_type_t;
```

将结构体定义和 typedef 分离，可以让结构更加清晰，也可以让GCC扩展看起来更加舒服。

### OO

Wheel 的代码使用 C 语言编写，但是用到了面向对象的思想。

使用面向对象的思想将代码模块化，每个模块有一个 c 文件，和一个 h 文件。每个模块都声明有初始化函数，和相关成员函数。例如，console 模块具有以下成员：

- `console_init()`
- `console_print_raw(char *str)`

大多数模块声明的并不是类，也就是这些模块并不会有多个实例。这时模块函数就不需要 self 指针了。
