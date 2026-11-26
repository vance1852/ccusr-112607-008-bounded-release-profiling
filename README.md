# 预算内链路诊断与可比较发布证据

这里的设备、合作方及业务记录均为合成资料。两份记录分别从同一清册开始，可独立读取。记录包含申请、通知及实际观察，申请可能未获准。

## 资料字段

`records/inventory.json` 是初始清册。两份 `.jsonl` 文件均以每行一个 JSON 对象保存观察。`at` 是记录进入值班侧的演练秒，同一秒按原文件顺序。`kind` 标识记录类别。另有字段时，业务发生时间由记录自身给出。

policy 的 strata 按 site/class 区分，chance 是采集选择时允许的概率，preselected 是替身预先给定的选择抽签，不能用结果倒推出纳入机会。limits 给采集预算。sampling_overhead_ms 分别由 instrument 收集，同一 trace 的 app_ms 与用户总耗时不同。coverage_window 给比较允许的时间窗，min_complete 是对照两边各自要求的完整样本。标签 generation 源自 request。

## 运行

在仓库根目录使用 Python 3.11 标准库。

```sh
python3 source_reader.py records/shift.jsonl
python3 source_reader.py records/comparison.jsonl
python3 -m unittest discover -s tests -v
```

读取工具按记录到达顺序显示原始资料，`--kind` 可按类别筛选。
