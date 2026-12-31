<a href="https://www.sheshlabs.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SheshLabs/.github/main/field-dark.webp">
    <img width="100%" src="https://raw.githubusercontent.com/SheshLabs/.github/main/field-light.webp" alt="Shesh Labs — What can an AI system safely forget?">
  </picture>
</a>

**Shesh Labs** is an independent AI research lab in India led by [Ananya Bhadauriya](https://github.com/armsbh). We study how to build more capable AI systems on hardware more people can afford. Our [research roadmap](https://www.sheshlabs.com/research#roadmap) explores alternatives to the Transformer.

## 1.01x · When should a coding agent rerun a check?

An agent adds a failing test. The test file has changed, but the package it tests is untouched. [1.01x](https://www.sheshlabs.com/1-01x) checks which inputs changed before deciding whether to call a tool again.

We compared 1.01x with rerunning every check on 16 Python bugs. Across 48 runs per approach, 1.01x cut `mypy` launches from **171 to 123**. Both approaches ran `pytest` 171 times and solved the same 40 cases.

That saved **9.09% of CPU time per correct fix**. When the failing test was already in place, the saving disappeared.

[Replay a repair](https://www.sheshlabs.com/repository-checks#trace) · [Read the study](https://www.sheshlabs.com/repository-checks) · [Code and data (ZIP)](https://www.sheshlabs.com/agent-reuse-v2.zip)

## More experiments

<a href="https://www.sheshlabs.com/trained-models#trained-chart"><img align="right" width="96" src="https://raw.githubusercontent.com/SheshLabs/.github/main/memory.svg" alt="Explore recall by position"></a>

**[Can a model remember a correction?](https://www.sheshlabs.com/trained-models#trained-chart)**<br>
A small model kept all 1,024 entries. Moving a correction from the end to the middle dropped accuracy from **100% to 11.2%**. During training, it had only seen corrections near the end.<br>
[Weights, code and data (ZIP)](https://www.sheshlabs.com/trained-readers-v1.zip)

<br clear="right">

<a href="https://www.sheshlabs.com/name-order#order-chart"><img align="right" width="96" src="https://raw.githubusercontent.com/SheshLabs/.github/main/order.svg" alt="Compare name order across five languages"></a>

**[Mira has 7 pens. Rani has 13. Who has more?](https://www.sheshlabs.com/name-order#order-chart)**<br>
We trained a small Transformer on questions that always named Mira first. Across five languages, it scored **94.65%** in that order and **6.49%** when Rani came first.<br>
[Code and data (ZIP)](https://www.sheshlabs.com/name-order-v1.zip)

## SheshBox

[SheshBox](https://box.sheshlabs.com/) brings 250 file tools into the browser. Try the sample PDF, reverse its pages and pass the result straight to the annotation tool. Processing happens on your device. The repository explains what the browser stores and includes four offline export checks.

[Source code](https://github.com/SheshLabs/SheshBox) · [Tool directory](https://github.com/SheshLabs/SheshBox/blob/main/docs/tools.md) · [Privacy and storage](https://github.com/SheshLabs/SheshBox#what-stays-on-your-device)

---

[Publications](https://www.sheshlabs.com/publications) · [Research journal](https://www.sheshlabs.com/journal) · [Context &amp; Evidence Lab](https://www.sheshlabs.com/1-01x#demo) · [hello@sheshlabs.com](mailto:hello@sheshlabs.com)
