<div align='center'>
    <img src="./logo.png" alt="Hello-TokenFactory" width="100%">
    <h1>hello-tokenfactory</h1>
</div>

## 🚀 项目介绍

算力不是稀缺品，能用的 token 才是。数据不能出内网正把越来越多的推理负载赶回企业自己的机房。把模型跑起来已经不是门槛：vLLM 一条命令就能拉起服务。真正卡住人的是下一步——让 token 又快又稳地流出来，如何去优化模型推理，尽可能的压榨显卡的能力。

本项目由Datawhale 联合 GPUStack 社区，聚焦模型推理，开推理原理的神秘面纱——慢在哪、显存花在哪、每种优化到底在解什么瓶颈；再落到 GPUStack 上动手实操，走到一条真正调得动、守得住 SLO 的 token 产线。

课程分为三个部分：

- **第一部分 · 理论篇**：讲清模型推理的理论基础——模型推理的演化史、推理引擎原理与生态、模型推理的评估指标、vLLM / SGLang 引擎的基本原理、KV Cache 复用、量化、调度、并行、内核优化、投机解码、受限解码、PD 分离等。
- **第二部分 · 实战篇**：利用 GPUStack 平台，把理论篇的相关能力逐项落地——从模型部署、引擎编排到压测与交付。

## 📌项目受众

无论你是刚接触推理部署、第一次给自己的卡搭服务，还是已经跑着 vLLM / SGLang、想把算力变成稳定产能的架构师，都能在本书找到对应的内容。

## 📖 课程结构

开始之前可以先读 [前言](./docs/前言.md)：本书讲什么、一条贯穿全程的故事线、按需阅读路径与环境清单。

### 第一部分 · 理论篇

| 章节 | 关键内容 | 状态 |
| --- | --- | --- |
| [第 0 章 为什么需要 token 工厂](./docs/ch00-为什么需要token工厂.md) | 模型推理演化史、三代引擎、瓶颈转移、token 自由的定义 | ✅ |
| [第 1 章 算力 ≠ token](./docs/ch01-算力不等于token.md) | 模型推理评估指标（TTFT/TPOT/Goodput）、Prefill vs Decode、显存账本 | 🚧 |
| [第 2 章 token 工厂全景](./docs/ch02-token工厂全景.md) | 工厂剖面图（五层）、各层职责与代表技术、vLLM/SGLang/GPUStack 生态位 | 🚧 |
| [第 3 章 推理引擎与生态](./docs/ch03-推理引擎与生态.md) | 引擎四大件、按切入口分类的生态全景、vLLM 与 SGLang 的定位差异、出厂规格怎么看 | 🚧 |
| [第 4 章 KV Cache 与注意力](./docs/ch04-KV缓存与注意力.md) | KV 显存公式、MHA→MLA、PagedAttention vs RadixAttention、KV Cache 复用与前缀缓存 | 🚧 |
| [第 5 章 量化与压缩推理](./docs/ch05-量化与压缩推理.md) | 权重量化（RTN/GPTQ/AWQ/SmoothQuant）、激活量化与 W8A8/W4A8、KV 量化、精度与吞吐的评估方法 | ✅ |
| [第 6 章 调度与批处理](./docs/ch06-调度与批处理.md) | 连续批处理、Chunked Prefill、vLLM V1 架构、缓存感知路由 | 🚧 |
| [第 7 章 并行策略全景](./docs/ch07-并行策略全景.md) | DP/TP/PP/SP、MoE 与 EP、并行决策表 | 🚧 |
| [第 8 章 内核与执行优化](./docs/ch08-内核与执行优化.md) | FlashAttention 与在线 softmax、内核融合、attention backend、CUDA Graph、torch.compile | ✅ |
| [第 9 章 投机解码](./docs/ch09-投机解码.md) | Draft-Verify、六种方案选型、接受率、双引擎配置 | 🚧 |
| [第 10 章 结构化输出与受限解码](./docs/ch10-结构化输出与受限解码.md) | 文法/状态机与 logits mask、压缩 FSM、jump-forward、保证与边界 | ✅ |
| [第 11 章 PD 分离与集群部署](./docs/ch11-PD分离与集群部署.md) | PD 分离架构、KV 传输、成本账、不该做的门槛 | 🚧 |
| [第 12 章 双引擎选型](./docs/ch12-双引擎选型.md) | vLLM vs SGLang、横向对比、国产化适配、选型决策树 | 🚧 |

