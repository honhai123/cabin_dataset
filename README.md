# Cabin vibration dataset / 舱段振动实测数据

本仓库整理舱段随机振动试验数据。共两个频带，每个频带各两次试验。原始文件名保留。

## 数据概况

| 频带 | 试验 | 原始记录 | TXT 导出采样率 | TXT 文件头标记的每通道点数 |
|---|---|---|---:|---:|
| 20–1000 Hz | run_1 | Random_Y_1.ldsf | 3200 Hz | 192000 |
| 20–1000 Hz | run_2 | Random_Y_2.ldsf | 3200 Hz | 192000 |
| 20–2000 Hz | run_1 | Random_Y_3.ldsf | 6400 Hz | 383999 |
| 20–2000 Hz | run_2 | Random_Y_4.ldsf | 6400 Hz | 384000 |

TXT 为约 60–120 s 的导出片段，仅在本地保留，不上传。本表的采样率和点数来自 TXT 文件头，不代表已核实 LDSF 完整记录时长。原始试验名均为 Random_Y_*；激励方向的物理定义应结合试验坐标系确认。

## 文件组织

- `band_20_1000/run_1/frequency_signal/`
- `band_20_1000/run_2/frequency_signal/`
- `band_20_2000/run_1/frequency_signal/`
- `band_20_2000/run_2/frequency_signal/`

各目录包含两类 UNV：
- `pinyu_<频带上限>_<次数>.unv`：113 条实测 PSD，包括 A1–A37 的 XYZ 共 111 个响应通道和 C1、C2 两个控制通道。
- `pinyu_<频带上限>_C_<次数>.unv`：AvgCtrl 平均控制谱及 Reference 参考谱。Reference 是目标参考谱，不应作为独立实测响应。

PSD 单位为 g²/Hz，频率间隔为 2 Hz。20–1000 Hz 文件包含 491 个频点，20–2000 Hz 文件包含 991 个频点。导出软件标识为 Simcenter Testlab。

注意：原始文件中存在 37 个三轴响应测点标识。研究中实际采用多少测点，应依据筛选及测点映射确定，不能直接用论文中的测点数覆盖原始通道清单。

## 原始时域 LDSF

4 个 LDSF 作为 Release 附件分发，不进入普通 Git 历史。**已上传并发布：[下载 v1.0.0 原始 LDSF 附件](https://github.com/honhai123/cabin_dataset/releases/tag/v1.0.0)。**

| 原始文件 | 对应目录 | 字节数 |
|---|---|---:|
| Random_Y_1.ldsf | band_20_1000/run_1 | 251023360 |
| Random_Y_2.ldsf | band_20_1000/run_2 | 251023360 |
| Random_Y_3.ldsf | band_20_2000/run_1 | 541777920 |
| Random_Y_4.ldsf | band_20_2000/run_2 | 497332224 |

下载后应将 LDSF 放回相应试验目录的 `time_signal/` 下。LDSF 是专有二进制格式，通常需 Testlab 或兼容软件读取；当前研究代码使用相应的 TXT 导出文件。

## 完整性与范围

`manifest.json` 列出 12 个非 TXT 原始文件的相对路径、字节数、SHA-256、存储方式及 LDSF 下载链接。4 个 LDSF 均已发布；GitHub 附件 SHA-256 与本地原始文件清单逐一核对一致。

本次整理不包括 TXT、有限元 ODB/CAE、论文、算法及后处理结果。原始 UNV 内容保持不变。未擅自指定数据开放许可；使用与再分发许可请联系仓库所有者。
