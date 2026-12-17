# 不同时刻跨轨道 TA 定位增益

[阅读报告](不同时刻跨轨道TA定位增益.html) · [Markdown 版](不同时刻跨轨道TA定位增益.md) · [三次观测汇总](data/three_epochs.csv)

## 复现

在 orbit_gain 目录下运行以下命令，使用毕设已有的 Python 环境。实验只读取随附的本地输入。

```sh
../../仿真/.venv/bin/python run.py
```

若单独解压，可使用本机验证过的 Python 3.9 或兼容环境。

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python run.py
```

程序在 data 和 figures 中重建同名结果。校验依赖 assert，运行时请保留断言。图形优先选用 SimSun，另支持系统宋体和 Noto CJK。已附 PNG 与矢量 SVG。报告记录本轮参数与数值，修改参数后需要同步修改 Markdown。执行 python render.py 可将 Markdown 和 PNG 合成为离线 HTML。

## 如何查询结果

[三次观测汇总](data/three_epochs.csv) 中 interval_s 是相邻间隔，span_s 是首末观测总跨度。以第 0、30、60 秒为例，可按 interval_s=30、type=incl 取出混合倾角组。p95_m 为该组各布局等权汇总后的 P95，gain_vs_same_pct 和 gain_vs_single_pct 分别为相对同轨道面三星和单星的误差降幅。lower_pct 和 upper_pct 为相对同面降幅的配对重采样分位点。n_positive 为降幅大于零的布局数。trial_win_pct 是对应单次试验的误差改善比例，分母与 n_positive 不同。

| type | 几何设置 |
|---|---|
| single | 同星三次。相位为 0 |
| same | 三星同轨道面。后两星相位取 12 种有序组合 |
| two2 | 第一、三颗同面，仅第二颗卫星的升交点赤经偏移 ±2° |
| node1 / node2 / node4 / node6 | 三星均为 53° 升轨，后两星的升交点赤经分别偏移 +δ、−δ 或 −δ、+δ |
| incl | 第一颗为 53° 升轨。第二、三颗分别为 53° 降轨和 43° 升轨，或交换顺序 |

[逐布局结果](data/layouts.csv) 中 phase_B_s、phase_C_s 是沿轨相位偏移秒数。order 为 +1 或 −1，表示上述两种排列。plane12_deg 等为实际轨道面夹角。smin 是参考处局部距离雅可比矩阵的最小奇异值。better_starts 检查四个附加初值能否找到位置相差超过 0.1 m 且残差平方和至少减少 0.00001 平方米的解。refine 统计批量高斯牛顿迭代后需采用有界最小二乘复算的次数。

[随机相位检验](data/sensitivity.csv) 将间隔固定为 30 秒，重复 120 个连续相位对，每组 300 次。随机相位种子为 20261217。[星历结果](data/ocm_summary.csv) 的单星基线对三颗星各自连续观测的结果等权汇总，跨轨组对全部六个排列等权汇总。[星历分项](data/ocm_details.csv) 保留每个排列的 P95。[三段过境](data/three_passes.csv) 中 paper_same 和 paper_mixed 为原论文同向和异向对照，same 为严格同轨道面对照，known 表示补偿已知，bias 表示需消除每星常量偏差。后者设定偏差标准差为 300 m。

## 实现与数据来源

model.py 生成轨道、目标样本和 TA，执行局部非线性最小二乘估计。gain.py 负责主试验及三段过境复核。sensitivity.py 更换初始相位样本。ocm.py 在存档轨迹上独立检验。validate.py 校验输入哈希和汇总，并用球面弧长坐标、数值差分与独立优化器复算 942 个样本。figures.py 只读取 CSV 制图。

inputs/baselines.csv 摘取自 d2c_loc/data/extension_trials.csv 的 span 系列和 sequential_trials.csv 的三星、30 秒间隔系列。漂移组保留在摘录中，本次只复核补偿已知和逐星常偏两种情形。inputs 中三条星历由毕设目录下仿真/Starlink真实参数验证_20261025/sources 的原件提取，基准时刻为 2026-10-25T12:00:00Z。原件与输入片段的哈希见 inputs/provenance.json。轨道面法向量由预测位置及七次样条速度计算，地固速度加上地球自转项后再求角动量方向。这里没有使用外场 TA。

每组共享编号 0 至 299 的目标和随机噪声。data/errors.npz 按 keys 对应 error_m 各行，包含主试验和三段过境。data/sensitivity_errors.npz 按 type 保存误差矩阵。data/ocm_errors.npz 中 error_m 的三个维度依次对应 span_s、orders 和试验编号。每个数组的误差单位均为米。数值校验见 [validation.json](data/validation.json) 和 [reproduction.csv](data/reproduction.csv)。
