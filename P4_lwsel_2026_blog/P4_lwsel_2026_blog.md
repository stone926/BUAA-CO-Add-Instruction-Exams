# P4_lwsel_2026_blog

## 题目：根据读出字的最高位选择写回寄存器

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `imm` |

## 描述

仅用符号扩展后的 16 位立即数形成字节地址，将地址向下对齐到 4 字节边界，再从数据存储器读取完整的 32 位字。读出字的第 31 位为 0 时写入 GPR[rs]，为 1 时写入 GPR[rt]。写回数据是读出的完整字。

练习输入保证对齐后的地址属于数据存储器。

## 操作

<pre>
address ← sign_extend(imm)
vAddr ← address<sub>31..2</sub> || 0<sup>2</sup>
memword ← memory[vAddr]
if memword<sub>31</sub> = 0 then
    GPR[rs] ← memword
else
    GPR[rt] ← memword
endif
</pre>

## 实例

设 `rs = 5`、`rt = 6`，数据存储器中有下列两个字。

| `imm` | 对齐后的字节地址 | 读出字 | 写回 |
| --- | --- | --- | --- |
| `0x0013` | `0x00000010` | `0x01234567` | GPR[5] 写入 `0x01234567` |
| `0x0017` | `0x00000014` | `0x89ABCDEF` | GPR[6] 写入 `0x89ABCDEF` |
