<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lake-night.svg">
    <img src="./assets/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon，雪山下的橙旗、远岸的薄雾与湖面上的粼粼波光">
  </picture>
</p>

### 智能体该如何记住已经离开视野的世界？

我是新疆大学计算机科学与技术专业的本科生，研究**视频世界模型中的空间记忆**。&nbsp; [English](./README.md)

你身后是一堵墙，还是一扇敞开的门？我在 [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety) 中研究智能体需要记住哪些细节，才能安全地后退一步。

**384 次判断完全一致，为什么仍然漏掉了 8 条危险路径？**

在受控仿真中，我将 LECS V3 与不限制表面采样点数量的参考方法逐条对比。两者都放行了 **72 条危险路径中的 8 条**，这 8 条路径都会穿过栏杆。实验只评估候选动作，未实际执行。

<details>
<summary>对照两组栏杆案例，看几毫米如何影响判断</summary>

[![两条靠近栏杆的候选路径。V3 在案例 215112 中识别出重叠，在案例 215102 中漏判。](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · 正确拦截**　基线方法估计还剩 13.94 毫米的空隙。V3 在栏杆上保留了另一个采样点，判断身体会与栏杆重叠 5.20 毫米。实际重叠量为 6.58 毫米。
- **215102 · 漏判**　V3 和参考方法都估计还剩 6.30 毫米的空隙。按场景几何计算，身体会与栏杆重叠 6.63 毫米。

与参考方法对照，能看出压缩记忆是否改变了判断。要验证这一步是否安全，还得核对场景的真实几何数据。

</details>

[实验报告](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/outputs/E2_15_directed/run_20261216_175600_247659/report.md) &nbsp;·&nbsp; [核心实现](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/src/wms/directed.py) &nbsp;·&nbsp; [逐条数据](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv) &nbsp;·&nbsp; [复核指南](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/docs/REPRODUCE.md)

### 其他作品

- [**World Model Safety**](https://github.com/kudoumoon/World-model-safety)　在二维仿真中，测试智能体何时会忘记视野外的障碍物。
- [**Latent 3D**](https://github.com/kudoumoon/3D-light-model)　从视频特征估计深度，再用不同视角的画面检验预测结果。
- [**MoneyFireworkers**](https://github.com/kudoumoon/MoneyFireworkers)　把微信支付通知转成待确认账单的 Android 记账应用。
