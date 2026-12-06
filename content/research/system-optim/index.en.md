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

        NetMoE overlaps expert computation and cross-device communication at fine granularity within a single decoding batch for distributed mixture-of-experts (MoE) inference. In DeepSeek-V3 and Qwen3 decoding experiments, its SGLang integration reduced end-to-end latency by 16%–21% relative to sequential execution.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/EuroSys27-Zibo-NetMoE.pdf" target="_blank" rel="noopener">NetMoE: Orchestrating Fine-Grained Overlap for Efficient Distributed MoE Inference</a> (EuroSys 2027, accepted).

        ### Representative Achievement 2: Low-Latency Speculative Decoding {#dart}

        DART predicts draft tokens for multiple future positions in a single forward pass. It prunes candidate trees using token sequence continuity to reduce the time spent generating drafts during speculative decoding.

        Related paper:

        <a href="https://aclanthology.org/2026.emnlp-main.492/" target="_blank" rel="noopener">DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding</a> (EMNLP 2026).

        ### Representative Achievement 3: Training Memory Management for Varying Operator Sequences {#training-memory-resilience}

        SmartSwap monitors changes in the training operator sequence online and adapts when data is moved between the host and accelerator to reduce device memory pressure.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/DAC26-Zibo-SmartSwap.pdf" target="_blank" rel="noopener">SmartSwap: Swap-Based Memory Optimization for LLM Training under Varying Operator Sequences</a> (DAC 2026).

        ### Representative Achievement 4: Request Rescheduling During LLM Decoding {#decode-scheduling}

        STAR uses model hidden states to estimate how many tokens each request has left to generate. It reschedules requests during decoding to balance load across serving instances.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/HPDC26-Zhibin-STAR.pdf" target="_blank" rel="noopener">STAR: Decode-Phase Rescheduling for LLM Inference</a> (HPDC 2026).

        ### Representative Achievement 5: KV Cache Scheduling and Decoding Kernels for Shared Prefixes {#prefix-sharing}

        HotPrefix tracks how often prefixes are accessed and uses that information to place and prefetch KV cache entries between GPU and CPU memory, reducing redundant computation and GPU memory use. CoDec uses a dedicated attention kernel to combine reads of shared-prefix KV entries across decoding requests, reducing device memory traffic.

        Related papers:

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Yuhang-HotPrefix.pdf" target="_blank" rel="noopener">HotPrefix: Hotness-Aware KV Cache Scheduling for Efficient Prefix Sharing in LLM Inference Systems</a> (SIGMOD 2026).

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Zhibin-Codec.pdf" target="_blank" rel="noopener">CoDec: Prefix-Shared Decoding Kernel for LLMs</a> (SIGMOD 2026).

        ### Representative Achievement 6: Adaptive Fault Tolerance for Distributed Training {#training-fault-tolerance}

        Chameleon evaluates recovery options based on the current training state when a failure occurs, reducing performance losses during and after recovery.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/INFOCOM26-Yuhang-Chameleon.pdf" target="_blank" rel="noopener">Chameleon: Adaptive Fault Tolerance for Distributed Training via Real-time Policy Selection</a> (INFOCOM 2026).

        ### Representative Achievement 7: Profiling and Optimizing Training on Ascend {#hermes}

        Hermes combines low-overhead profiling, hierarchical bottleneck analysis, and optimization recommendations to diagnose training performance on Ascend chips. The paper reports deployments for PanGu-α, MobileNetV1, and mixture-of-experts models.

        Related paper:

        <a href="https://wzbxpy.github.io/paper/ATC25-Yuhang-Ascend.pdf" target="_blank" rel="noopener">Accelerating Model Training on Ascend Chips: An Industrial System for Profiling, Analysis and Optimization</a> (USENIX ATC 2025).

        ### Representative Achievement 8: AI Operator Performance Modeling and Optimization for Ascend Architecture {#representative-achievement-1-ai-operator-performance-modeling-and-optimization-for-ascend-architecture}
        ![Operator](operator.png)

        This research proposes a component-based Roofline model for analyzing and optimizing AI operator performance on the Huawei Ascend NPU architecture. As a dedicated AI accelerator, Ascend features unique compute units and memory transfer designs, but its complexity poses challenges for user-level performance optimization. The traditional Roofline model suffers from visualization complexity and inaccurate performance evaluation on Ascend.

        To address this, the study introduces the concept of component abstraction, attributing operator performance bottlenecks to component bounds or insufficient utilization. With the improved component Roofline model, researchers can identify bottleneck components and perform targeted optimizations. The study details three real operator optimization cases, including Add_ReLU, Depthwise, and AvgPool, demonstrating how the improved Roofline analysis identifies bottlenecks and guides optimization, and summarizes common operator bottlenecks and optimization strategies.

        In experiments, researchers optimized models from 11 real-world deep learning training and inference tasks, covering vision, natural language processing, recommendation systems, and large language models. Results show computation time speedups ranging from 1.08x to 2.70x, and overall speedups from 1.07x to 2.15x. In addition, 41 optimized operators have been integrated into the Ascend operator library. These achievements not only improve model performance but also provide valuable insights for future AI-specific architecture design.

        Related paper:

        Yuhang Zhou, Zhibin Wang, Guyue Liu, Shipeng Li, Xi Lin, Zibo Wang, Yongzhong Wang, Fuchun Wei, Jingyi Zhang, Zhiheng Hu, Yanlin Liu, Chunsheng Li, Ziyang Zhang, Yaoyuan Wang, Bin Zhou, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-yuhang.pdf" target="_blank">Squeezing Operator Performance Potential for the Ascend Architecture</a>, in ASPLOS 2025.


        ### Representative Achievement 9: Fine-Grained Energy Optimization during Model Training {#representative-achievement-2-fine-grained-energy-optimization-during-model-training}
        ![Power](power.png)

        As the number of cards used for large model training increases, energy consumption becomes a growing concern, making energy optimization during model training an important topic. This research leverages the millisecond-level dynamic frequency scaling (DVFS) capability provided by Huawei Ascend NPU to perform fine-grained energy optimization during model training. While millisecond-level DVFS operators offer more opportunities for energy optimization, they also introduce an explosive search space for DVFS strategies, posing challenges for energy optimization.

        To address this challenge and achieve significant energy savings with minimal performance loss, we optimized the end-to-end process of energy tuning. Specifically, we found that the number of cycles consumed by an operator and the AICore frequency exhibit a piecewise linear relationship, with the slope increasing as frequency increases. That is, the relationship between operator cycles and AICore frequency is a convex function. Based on this, we built an accurate operator performance model, which achieves an average prediction error of only 1.96% on over 30,000 data points. Furthermore, hardware power consumption consists of dynamic and static power, with static power determined by subthreshold leakage and gate oxide currents, and subthreshold leakage being linearly related to temperature. Our work incorporates temperature-related terms in power modeling, improving accuracy, with an average prediction error of only 4.62% on multiple common workloads. Finally, when generating DVFS strategies, we effectively reduced the search space and accelerated strategy optimization through operator classification, preprocessing, and genetic algorithm-based search. With a 2% performance loss target, we achieved an average performance loss of only 1.59% while reducing AICore energy consumption by 15.27%.

        Related paper:

        Zibo Wang, Yijia Zhang, Fuchun Wei, Bingqiang Wang, Yanlin Liu, Zhiheng Hu, Jingyi Zhang, Xiaoxin Xu, Jian He, Xiaoliang Wang, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-zibo.pdf" target="_blank">Using Analytical Performance/Power Model and Fine-Grained DVFS to Enhance AI Accelerator Energy Efficiency</a>, in ASPLOS 2025.

        For more papers, see <a href="https://wzbxpy.github.io/#publications" target="_blank" rel="noopener">Zhibin Wang’s publications</a>.
---

Nanjing University's Large Language Model System Research Group (NJU-LLMSys) studies systems for training and serving large language models. Its research covers distributed inference, request scheduling, KV cache and operator optimization, and training performance, device memory, and energy efficiency.
