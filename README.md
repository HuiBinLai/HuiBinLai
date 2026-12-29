# Hi, I’m HuiBin Lai 👋

I’m a PhD student at the [Gaoling School of Artificial Intelligence](https://ai.ruc.edu.cn/GSAI_HOME/index.htm), **Renmin University of China**. I study efficient inference for **vision-language-action (VLA) models** and explore **world models for robotics** using [NVIDIA Cosmos 3](https://docs.nvidia.com/cosmos/latest/cosmos3/index.html).

![A robot arm moving a cube against a panorama of snow-covered mountains](./panorama.svg)

## Streaming robot actions in [vLLM-Omni](https://github.com/vllm-project/vllm-omni)

Our Cosmos 3 Edge setup predicts 16 actions at a time. **Can the controller get the first action while the model is still working on the other 15?**

I co-authored [five commits](https://github.com/vllm-project/vllm-omni/pull/11092/commits) across two pull requests. [Horizon-aware scheduling](https://github.com/vllm-project/vllm-omni/pull/11506) lets earlier actions finish denoising first. [Action streaming](https://github.com/vllm-project/vllm-omni/pull/11092) sends them to the controller in order as they become ready.

| Median latency | Synchronous | Streaming |
| :--- | ---: | ---: |
| First action | 558 ms | **130 ms** |
| Full call | 558 ms | 578 ms |

We [replayed one fixed input](https://github.com/zeyubao/vllm-omni/blob/c0526703700c0f0a4eef420da2da4e76c4890f7d/README.md#direct-ascend-replay) on Huawei Ascend 910B1, with 12 timed runs per mode. Both modes used the same denoising schedule and returned identical actions.

## Earlier research

- **360° panoramas.** I tested when combining panoramic views of a room improves estimates of depth and surface normals.
- **Interactive image editing.** I used Stable Diffusion and DDIM inversion to study how to move objects in photos while preserving their appearance and the background.

## Projects

- **[Baoyan Beacon · 保研灯塔](https://github.com/HuiBinLai/baoyan-beacon)** helps students compare graduate admissions deadlines and requirements across Chinese universities.
- **[RUC-FXSY · 繁星拾忆](https://github.com/HuiBinLai/RUC-FXSY)** includes two Chrome extensions for exporting browsing history and finding past pages with retrieval-augmented generation.
- **[AI Tools Guide · 2026 年全球 AI 工具全景指南](https://github.com/HuiBinLai/2026-AI)** compares AI tools by use case, capabilities, and cost.

I’m also interested in reinforcement learning, large language models, and information retrieval. Outside the lab, I ski and take photos.