### 第二部分 · 实战篇

| 章节 | 关键内容 | 状态 |
| --- | --- | --- |
| [第 13 章 vLLM 快速上手与单机多卡部署](./docs/ch13-vLLM快速上手与多卡部署.md) | 安装三选一、离线/API、启动参数、单机多卡 TP/PP | 🚧 |
| [第 14 章 vLLM 核心能力](./docs/ch14-vLLM核心能力.md) | 多卡多机、量化、结构化输出、LoRA、多模态、Embedding | 🚧 |
| [第 15 章 vLLM 性能调优](./docs/ch15-vLLM性能调优.md) | 调优基线、显存/并发、`max-num-batched-tokens`、敏感度排序 | 🚧 |
| [第 16 章 SGLang 快速上手与低延迟实战](./docs/ch16-SGLang快速上手.md) | 三种使用方式、前端 DSL、参数对照、命中率实战 | 🚧 |
| [第 17 章 SGLang 核心能力](./docs/ch17-SGLang核心能力.md) | RadixAttention 实战、压缩 FSM、MoE 部署、Router、RL rollout | 🚧 |
| 第 18 章 GPUStack 全景：不只是车间 | GPUStack 是什么、项目定位与社区生态、能力地图（产线/车间/质检/交付四层覆盖）、Server-Worker 架构、安装（Docker & Kubernetes）、部署第一个模型 | 🚧 |
| 第 19 章 车间层（上）：集群与资源管理 | 多集群管理（本地机房/Kubernetes/云厂商）、Worker 接入与调度、GPU 分配策略、异构与国产化卡适配 | 🚧 |
| 第 20 章 车间层（下）：模型部署与引擎编排（兼产线接管） | 模型目录与 Day 0 新模型支持、vLLM/SGLang 自动配置、自定义引擎接入、自动 PD 分离编排、共享 KV Cache 池（LMCache/Mooncake/XSKY MeshFusion）、部署配置 YAML 导入导出与版本回滚 | 🚧 |
| 第 21 章 质检层：压测、可观测与 SLO | 监控体系（Prometheus/Grafana）、token 计量与请求指标、压测方法与基线复测、故障自愈与负载均衡、守 SLO 的完整闭环 | 🚧 |
| 第 22 章 交付层与收官：把 token 服务交出去 | AI Gateway 对外服务、认证与访问控制、多租户与成本核算、GPU Instance（SSH/Jupyter）按需交付、结课综合实战：一座完整的 token 工厂 | 🚧 |

**社区共建方式**

- 欢迎提交 Pull Request 新增或补充方案，也欢迎提 Issue 认领想写的「显卡 × 模型」组合。
- 每篇方案尽量给出：环境（显卡/驱动/CUDA/引擎版本）、模型、完整启动命令、压测方法与结果（吞吐、TTFT/TPOT/P99）、适用边界与代价。
- 调优篇内容持续更新，方案以实测为准；没有在这个组合上压过测，就不写「最优」。

## 参与贡献

- 如果你发现了一些问题，可以提Issue进行反馈，如果提完没有人回复你可以联系[保姆团队](https://github.com/datawhalechina/DOPMC/blob/main/OP.md)的同学进行反馈跟进~
- 如果你想参与贡献本项目，可以提Pull Request，如果提完没有人回复你可以联系[保姆团队](https://github.com/datawhalechina/DOPMC/blob/main/OP.md)的同学进行反馈跟进~
- 调优篇长期征集不同显卡、不同模型的推理优化方案，欢迎通过 Pull Request 分享你的实测配置与压测数据~
- 如果你对 Datawhale 很感兴趣并想要发起一个新的项目，请按照[Datawhale开源项目指南](https://github.com/datawhalechina/DOPMC/blob/main/GUIDE.md)进行操作即可~

## 关注我们

<div align=center>
<p>扫描下方二维码关注公众号：Datawhale</p>
<img src="https://raw.githubusercontent.com/datawhalechina/pumpkin-book/master/res/qrcode.jpeg" width = "180" height = "180">
</div>

## LICENSE

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-lightgrey" /></a><br />本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。

*注：默认使用CC 4.0协议，也可根据自身项目情况选用其他协议*
