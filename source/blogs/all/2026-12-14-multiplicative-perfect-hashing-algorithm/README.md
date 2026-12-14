# 基于乘法完美哈希的静态集合成员判断算法

前几天看到一篇文章，说Google的[Guava](https://github.com/google/guava)在判断一个字符是不是空格时，用到了一个极致优化的[哈希算法](https://github.com/google/guava/commit/31e1f16989ec41b360b074caebdc58e0117ecf68)：

```java
public static final CharMatcher WHITESPACE = new FastMatcher("WHITESPACE") {
    private static final String TABLE = "\u0009\u3000\n\u0009\u0009\u0009\u202F\u0009"
        + "\u0009\u2001\u2006\u0009\u0009\u0009\u0009\u0009"
        + "\u180E\u0009\u2029\u0009\u0009\u0009\u2000\u2005"
        + "\u200A\u0009\u0009\u0009\r\u0009\u0009\u2028"
        + "\u1680\u0009\u00A0\u0009\u2004\u2009\u0009\u0009"
        + "\u0009\u000C\u205F\u0009\u0009\u0020\u0009\u0009"
        + "\u2003\u2008\u0009\u0009\u0009\u000B\u0085\u0009"
        + "\u0009\u0009\u0009\u0009\u0009\u2002\u2007\u0009";

    @Override public boolean matches(char c) {
    public boolean matches(char c) {
      return TABLE.charAt((-844444961 * c) >>> 26) == c;
    }
}
```

一次乘法，一次移位，一次判断，没有任何分支跳转，因此速度极快。

### Unicode空格

除了标准的空格（U+0020），Unicode字符还有大量的其他空格字符，这里列出Unicode标准定义的25个空格字符：

| Unicode编码 | 说明 |
|-------------|------|
| U+0009 | 水平制表符 TAB |
| U+000A | 换行 LF |
| U+000B | 垂直制表符 VT |
| U+000C | 换页 FF |
| U+000D | 回车 CR |
| U+0020 | 普通空格 |
| U+0085 | 下一行 NEL |
| U+00A0 | 不换行空格 |
| U+1680 | 欧甘文字空格 |
| U+2000 | 半个全身空格 |
| U+2001 | 全身空格 |
| U+2002 | 半角宽空格 |
| U+2003 | 全角宽空格 |
| U+2004 | 三分之一全身空格 |
| U+2005 | 四分之一全身空格 |
| U+2006 | 六分之一全身空格 |
| U+2007 | 数字空格 |
| U+2008 | 标点空格 |
| U+2009 | 窄空格 |
| U+200A | 极窄空格 |
| U+2028 | 行分隔符 |
| U+2029 | 段落分隔符 |
| U+202F | 窄不换行空格 |
| U+205F | 中等数学空格 |
| U+3000 | 表意文字空格（中文全角空格） |

注意：由于历史上Unicode标准改动过多次空格字符的定义，JDK和Guava的空格字符表和Unicode目前的标准并不一致。

### 如何判断空格字符

现在，给定一个空格字符的集合，如何判断一个字符是不是在这个集合中？

第一种方法是用`if ... else ... if ... else ...`把25个字符依次比较一遍，第二种方法是先构造一个Set集合，再判断字符在不在集合中。

第一种方法慢在大量的分支语句，导致CPU因为分支预测失败而降低执行效率，第二种方法慢在哈希碰撞，以及需要复杂的数据结构。

Guava的做法是构造一个完美哈希函数，它把每个空格字符的哈希映射到`0`~`31`这个区间，且没有重复，这样，传入一个空格字符，必然有：

```plain
hash(ch) = 0 ~ 31
```

但是，由于哈希映射在一个极窄的区间，传入字符`A`映射到`1`怎么办？方法是先构造一个32个元素的数组，把空格字符按哈希位置填到对应的索引位置，这样根据哈希取出对应索引的字符，做一次比较，就能判断出该字符是不是空格字符。

那剩下的空位怎么办？Guava的做法是填入不相关字符，只要确保它的哈希与索引对不上即可。

顺着这个思路我们把算法再优化一下，假设有n个非0整数构成的集合，要快速判断一个整数是否在这个集合内，可以先构造一个容量为2<sup>m</sup>的数组，确保2<sup>m</sup>>=n，然后，构造一个基于乘法的完美哈希函数：

```plain
hash(x) = (magic * x) >> (32 - m)
```

确保其中一个元素的哈希为`0`，再把剩下的未映射的索引位置填`0`，就得到了一个可以快速判断集合的数组。

让GPT整理一下，它给出了一个形式化定义：

### 算法定义

给定一个集合：

```math
S=\left\{x_0,\;x_1,\;\dots,\;x_{n-1}\right\}
```

要求：

- 所有元素都是非零整数；
- 所有元素互不相同；
- 集合在编译期或初始化时确定。

选择一个容量为2<sup>m</sup>的数组：

```math
T\left[0\dots2^m-1\right]
```

构造乘法哈希：

```math
h\left(x\right)=\left(\left(M\times x\right)\;mod\;2^{32}\right)>>\left(32-m\right)
```

要求：

1. 所有集合元素的哈希值互不相同；
2. 其中一个元素的哈希值为`0`；
3. 未映射的槽位全部填`0`。

构造：

```math
T\left[h\left(x_i\right)\right]=x_i
```

这样就可以实现一个极其高效的查询算法：

```c
static inline bool contains(uint32_t x)
{
    uint32_t h = (x * MAGIC) >> SHIFT;
    return table[h] == x;
}
```

该算法具有以下特性：

- 不需要链表；
- 不需要开放寻址；
- 不需要额外的key-value结构；
- 不需要判断哈希冲突；
- 不需要处理数组越界；
- 不需要额外的零值标记。

对于不存在的元素，虽然存在哈希碰撞，但`table[h]==x`保证了不存在“假阳性”。

最后让GPT写一个暴力搜索脚本：

```python
# magic_hash.py
#-*- coding: utf-8 -*-

MASK32 = 0xFFFFFFFF


def find_magic(values):
    """
    搜索满足条件的最小 32-bit MAGIC。

    返回:
        magic: 最小魔术数字
        m: 哈希表大小的指数
        table: 构造好的哈希表

    哈希函数:
        hash(x) = ((magic * x) & 0xFFFFFFFF) >> (32 - m)
    """

    # 转换为 uint32
    values = [x & MASK32 for x in values]

    if not values:
        raise ValueError("集合不能为空")

    if 0 in values:
        raise ValueError("集合元素不能为 0")

    if len(set(values)) != len(values):
        raise ValueError("集合元素不能重复")

    n = len(values)

    # 自动确定最小 m，至少使用 2 个槽位
    m = max(1, (n - 1).bit_length())

    size = 1 << m
    shift = 32 - m

    print(f"集合大小: {n}")
    print(f"哈希表容量: {size}")
    print(f"m = {m}, shift = {shift}")
    print("开始搜索 MAGIC ...", end="", flush=True)

    # 使用 stamp 数组，避免每次搜索都重新清空
    # stamp[idx] == magic 表示当前 MAGIC 已占用该槽位
    stamp = [0] * size

    for magic in range(1, 1 << 32):
        if magic & 0xFFFFFF == 0:
            # 输出一次进度
            print(".", end="", flush=True)

        has_zero = False
        collision = False

        for x in values:
            h = ((magic * x) & MASK32) >> shift

            if stamp[h] == magic:
                collision = True
                break

            stamp[h] = magic

            if h == 0:
                has_zero = True

        if collision or not has_zero:
            continue

        # 找到最小 MAGIC，构造最终数组
        table = [0] * size

        for x in values:
            h = ((magic * x) & MASK32) >> shift
            table[h] = x

        print(f"\n找到 MAGIC!")
        print(f"MAGIC = 0x{magic:08X}")
        print(f"m     = {m}")
        print(f"SIZE  = {size}")

        return magic, m, table

    raise RuntimeError("不存在满足条件的 32-bit MAGIC")


def verify(magic, m, table, values):
    """验证哈希表的正确性"""

    mask = MASK32
    shift = 32 - m

    # 检查集合内所有元素
    for x in values:
        h = ((magic * x) & mask) >> shift
        assert table[h] == (x & mask)

    # 检查零值
    assert table[0] != 0

    print("验证通过！")


if __name__ == "__main__":

    values = [
        0x0009, 0x000A, 0x000B, 0x000C, 0x000D,
        0x0020, 0x0085, 0x00A0, 0x1680,
        0x2000, 0x2001, 0x2002, 0x2003,
        0x2004, 0x2005, 0x2006, 0x2007,
        0x2008, 0x2009, 0x200A,
        0x2028, 0x2029, 0x202F, 0x205F,
        0x3000
    ]

    magic, m, table = find_magic(values)

    verify(magic, m, table, values)

    print("\n// C 代码:")
    print(f"#define MAGIC 0x{magic:08X}")
    print(f"#define SHIFT {32 - m}")
    print(f"#define SIZE  {1 << m}")

    print("\nstatic const uint32_t table[SIZE] = {")
    for i in range(0, len(table), 4):
        items = " ".join(f"0x{x:08X}," if x != 0 else "0x0,       " for x in table[i:i+4])
        print(f"    {items}")
    print("};")
    print("static inline bool is_in_collection(uint32_t x) {")
    print("    uint32_t h = (MAGIC * x) >> SHIFT;")
    print("    return table[h] == x;")
    print("}")
```

来看一下运行结果：

```plain
$ python magic_hash.py
集合大小: 25
哈希表容量: 32
m = 5, shift = 27
开始搜索 MAGIC ...........
找到 MAGIC!
MAGIC = 0x08FD3817
m     = 5
SIZE  = 32
验证通过！

// C 代码:
#define MAGIC 0x08FD3817
#define SHIFT 27
#define SIZE  32

static const uint32_t table[SIZE] = {
    0x0000200A, 0x00002028, 0x00002029, 0x00000020,
    0x0,        0x0,        0x0,        0x0,       
    0x00001680, 0x0000202F, 0x00000009, 0x0000000A,
    0x0000000B, 0x0000000C, 0x0000000D, 0x00003000,
    0x0,        0x0,        0x0,        0x000000A0,
    0x00002000, 0x00000085, 0x00002001, 0x00002002,
    0x00002003, 0x00002004, 0x00002005, 0x00002006,
    0x00002007, 0x00002008, 0x00002009, 0x0000205F,
};
static inline bool is_in_collection(uint32_t x) {
    uint32_t h = (MAGIC * x) >> SHIFT;
    return table[h] == x;
}
```

这样我们就找到了判断Unicode空格的Magic：`0x08FD3817`。

如果在2<sup>32</sup>内找不到符合要求的Magic怎么办？这个时候就要把数组容量扩大一倍，让符合要求的哈希分布概率增加。
