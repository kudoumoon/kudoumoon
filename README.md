<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night-small.jpg">
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a3/lake-day-small.jpg">
    <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night-small.svg">
    <source media="(max-width: 680px)" srcset="./assets/a3/lake-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a3/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a3/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a3/lake-night.svg">
    <img src="./assets/a3/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon — an orange flag above a mountain lake, with mist along the shore and light on the water">
  </picture>
</p>

### What should an agent remember about a world it can no longer see?

I study **spatial memory in video world models** as a computer science undergraduate at Xinjiang University. &nbsp; [中文](./README.zh-CN.md)

Is there a wall behind you or an open doorway? In [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety), I test what an agent must remember to step back safely.

**How did two methods agree on all 384 decisions and still miss 8 unsafe paths?**

In simulation, LECS V3 and a reference with no cap on stored surface points both approved **8 of 72 unsafe paths**. Compression preserved every decision in this test. Checking the scene geometry revealed which decisions were unsafe.

<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a3/probe-en-small.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a3/probe-en.png">
    <source media="(max-width: 680px)" srcset="./assets/a3/probe-en-small.svg">
    <img src="./assets/a3/probe-en.svg" width="100%" alt="Simulation 215102. After the camera turns, V3 and the reference predict 6.30 mm of clearance. The proposed path would overlap the rail by 6.63 mm. It was never executed.">
  </picture>
</p>

**Case 215102** · The last six frames are identical with or without the rail. Both methods predicted 6.30 mm of clearance. The proposed path would have overlapped the rail by 6.63 mm.

<details>
<summary>Compare the two railing cases</summary>

[![Two proposed paths near a railing. V3 detects the overlap in case 215112 and misses it in case 215102.](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · Detected.** The XY baseline estimated 13.94 mm of clearance. By keeping a different point on the rail, V3 detected a 5.20 mm overlap. The actual overlap was 6.58 mm.
- **215102 · Missed.** V3 and its reference both overestimated clearance. Removing the cap on stored surface points did not catch this path.

The animation slows down the recorded camera positions and headings. The view cone is schematic. Signed clearance uses 3D geometry. None of the proposed moves were executed.

</details>

[Research note](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/main/README.en.md#what-does-memory-compression-lose) &nbsp;·&nbsp; [Code](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/src/wms/directed.py) &nbsp;·&nbsp; [Per-query data](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv)

### Other work

- [**World Model Safety**](https://github.com/kudoumoon/World-model-safety) — A 2D testbed for investigating when agents forget hidden obstacles.
- [**Latent 3D**](https://github.com/kudoumoon/3D-light-model) — Depth estimation from video features, tested across camera views.
- [**MoneyFireworkers**](https://github.com/kudoumoon/MoneyFireworkers) — An Android app that turns WeChat payment alerts into draft expenses.
