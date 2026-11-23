# P6_lnb_2026_blog

## 题目：LNB（加载与参考值最接近的字节）

## 编码

| 31..26 | 25..21 | 20..16 | 15..0 |
| --- | --- | --- | --- |
| `xxxxxx` | `base` | `rt` | `offset` |

## 格式

`lnb base, rt, offset`

## 描述

按 `lw` 的方式计算有效地址并加载一个 32 位字。以执行前 GPR[rt] 的低 8 位为参考值，在加载字的四个字节中选出与参考值绝对差最小的字节。字节和参考值都按无符号数解释，绝对差相同时选择编号最小的字节。

字节 0 是加载字的最低 8 位，字节 3 是最高 8 位。以所选字节的编号为 idx，将该字节零扩展到 32 位，写入编号为 rt + idx 的通用寄存器。rt 是指令中的寄存器编号，编号相加按无符号数处理。

## 操作

<pre>
vAddr ← GPR[base] + sign_extend(offset)
memword ← memory[vAddr]
ref ← GPR[rt]<sub>7..0</sub>
min_dist ← 256
for i in 0 .. 3
    x ← memword<sub>8*i+7..8*i</sub>
    if (0 || x) ≥ (0 || ref) then
        dist ← (0 || x) - (0 || ref)
    else
        dist ← (0 || ref) - (0 || x)
    endif
    if (0 || dist) &lt; (0 || min_dist) then
        min_dist ← dist
        idx ← i
        selected ← x
    endif
endfor
GPR[rt + idx] ← zero_extend(selected)
</pre>

dist 和 min_dist 以 9 位无符号数保存，256 大于任一实际距离。offset 是 16 位有符号字节偏移。

## 限制

- 测试保证有效地址字对齐且加载的字位于数据存储器范围内。
- rt ≤ 28，因此目的寄存器编号不会超过 31。目的编号为 0 时，GPR[0] 保持为零。
