---
title: Large Language Model System Research Group (NJU-LLMSys)
date: 1002-12-01 # to control the display order
# author: test
type: landing

design:
  # Section spacing
  spacing: '1rem'

sections:
  - block: markdown
    content:
      # title: Large Language Model System Research Group
      text: |
        ## Large Language Model System Research Group (NJU-LLMSys) {#large-language-model-system-research-group}
  - block: collection
    id: members
    content:
      title: Team Members
      filters:
        folders:
          - authors
        tag: optim_prof
      count: 0
    design:
      view: people-grid
      columns: 4
  - block: markdown
    content:
      title: Introduction to Key Achievements
      text: |
        Nanjing University's Large Language Model System Research Group (NJU-LLMSys) studies systems for training and serving large language models. Its research covers distributed inference, request scheduling, KV cache and operator optimization, and training performance, device memory, and energy efficiency. The group collaborates with Peng Cheng Laboratory, Huawei Technologies Co., Ltd., and other partners. Some of its research has been deployed in industry. The following results are listed by conference date, most recent first.

        ### Representative Achievement 1: Overlapping Computation and Communication in Distributed MoE Inference {#netmoe}
        ![NetMoE system architecture](netmoe-overview.png "NetMoE system architecture (Figure 4 in the paper)")

        NetMoE overlaps expert computation and cross-device communication at fine granularity within a single decoding batch for distributed mixture-of-experts (MoE) inference. The authors implemented NetMoE in SGLang. In their DeepSeek-V3 and Qwen3 decoding experiments, end-to-end latency fell by 16%–21% relative to the sequential baseline.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/EuroSys27-Zibo-NetMoE.pdf" target="_blank" rel="noopener">NetMoE: Orchestrating Fine-Grained Overlap for Efficient Distributed MoE Inference</a> (EuroSys 2027, accepted).

        ### Representative Achievement 2: Low-Latency Speculative Decoding {#dart}
        ![DART speculative decoding pipeline](dart-overview.png "DART speculative decoding pipeline (Figure 3 in the paper)")

        DART uses the target model’s hidden states to predict token scores for multiple future positions in parallel in a single forward pass. It uses N-gram continuity constraints to prune the candidate tree and reduce drafting overhead during speculative decoding.

        Related paper:

        <a href="https://aclanthology.org/2026.emnlp-main.492/" target="_blank" rel="noopener">DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding</a> (EMNLP 2026).

        ### Representative Achievement 3: Training Memory Management for Varying Operator Sequences {#training-memory-resilience}
        ![SmartSwap system and workflow](smartswap-overview.png "SmartSwap system and workflow (Figure 2 in the paper)")

        SmartSwap monitors changes in operator sequences across iterations in eager-mode training. It uses those observations to adapt how activation tensors are swapped between host and accelerator memory, reducing device memory pressure.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/DAC26-Zibo-SmartSwap.pdf" target="_blank" rel="noopener">SmartSwap: Swap-Based Memory Optimization for LLM Training under Varying Operator Sequences</a> (DAC 2026).

        ### Representative Achievement 4: Request Rescheduling During LLM Decoding {#decode-scheduling}
        ![STAR system overview](star-overview.png "STAR system overview (Figure 5 in the paper)")

        STAR uses the model’s hidden states to estimate how many tokens each request has left to generate. It combines current and predicted workloads to reschedule requests across instances during decoding.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/HPDC26-Zhibin-STAR.pdf" target="_blank" rel="noopener">STAR: Decode-Phase Rescheduling for LLM Inference</a> (HPDC 2026).

        ### Representative Achievement 5: KV Cache Scheduling and Decoding Kernels for Shared Prefixes {#prefix-sharing}
        ![HotPrefix cache scheduling workflow](hotprefix-overview.png "HotPrefix cache scheduling workflow (Figure 1 in the paper)")

        ![CoDec decoding kernel overview](codec-overview.png "CoDec decoding kernel overview (Figure 3 in the paper)")

        HotPrefix tracks prefix access patterns, selectively retains hot KV cache entries evicted from GPU memory in host memory, and asynchronously prefetches high-priority entries back to the GPU to improve cache reuse. CoDec uses a dedicated attention kernel to combine reads of shared-prefix KV entries across decoding requests, reducing redundant memory traffic.

        Related papers:

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Yuhang-HotPrefix.pdf" target="_blank" rel="noopener">HotPrefix: Hotness-Aware KV Cache Scheduling for Efficient Prefix Sharing in LLM Inference Systems</a> (SIGMOD 2026).

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Zhibin-Codec.pdf" target="_blank" rel="noopener">CoDec: Prefix-Shared Decoding Kernel for LLMs</a> (SIGMOD 2026).

        ### Representative Achievement 6: Adaptive Fault Tolerance for Distributed Training {#training-fault-tolerance}
        ![Chameleon fault recovery workflow](chameleon-overview.png "Chameleon fault recovery workflow (Figure 1 in the paper)")

        When a failure occurs, Chameleon evaluates recovery options based on the current training state and available resources, taking into account both recovery time and training throughput after recovery.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/INFOCOM26-Yuhang-Chameleon.pdf" target="_blank" rel="noopener">Chameleon: Adaptive Fault Tolerance for Distributed Training via Real-time Policy Selection</a> (INFOCOM 2026).

        ### Representative Achievement 7: Profiling and Optimizing Training on Ascend {#hermes}
        ![Hermes training performance analysis workflow](hermes-overview.png "Hermes training performance analysis workflow (Figure 3 in the paper)")

        Hermes combines low-overhead profiling, hierarchical bottleneck analysis, and optimization recommendations to diagnose and improve training performance on Ascend chips. The paper illustrates the approach with real-world case studies involving PanGu-α, MobileNetV1-SSD, and mixture-of-experts models.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/ATC25-Yuhang-Ascend.pdf" target="_blank" rel="noopener">Accelerating Model Training on Ascend Chips: An Industrial System for Profiling, Analysis and Optimization</a> (USENIX ATC 2025).

        ### Representative Achievement 8: AI Operator Performance Modeling and Optimization for Ascend Architecture {#representative-achievement-1-ai-operator-performance-modeling-and-optimization-for-ascend-architecture}
        ![Ascend operator performance analysis workflow](ascend-operator-overview.png "Ascend operator performance analysis workflow (Figure 5 in the paper)")

        This research proposes a component-based Roofline model for analyzing and optimizing AI operator performance on the Huawei Ascend NPU architecture. As a dedicated AI accelerator, Ascend features unique compute units and memory transfer designs, but its complexity poses challenges for user-level performance optimization. The traditional Roofline model suffers from visualization complexity and inaccurate performance evaluation on Ascend.

        To address this, the study introduces the concept of component abstraction, attributing operator performance bottlenecks to component bounds or insufficient utilization. With the improved component Roofline model, researchers can identify bottleneck components and perform targeted optimizations. The study details three real operator optimization cases, including Add_ReLU, Depthwise, and AvgPool, demonstrating how the improved Roofline analysis identifies bottlenecks and guides optimization, and summarizes common operator bottlenecks and optimization strategies.

        In experiments, researchers optimized models from 11 real-world deep learning training and inference tasks, covering vision, natural language processing, recommendation systems, and large language models. Results show computation time speedups ranging from 1.08x to 2.70x, and overall speedups from 1.07x to 2.15x. In addition, 41 optimized operators have been integrated into the Ascend operator library. These achievements not only improve model performance but also provide valuable insights for future AI-specific architecture design.

        Related paper:

        Yuhang Zhou, Zhibin Wang, Guyue Liu, Shipeng Li, Xi Lin, Zibo Wang, Yongzhong Wang, Fuchun Wei, Jingyi Zhang, Zhiheng Hu, Yanlin Liu, Chunsheng Li, Ziyang Zhang, Yaoyuan Wang, Bin Zhou, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-yuhang.pdf" target="_blank">Squeezing Operator Performance Potential for the Ascend Architecture</a>, in ASPLOS 2025.


        ### Representative Achievement 9: Fine-Grained Energy Optimization during Model Training {#representative-achievement-2-fine-grained-energy-optimization-during-model-training}
        ![End-to-end energy optimization workflow](ascend-power-overview.png "End-to-end energy optimization workflow (Figure 1 in the paper)")

        The Huawei Ascend NPU used in the paper supports dynamic voltage and frequency scaling (DVFS) with about 1 ms of frequency-control latency. The paper models operator cycle counts as a convex piecewise-linear function of frequency. The performance model had a mean prediction error of 1.96% in an evaluation covering more than 5,000 operators at six frequencies. The temperature-aware power model had a mean prediction error of 4.62% across seven workloads.

        The authors combine operator classification and preprocessing with a genetic algorithm to search for DVFS strategies. In the GPT-3 training experiment, with a target of up to 2% additional iteration time, iteration time increased by 1.59% and AICore power fell by 15.27%.

        Related paper:

        Zibo Wang, Yijia Zhang, Fuchun Wei, Bingqiang Wang, Yanlin Liu, Zhiheng Hu, Jingyi Zhang, Xiaoxin Xu, Jian He, Xiaoliang Wang, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-zibo.pdf" target="_blank">Using Analytical Performance/Power Model and Fine-Grained DVFS to Enhance AI Accelerator Energy Efficiency</a>, in ASPLOS 2025.

        For more papers, see <a href="https://wzbxpy.github.io/#publications" target="_blank" rel="noopener">Zhibin Wang’s publications</a>.
---

Nanjing University's Large Language Model System Research Group (NJU-LLMSys) studies systems for training and serving large language models. Its research covers distributed inference, request scheduling, KV cache and operator optimization, and training performance, device memory, and energy efficiency.
