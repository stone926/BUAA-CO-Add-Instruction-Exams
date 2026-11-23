# P5_bgeal_2026_blog

## 题目：BGEAL（有符号大于等于时分支并链接）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `imm16` |

## 描述

将 GPR[rs] 和 GPR[rt] 按 32 位有符号数比较。若 GPR[rs] 大于或等于 GPR[rt]，将本指令地址加 8 写入 GPR[31]，并在延迟槽之后跳转。目标地址以本指令地址加 4 为基址，加上 imm16 表示的有符号字偏移乘以 4。

若比较条件不成立，不写 GPR[31]，延迟槽之后顺序执行。两种情况下都执行延迟槽。

## 操作

<pre>
I:
    condition ← GPR[rs] ≥ GPR[rt]
    target_offset ← sign_extend(imm16 || 0<sup>2</sup>)
    if condition then
        GPR[31] ← PC + 8
    endif
I+1:
    if condition then
        PC ← PC + target_offset
    endif
</pre>

`I` 处的 PC 指向本条 BGEAL，`I+1` 处的 PC 指向延迟槽。
