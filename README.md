<p>
  <picture>
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night-small.jpg">
    <source media="(max-width: 680px) and (prefers-reduced-motion: reduce)" srcset="./assets/a4/lake-day-small.jpg">
    <source media="(max-width: 680px) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night-small.svg">
    <source media="(max-width: 680px)" srcset="./assets/a4/lake-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/lake-night.jpg">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a4/lake-day.jpg">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a4/lake-night.svg">
    <img src="./assets/a4/lake-day.svg" width="100%" alt="Yuetao He · kudoumoon — an orange flag above a mountain lake, with mist along the shore and light on the water">
  </picture>
</p>

### What should an agent remember about a world it can no longer see?

In [**LECS**](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety), I test whether an agent can safely step back after it turns away from a railing. &nbsp; [中文](./README.zh-CN.md)

<p>
  <picture>
    <source media="(max-width: 604px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night-small.png">
    <source media="(max-width: 604px) and (prefers-reduced-motion: reduce)" srcset="./assets/a4/field-en-day-small.png">
    <source media="(max-width: 604px) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night-small.svg">
    <source media="(max-width: 604px)" srcset="./assets/a4/field-en-day-small.svg">
    <source media="(min-width: 768px) and (max-width: 940px) and (prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night-small.png">
    <source media="(min-width: 768px) and (max-width: 940px) and (prefers-reduced-motion: reduce)" srcset="./assets/a4/field-en-day-small.png">
    <source media="(min-width: 768px) and (max-width: 940px) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night-small.svg">
    <source media="(min-width: 768px) and (max-width: 940px)" srcset="./assets/a4/field-en-day-small.svg">
    <source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="./assets/a4/field-en-day.png">
    <source media="(prefers-color-scheme: dark)" srcset="./assets/a4/field-en-night.svg">
    <img src="./assets/a4/field-en-day.svg" width="100%" alt="Simulation 215102. After the turn, V3 and the reference predict 6.30 mm of clearance. The proposed step would overlap the rail by 6.63 mm. It was never executed.">
  </picture>
</p>

**Two methods agreed on all 384 decisions. Both missed the same 8 unsafe paths.**

In simulation, LECS V3 and a reference with no cap on stored surface points approved **8 of 72 unsafe paths**. In the case above, the last six frames look identical with or without the rail. The proposed step was never executed.

<details>
<summary>Compare two railing cases, one detected and one missed</summary>

[![Two proposed paths near a railing. V3 detects the overlap in case 215112 and misses it in case 215102.](./assets/rail-cases.png)](./assets/rail-cases.png)

- **215112 · Detected.** The XY baseline estimated 13.94 mm of clearance. By keeping a different point on the rail, V3 detected a 5.20 mm overlap. The actual overlap was 6.58 mm.
- **215102 · Missed.** V3 and its reference both predicted 6.30 mm of clearance. The proposed step would have overlapped the bottom of the rail by 6.63 mm. Removing the cap on stored points did not catch this risk.

The illustration slows down 14 recorded camera positions and headings. The rover, mountains and field of view are schematic. Some obstacles are shown in section. Clearance comes from the 3D simulation. No proposed moves were executed.

</details>

[Research note](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/main/README.en.md#what-does-memory-compression-lose) &nbsp;·&nbsp; [Code](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/src/wms/directed.py) &nbsp;·&nbsp; [Per-query data](https://github.com/kudoumoon/Latent-Explicit-Collaborative-Safety/blob/9191bb76e8de23edfe53d642f826eecff0d99cec/outputs/E2_15_directed/run_20261216_175600_247659/results.csv)

**Other work** &nbsp; [World Model Safety](https://github.com/kudoumoon/World-model-safety) &nbsp;·&nbsp; [Latent 3D](https://github.com/kudoumoon/3D-light-model) &nbsp;·&nbsp; [MoneyFireworkers](https://github.com/kudoumoon/MoneyFireworkers)

<p align="center"><em>What we cannot see still shapes how we move.</em></p>
