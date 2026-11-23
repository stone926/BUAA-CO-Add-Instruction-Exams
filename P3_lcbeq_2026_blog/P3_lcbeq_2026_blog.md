# P3_lcbeq_2026_blog

## 题目：LCBEQ（读取内存字并比较分支）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `offset` |

## 描述

将 16 位有符号字偏移 offset 换算成字节位移。用这个位移加上执行前 GPR[rs] 的值，得到数据存储器的读地址。若读出的 32 位字等于执行前 GPR[rt] 的值，则跳到 PC + 4 加上同一个字节位移所得的地址，否则从 PC + 4 顺序执行。本指令只读取数据存储器，无通用寄存器写回。

## 操作

<pre>
displacement ← sign_extend(offset || 0<sup>2</sup>)
vAddr ← GPR[rs] + displacement
memword ← memory[vAddr]
if memword = GPR[rt] then
    PC ← PC + 4 + displacement
endif
</pre>

## 限制

数据存储器的读地址保证字对齐，所读的字位于数据存储器范围内。本指令无分支延迟槽。

## 示例

若当前 PC 为 `0x3030`，offset 的位模式为 `0xfffd`，GPR[rs] 为 `0x010c`，则字节位移为 −12，读地址为 `0x0100`。若该地址处的字和 GPR[rt] 都是 `0x80abcdef`，下一条指令的地址为 `0x3028`。
