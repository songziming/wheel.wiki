# 构建系统

### 递归 Makefile

每个子模块有自己的专属 `Makefile`，项目外层的 Makefile 递归地调用子模块 Makefile 进行编译。

### 32 位与 64 位的链接

首先，两种模式都能编译，而且能用 objcopy 工具把一种格式的 ELF 转换成另一种格式，但是重定位的时候会出问题，因为 32 位的代码中引用了 64 位 section 中的数据，就会造成重定位的地址长度截断。

原来之所以全部 C 语言都用 64 位，就是这个原因。如果能把 32 位的代码限制在汇编内部，那么重定位就方便多了。

### 链接

Wheel 用的就是 GNU LD 进行链接，通过指定一个 LD Script 文件，实现对内核镜像结构的控制。内核镜像最终是一个 ELF 格式的可执行文件，因为 ELF 格式可以被 Multiboot 引导器识别，这就可以实现更灵活的内存布局。使用 ELF 的确需要一些额外的信息，会让镜像体积大一些，不过这些 overhead 应该可以接受，而且使用 ELF 能带来更多的好处，例如更灵活的 section 放置方式，调试支持（可以根据地址获得函数名）。

但是 ELF 镜像也有很多的种类，特别是 GRUB Legacy 不支持 ELF-64，因此决定了引导器必须采用 GRUB2。但是制作 GRUB2 的磁盘镜像比较复杂，但是制作光盘镜像比较简单。

这里要详细说一下连接器脚本（kernel.lds）的内容。

首先指定输出的架构，

Segment 的类型有以下几种：

```
PT_NULL (0)     Indicates an unused program header.
PT_LOAD (1)     Indicates that this program header describes a segment to be loaded from the file.
PT_DYNAMIC (2)  Indicates a segment where dynamic linking information can be found.
PT_INTERP (3)   Indicates a segment where the name of the program interpreter may be found.
PT_NOTE (4)     Indicates a segment holding note information.
PT_SHLIB (5)    A reserved program header type, defined but not specified by the ELF ABI.
PT_PHDR (6)     Indicates a segment where the program headers may be found.
```

and

```
/*******************************************************************************
 * Segments
 ******************************************************************************/

PHDRS {
    text    PT_LOAD FLAGS(5);           /* read, -----, execute */
    data    PT_LOAD FLAGS(6);           /* read, write, ------- */
    percpu  PT_LOAD FLAGS(6);           /* read, write, ------- */
    init    PT_LOAD FLAGS(6);           /* read, write, execute */
}
```

在 ELF 文件里面，section 可以有两种类型：loadable 和 allocatable，前者的内容是从 ELF 镜像中读取的，后者的内容是随意的，例如 bss 段就属于这一类。还有一些 section，既不是 loadable 也不是 allocatable，而是提供一些调试信息。

### 创建 GRUB 可引导虚拟磁盘镜像

全程 root：

``` bash
dd if=/dev/zero of=img bs=4M count=8> # 32M disk image
mkfs.fat img> > > > > > > # format it with FAT
sudo mount img /mnt
sudo mkdir -p /mnt/boot
sudo grub-install --boot-directory=/mnt/boot --root-directory=/mnt img
sudo umount /mnt
```

其中在执行 `grub-install` 的时候，GRUB 会提示 “File system 'fat' doesn't support embedding”。这是因为我们单纯给这个虚拟磁盘创建文件系统，并没有分区，因此没有 MBR，导致 GRUB 只能占用额外的空间来存储，这条 warning 可以忽略。

磁盘镜像也需要有分区才行。

``` bash
dd if=/dev/zero of=hd.img bs=4M count=8
```

用 `fdisk` 分区：

> wheel git:(restart✗) ➜ fdisk hd.img

> Welcome to fdisk (util-linux 2.25.2).
> Changes will remain in memory only, until you decide to write them.
> Be careful before using the write command.

> Device does not contain a recognized partition table.
> Created a new DOS disklabel with disk identifier 0x115bbdfa.

> Command (m for help): n
> Partition type
>    p   primary (0 primary, 0 extended, 4 free)
>    e   extended (container for logical partitions)
> Select (default p): p
> Partition number (1-4, default 1): 1
> First sector (2048-65535, default 2048):
> Last sector, +sectors or +size{K,M,G,T,P} (2048-65535, default 65535):

> Created a new partition 1 of type 'Linux' and of size 31 MiB.

> Command (m for help): a
> Selected partition 1
> The bootable flag on partition 1 is enabled now.

> Command (m for help): w
> The partition table has been altered.
> Syncing disks.

注意其中的一个数据，唯一的一个分区的起始扇区号是 2048，每个扇区 512 字节，因此第一个分区是从 `hd.img` 1M 的位置开始的。

下面创建两个回环设备：

``` bash
sudo losetup /dev/loop0 hd.img
sudo losetup /dev/loop1 hd.img -o 1048576
```

其中的 `1048576` 就是 1M 的字节数。其中 `loop0` 和 `loop1` 两个文件的名字可以任选，但要和后面一致。

``` bash
sudo mkfs.ext2 /dev/loop1
sudo mount /dev/loop1 /mnt
```

接下来开始安装 GRUB：

``` bash
sudo grub-install --root-directory=/mnt --no-floppy --modules="normal part_msdos ext2 multiboot" /dev/loop0
```

原本的文档里还有一个 `biosdev` 的 module，但是发现这个 module 找不到，于是就把它去掉了。

> 个人对回环文件的理解（待考证）：从上面的例子似乎看出，回环设备就是把一个文件的部分拿出来，变成一个设备来使用。因为文件系统挂载的时候，只能一次挂载一个分区，而硬盘镜像里面有很多分区，因此就需要按照分区的起止位置建立很多个回环文件，然后使用这些回环文件当做分区本身。

- - -

### 制作 GRUB2 光盘镜像

光盘镜像制作容易一些，首先需要准备一个
