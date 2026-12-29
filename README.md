# Hi, I’m HuiBin Lai 👋

I’m a student at the **Gaoling School of Artificial Intelligence, Renmin University of China**. My interests include reinforcement learning, large language models, and information retrieval.

## Open source contributions

### [vLLM-Omni](https://github.com/vllm-project/vllm-omni) · Cosmos3-Edge

I co-authored [five commits](https://github.com/vllm-project/vllm-omni/pull/11092/commits) across two pull requests aimed at helping robots act sooner.

- **[Action streaming · #11092](https://github.com/vllm-project/vllm-omni/pull/11092)** delivers each action in order as soon as it’s ready, without waiting for the full sequence.
- **[Horizon-aware scheduling · #11506](https://github.com/vllm-project/vllm-omni/pull/11506)** gives each action its own denoising schedule so near-term actions can finish earlier while the model still predicts all 16 actions.

In a model replay on **Huawei Ascend 910B1**, we compared synchronous and streaming execution using the same horizon-aware schedule. Streaming cut median time to the first action from **558 ms to 130 ms**. Median time for the full call rose from 558 ms to 578 ms.

## Selected projects

- **[RUC-FXSY · 繁星拾忆](https://github.com/HuiBinLai/RUC-FXSY)** — A Chrome extension that uses retrieval-augmented generation to search previously visited pages.
- **[Baoyan Beacon · 保研灯塔](https://github.com/HuiBinLai/baoyan-beacon)** — A searchable collection of university notices and student guides to graduate admission by recommendation in China.

Outside of AI, I enjoy skiing and photography. I’m always happy to talk about research or collaborate on a project.

[2022201397@ruc.edu.cn](mailto:2022201397@ruc.edu.cn) · he/him
