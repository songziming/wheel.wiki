1. GRUB 引导

2. Wheel 内核开始执行。此时 CPU 处在保护模式下，首先执行的代码位于 `kernel/boot.asm`，工作包括设置内核栈、设置 PAE 分页、设置长方式 GDT、进入 64 位模式。之后跳转到 `main` 函数开始执行。

    这里设置的分页并没有用到 GRUB 提供的内存信息，而是完全对等映射前 4GB 的物理地址空间。详细的内存管理信息见其他 Wiki 页面。

3. `main` 函数开始执行，首先解析 GRUB 传递的 MultibootInfo，并使用其中的 memory-map 信息初始化物理内存管理器，创建 buddy 位图。之后，内核便可以使用 malloc 和 free 来动态分配/释放内存了（仅限内核）。

4. 初始化 ACPI。目前的 ACPI 驱动还很原始，并不能实现任何电源管理的功能，其目的仅仅是找到 MADT，并由此获取 CPU 和 APIC 的信息。如果 MADT 没有找到，那么回滚到 MP Table 方式，继续搜索多处理器相关的数据结构。

5. 初始化 local APIC。