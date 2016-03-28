# Wheel Wiki

这个 Wiki 相当于 Wheel 系统的开发笔记，里面的内容不仅包括 Wheel 的开发过程，开发中的一些思考，还有对某些问题的专项研究和分析。

- - -

## 重构记录

Wheel 的开发中有过许多次重构，最后一次完整重构时，已经有了基本的内存管理、中断控制、多核管理。重构是因为初期的某些设计后来被证明严重影响了性能或进一步开发，因此需要推倒重来。不过，重构并不是完全放弃之前的成果。每一次重构，都比前一次重构完成更多的功能，实现更高级的效果。并且重构之后，能够根据之前的经验进行更优的设计。

以下是几次重构要主要考虑的问题：

#### Higher-Half Kernel

简单来说，Higher-Half Kernel 就是在虚拟地址上，将内核映射到高地址区域。这样做带来的不便仅仅是分页建立的时候麻烦一些。但是分页机制是不可避免的，因此实现 Higher-Half Kernel 也无妨。

但是要注意的是内核装载的地址，一般都选择直接放在 1M 的位置，因为 1M 以下是基础内存，里面有很多

#### 内核镜像格式

一直都是用纯二进制镜像，这种格式的镜像只能顺序存放代码段、数据段、BSS 段。如果使用 ELF 也有不足，不如自己在内核中添加自展的代码，实现正确的展开。

#### 启动流程

Wheel 是一个 64 位的 OS，限于无法将 32 位和 64 位的目标文件链接在一起，之前一直压缩 32 位代码的比例，尽量全部 64 位。但是 GRUB 引导过后的环境是 32 位保护模式，因此必然需要一些 32 位的初始化代码。为了方便这部分全部由汇编实现，因此 Makefile 中的编译规则就比较简单，因为所有的 C 代码都是 64 位。

然而，目前发现，如果编写一些 32 位的 C 语言代码，进行保护模式下的初始化，然后再跳转到 64 位模式似乎更加方便。因此需要解决的一个问题就是如何将这两种不兼容的目标文件链接到一起。方法也很简单，就是使用 `objcopy` 工具把目标文件转变为统一的架构，例如 `elf64-x86-64`，然后就可以用 `ld` 进行链接了。

#### 构建系统

最简单的构建系统就是一个 `Makefile`。但是简单就有代价，上一个版本中，由于只有一个 `Makefile`，并搜索全部的源代码根据后缀名进行编译，导致编译规则不灵活。

因此，这里了解一下递归 `Makefile` 的技术。递归执行 `Makefile` 起始很简单，将规则写成这样就可以：

``` make
subsystem:
    cd subdir && $(MAKE)    # or $(MAKE) -C subdir
```

当然，实际情况不可能这么理想，外层和内层的 `Makefile` 之间需要通信，需要共享变量和选项。对于 Makefile 来说，每个环境变量都是一个 make 变量，因此改变环境变量的取值也会改变 make 中的变量的值。不光如此，在 Makefile 执行其中的规则时，当前定义的变量也会同步到系统的环境变量中。也就是，Makefile 的变量和系统环境变量其实是一致的。

关于构建系统有一个专题页面进行讨论。

关于启动镜像，应该说这和操作系统本身并没有关系，只要做出了内核 ELF 镜像就算成功。

#### 学习 Linux

Linux 是一个很棒的操作系统，这点没有问题，因此可以从 Linux 中学来很多关于 OS 的设计。而且在 Linux 内核中，许多设计都是经过了长时间实践检验的，非常可靠。但任何事情都可能走向极端，Linux 的复杂度还是很高的，如果直接照抄 Linux，势必会引入很多不必要的复杂性。因此

- - -

## 引导

引导虽然容易，但是有一个问题必须说明。

Wheel 支持 Multiboot 的两个版本，其中第二个版本的 Multiboot 规范在实现上需要内核镜像提供一个引导头，但这个引导头长度不定，可以包含许多 tag。不过 GRUB2 实现的时候，要求每个 tag 的长度都是 8 字节的倍数。

GRUB2 要求，每个 tag 的起始地址都是 8 字节的整数倍，而且 tag 的长度也是 8 字节的整数倍。

MB2 引导代码：

```
; multiboot spec version 2
MB2_MAGIC   equ 0xe85250d6              ; multiboot 2 magic number
MB2_ARCH    equ 0                       ; i386

[section .boot]
ALIGN 8
mb2_header:
    dd      MB2_MAGIC
    dd      MB2_ARCH
    dd      mb2_header_len
    dd      -(MB2_MAGIC+MB2_ARCH+mb2_header_len)

ALIGN 8
.multiboot_info_request:
    dw      1, 0    ; type = 1, flags = 0
    dd      32      ; size
    dd      1       ; boot command line
    dd      2       ; bootloader name
    dd      4       ; request basic memory information
    dd      5       ; bios boot device
    dd      6       ; request memory map
    dd      9       ; ELF symbols

ALIGN 8
.end_of_tags:
    dw      0, 0    ; type = 0, flags = 0
    dd      8       ; size

mb2_header_len  equ $ - mb2_header
```
