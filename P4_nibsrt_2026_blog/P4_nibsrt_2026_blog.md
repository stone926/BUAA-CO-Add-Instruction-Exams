# P4_nibsrt_2026_blog

## 题目：按 rt 的置位数排序八个半字节

## 编码

| 31..26 | 25..21 | 20..16 | 15..11 | 10..6 | 5..0 |
| --- | --- | --- | --- | --- | --- |
| `xxxxxx` | `rs` | `rt` | `rd` | `xxxxx` | `xxxxxx` |

## 描述

将 GPR[rs] 的旧值从最高位到最低位分成八个半字节，每个半字节表示一个 0 到 15 的无符号整数。统计指令中 `rt` 字段的五位里有多少个 1。计数为偶数时，八个值从高到低写成降序。计数为奇数时，八个值从高到低写成升序。保留每个值的出现次数，将排序后的 32 位结果写入 GPR[rd]。

## 操作

<pre>
source ← GPR[rs]
for i in 0 .. 7
    a[i] ← source<sub>(31 − 4 × i)..(28 − 4 × i)</sub>
endfor
count ← 0
for i in 0 .. 4
    if rt<sub>i</sub> = 1 then
        count ← count + 1
    endif
endfor
for i in 0 .. 6
    for j in (i + 1) .. 7
        if (0 || a[j]) &lt; (0 || a[i]) then
            temp ← a[i]
            a[i] ← a[j]
            a[j] ← temp
        endif
    endfor
endfor
if count mod 2 = 0 then
    GPR[rd] ← a[7] || a[6] || a[5] || a[4] || a[3] || a[2] || a[1] || a[0]
else
    GPR[rd] ← a[0] || a[1] || a[2] || a[3] || a[4] || a[5] || a[6] || a[7]
endif
</pre>

## 实例

设 GPR[rs] 的旧值为 `0x8F1038A2`。

| `rt` 的五位 | 置位数 | 排列方向（从高位到低位） | GPR[rd] 的写回数据 |
| --- | --- | --- | --- |
| `10100` | 2 | 降序 | `0xFA883210` |
| `00100` | 1 | 升序 | `0x012388AF` |
