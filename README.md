<p>
  <picture>
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/lake-night.svg">
    <img src="./assets/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon — an orange flag above a mountain lake, with mist along the far shore and light shimmering on the water">
  </picture>
</p>

### What should an agent remember about a world it can no longer see?

I study **spatial memory in video world models** as a computer science undergraduate at Xinjiang University. &nbsp; [中文](./README.zh-CN.md)

Is there a wall behind you or an open doorway? In [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/main/README.en.md), I test what an agent must remember to step back safely.

**How did two methods agree on all 384 decisions and still miss 8 unsafe paths?**

In simulation, LECS V3 and a reference with no cap on stored surface points both approved **8 of 72 unsafe paths**. All eight would have crossed a railing. None of the proposed moves were executed.

<details>
<summary>Compare two paths near a railing</summary>

[![Two proposed paths near a railing. V3 detects the overlap in case 215112 and misses it in case 215102.](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · Detected.** A baseline estimated 13.94 mm of room. By keeping a different point on the railing, V3 detected a 5.20 mm overlap. The actual overlap was 6.58 mm.
- **215102 · Missed.** Both V3 and the reference estimated 6.30 mm of room. The agent’s body would have overlapped the railing by 6.63 mm.

The reference can tell me whether compression changed a decision. To check whether the decision was safe, I also need the geometry of the scene.

</details>

[Research note](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/main/README.en.md#what-does-memory-compression-lose) &nbsp;·&nbsp; [Code](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/5fe5727a5ec9d6fca51037f466a49ce3271c4a52/src/wms/directed.py) &nbsp;·&nbsp; [Per-query data](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv)

### Other work

- [**World Model Safety**](https://github.com/kudoumoon/World-model-safety) — A 2D testbed for investigating when agents forget hidden obstacles.
- [**Latent 3D**](https://github.com/kudoumoon/3D-light-model) — Depth estimation from video features, tested across camera views.
- [**MoneyFireworkers**](https://github.com/kudoumoon/MoneyFireworkers) — An Android app that turns WeChat payment alerts into draft expenses.
