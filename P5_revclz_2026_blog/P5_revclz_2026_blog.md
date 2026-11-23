# P5_revclz_2026_blog

## 题目：REVCLZ（位反转或前导零计数）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `imm` |

## 描述

立即数最低位为 0 时，将 GPR[rs] 的 32 个二进制位从高到低倒序排列，结果写入 GPR[rt]。最低位为 1 时，从 GPR[rt] 的最高位起统计第一个 1 之前连续的 0，所得计数写回 GPR[rt]。全零输入的计数为 32。两种模式均使用指令执行前的源寄存器值。

## 操作

<pre>
if imm<sub>0</sub> = 0 then
    value ← GPR[rs]
    for i in 0 .. 31
        result<sub>i</sub> ← value<sub>31-i</sub>
    endfor
else
    value ← GPR[rt]
    result ← 32
    for i in 0 .. 31
        if (result = 32) and (value<sub>31-i</sub> = 1) then
            result ← i
        endif
    endfor
endif
GPR[rt] ← result
</pre>
