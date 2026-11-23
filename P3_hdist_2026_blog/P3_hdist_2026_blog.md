# P3_hdist_2026_blog

## 题目：HDIST（计算汉明距离）

## 编码

| 31..26 | 25..21 | 20..16 | 15..11 | 10..6 | 5..0 |
| --- | --- | --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `rd` | `xxxxx` | `xxxxxx` |

## 描述

逐位比较指令执行前 GPR[rs] 和 GPR[rt] 的 32 位值，统计对应位不同的个数。将该计数作为零扩展的 32 位值写入 GPR[rd]。

## 操作

<pre>
different ← GPR[rs] xor GPR[rt]
distance ← 0
for i in 0 .. 31
    distance ← distance + different<sub>i</sub>
endfor
GPR[rd] ← zero_extend(distance)
</pre>

distance 为 6 位，范围为 0 至 32。rd 为 0 时，GPR[0] 保持为 0。

## 示例

若 GPR[rs] 为 `0xa5a500ff`、GPR[rt] 为 `0xa5a500f0`，则只有最低 4 位不同，写入 GPR[rd] 的值为 `0x00000004`。
