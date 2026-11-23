# P6_bel_2026_blog

## 题目：按字节匹配并链接的条件分支

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `offset` |

## 格式

`bel rs, rt, label`

## 描述

将执行本指令时的 `GPR[rs]` 和 `GPR[rt]` 视为四个同位置字节，字节 0 是最低 8 位。逐位置比较这四对字节。

恰有一对相等时，以该对中相等字节的低 5 位作为目的寄存器编号，将本指令地址加 8 写入该寄存器，执行延迟槽后跳到 `label`。没有相等对或有多对相等时，不写链接，作废延迟槽并继续执行本指令地址加 8 处的指令。

若目的寄存器编号为 0，寄存器写入无效，但唯一匹配仍使分支成立并执行延迟槽。

## 操作

<pre>
I:
    left ← GPR[rs]
    right ← GPR[rt]
    match_count ← 0
    destination ← 0
    for i in 0 .. 3
        left_byte ← left<sub>8*i+7..8*i</sub>
        right_byte ← right<sub>8*i+7..8*i</sub>
        if left_byte = right_byte then
            match_count ← match_count + 1
            destination ← left_byte<sub>4..0</sub>
        endif
    endfor
    if match_count = 1 then
        target ← PC + 4 + sign_extend(offset || 0<sup>2</sup>)
        GPR[destination] ← PC + 8
    endif
I+1:
    if match_count = 1 then
        PC ← target
    else
        NullifyCurrentInstruction()
    endif
</pre>

在 `I` 处，PC 指向本条 `bel`。offset 是 16 位有符号字偏移，目标地址以本指令的 PC + 4 为基址。`I+1` 是延迟槽。
