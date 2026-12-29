<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night-small.jpg">
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a4/lake-day-small.jpg">
    <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night-small.svg">
    <source media="(max-width: 680px)" srcset="./assets/a4/lake-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a4/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a4/lake-night.svg">
    <img src="./assets/a4/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon，雪山、橙旗、薄雾与湖面上的粼粼波光">
  </picture>
</p>

### 视野之外，智能体该记住什么？

我在 [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety) 中测试智能体转身背对栏杆后，能否靠空间记忆安全地后退一步。 &nbsp; [English](./README.md)

<p>
  <picture>
    <source media="(max-width: 604px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-zh-night-small.png">
    <source media="(max-width: 604px) and (prefers-reduced-motion: reduce)" srcset="./assets/a4/field-zh-day-small.png">
    <source media="(max-width: 604px) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-zh-night-small.svg">
    <source media="(max-width: 604px)" srcset="./assets/a4/field-zh-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-zh-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a4/field-zh-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a4/field-zh-night.svg">
    <img src="./assets/a4/field-zh-day.svg" width="100%" alt="仿真 215102。转身后，V3 和参考方法都预测还有 6.30 毫米间隙。若沿虚线后退，身体将与栏杆重叠 6.63 毫米。候选路径未执行。">
  </picture>
</p>

**两种方法的 384 次判断完全一致，也漏掉了相同的 8 条危险路径。**

在这组仿真中，LECS V3 和不限制表面采样点数量的参考方法都放行了 72 条危险路径中的 8 条。图中的智能体没有执行这一步。即使移除身后的栏杆，最后六帧画面也完全相同。

<details>
<summary>对照两个案例，看看采样点的选择如何影响判断</summary>

[![两条栏杆附近的候选路径。215112 正确拦截，215102 漏判。](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · 拦截**　按水平距离选点的基线方法估计还有 13.94 毫米的空隙。V3 保留了栏杆上的另一个点，估计会重叠 5.20 毫米，实际重叠量为 6.58 毫米。
- **215102 · 漏判**　V3 和参考方法都预测还有 6.30 毫米的间隙。若沿虚线后退，身体会与栏杆下沿重叠 6.63 毫米。取消采样点数量上限也未能发现这次风险。

动画根据 14 个相机位置与水平朝向慢放。雪山、机器人和视野范围为示意，部分障碍物以剖面呈现。间隙由实验的三维几何计算，所有候选动作均未执行。

</details>

[实验报告](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/report.md) &nbsp;·&nbsp; [核心实现](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/src/wms/directed.py) &nbsp;·&nbsp; [逐条数据](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv) &nbsp;·&nbsp; [复核指南](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/docs/REPRODUCE.md)

**其他作品** &nbsp; [二维空间记忆](https://github.com/kudoumoon/World-model-safety) &nbsp;·&nbsp; [视频深度估计](https://github.com/kudoumoon/3D-light-model) &nbsp;·&nbsp; [安卓记账](https://github.com/kudoumoon/MoneyFireworkers)

<p align="center"><em>视野之外，依然影响着我们的每一步。</em></p>
