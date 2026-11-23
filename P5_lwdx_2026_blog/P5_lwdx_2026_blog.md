# P5_lwdx_2026_blog

## 题目：LWDX（加载字并按地址和数据选择目的寄存器）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `base` | `idx` | `offset` |

## 描述

将 GPR[base] 与 16 位有符号字节偏移 offset 相加，取低 32 位作为有效地址 vAddr。清零 vAddr 的低两位，从所得字地址 pAddr 读取完整的 32 位字 memword。

将 vAddr 的第 6 至 2 位与 memword 的低 5 位逐位异或，再清零异或结果的最低位。将所得值与 5 位无符号字段 idx 相加，对 32 取模，得到目的寄存器编号。将整个 memword 写入该寄存器。目的编号的奇偶性与 idx 相同，编号可以为 0。编号为 0 时，寄存器 0 保持为零。

## 操作

<pre>
address_sum ← GPR[base] + sign_extend(offset)
vAddr ← address_sum<sub>31..0</sub>
pAddr ← vAddr<sub>31..2</sub> || 0<sup>2</sup>
memword ← memory[pAddr]
masked ← (vAddr<sub>6..2</sub> xor memword<sub>4..0</sub>) and 0x1E
sum ← (0 || masked) + (0 || idx)
target ← (0 || sum) mod 32
GPR[target] ← memword
</pre>

地址计算使用本指令写回前的 GPR[base]。idx 参与目的编号计算，其对应的寄存器内容不参与运算。

## 限制

练习输入保证对齐后的读地址位于数据存储器范围内。有效地址 vAddr 可以不对齐，读字时使用向下对齐后的 pAddr。
