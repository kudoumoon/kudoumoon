<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night-small.jpg">
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a3/lake-day-small.jpg">
    <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night-small.svg">
    <source media="(max-width: 680px)" srcset="./assets/a3/lake-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a3/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a3/lake-night.svg">
    <img src="./assets/a3/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon，雪山、橙旗、薄雾与湖面上的粼粼波光">
  </picture>
</p>

### 视野之外，智能体该记住什么？

我是新疆大学计算机科学与技术专业的本科生，研究**视频世界模型中的空间记忆**。&nbsp; [English](./README.md)

身后是墙，还是一扇敞开的门？我在 [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety) 中测试智能体需要记住哪些细节，才能安全地后退一步。

**384 次判断完全一致，为什么仍然漏掉了 8 条危险路径？**

在受控仿真中，LECS V3 与不限制表面采样点数量的参考方法都放行了 **72 条危险路径中的 8 条**。压缩记忆保留了这组测试中的全部判决，也保留了其中的错误。对照场景的真实几何，才能发现这些漏判。

<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a3/probe-zh-small.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a3/probe-zh.png">
    <source media="(max-width: 680px)" srcset="./assets/a3/probe-zh-small.svg">
    <img src="./assets/a3/probe-zh.svg" width="100%" alt="仿真案例 215102。相机转过身后，V3 和参考方法都估计还剩 6.30 毫米空隙，实际会与栏杆重叠 6.63 毫米。虚线路径未执行。">
  </picture>
</p>

**案例 215102**　转身后的最后六帧里，有无栏杆的画面完全相同。两种方法都估计还剩 6.30 毫米的空隙，身体却会与栏杆重叠 6.63 毫米。

<details>
<summary>对照案例 215112，看看选点如何改变判断</summary>

[![两条栏杆附近的候选路径。215112 正确拦截，215102 漏判。](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · 拦截**　按水平距离选点的基线方法估计还有 13.94 毫米的空隙。V3 保留了栏杆上的另一个点，估计会重叠 5.20 毫米，实际重叠量为 6.58 毫米。
- **215102 · 漏判**　V3 和参考方法都高估了间隙。去掉存储上限后，这条路径仍然被放行。

图中按记录的相机位置和朝向慢放观察过程，视野范围为示意。间隙按三维几何计算。所有候选动作均未执行。

</details>

[实验报告](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/report.md) &nbsp;·&nbsp; [核心实现](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/src/wms/directed.py) &nbsp;·&nbsp; [逐条数据](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv) &nbsp;·&nbsp; [复核指南](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/docs/REPRODUCE.md)

### 其他作品

- [**World Model Safety**](https://github.com/kudoumoon/World-model-safety)　在二维仿真中，测试智能体何时会忘记视野外的障碍物。
- [**Latent 3D**](https://github.com/kudoumoon/3D-light-model)　从视频特征估计深度，再用不同视角的画面检验预测结果。
- [**MoneyFireworkers**](https://github.com/kudoumoon/MoneyFireworkers)　把微信支付通知转成待确认账单的 Android 记账应用。
