# P5_lwdr_2026_blog

## 题目：LWDR（加载字并选择目的寄存器）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `011011` | `base` | `rt` | `offset` |

## 格式

`lwdr rt, offset(base)`

## 描述

按 `lw` 的规则计算有效地址并读取一个 32 位字 data。将指令字段 rt 和 data 的低 5 位按无符号数相加，对 16 取模后再加 16，得到目的寄存器编号 dest。将完整的 data 写入 GPR[dest]。

## 操作

<pre>
vAddr ← GPR[base] + sign_extend(offset)
data ← memory[vAddr]
sum ← (0 || rt) + (0 || data<sub>4..0</sub>)
dest ← ((0 || sum) mod 16) + 16
GPR[dest] ← data
</pre>

offset 是 16 位有符号字节偏移。地址计算使用指令执行前的 GPR[base]。sum 为 6 位无符号数，两个加法均按无符号数计算。

## 限制

测试保证有效地址字对齐且加载的字位于数据存储器范围内。目的寄存器编号始终在 16 至 31 之间。
