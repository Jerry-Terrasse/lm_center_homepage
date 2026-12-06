---
title: 大模型训推系统优化研究小组（NJU-LLMSys）
date: 1002-12-01 # to control the display order
# author: test
type: landing

design:
  # Section spacing
  spacing: '1rem'

sections:
  - block: markdown
    content:
      # title: 大模型训推系统优化研究小组
      text: |
        ## 大模型训推系统优化研究小组（NJU-LLMSys） {#大模型训推系统优化研究小组}
  - block: collection
    id: members
    content:
      title: 团队成员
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
      title: 重要成果简介
      text: |
        南京大学大模型训推系统优化研究小组（NJU-LLMSys）研究大语言模型的训练与推理系统，重点关注分布式推理、请求调度、KV 缓存与算子优化，以及训练性能、显存和能耗。团队与鹏城实验室、华为技术有限公司等单位开展合作，部分成果已在产业场景落地。以下代表性成果按会议时间由近及远排列。

        ### 代表性成果1：分布式 MoE 推理的计算与通信重叠 {#netmoe}
        ![NetMoE 系统架构](netmoe-overview.png "NetMoE 系统架构（论文图 4）")

        NetMoE 面向混合专家模型（MoE）的分布式推理，在单个解码批次内让专家计算与跨设备通信细粒度重叠。论文在 SGLang 中实现了该方法。在 DeepSeek-V3 和 Qwen3 的解码实验中，端到端延迟较串行执行基线降低了 16%–21%。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/EuroSys27-Zibo-NetMoE.pdf" target="_blank" rel="noopener">NetMoE: Orchestrating Fine-Grained Overlap for Efficient Distributed MoE Inference</a>（EuroSys 2027，已录用）。

        ### 代表性成果2：低延迟推测解码 {#dart}
        ![DART 推测解码流程](dart-overview.png "DART 推测解码流程（论文图 3）")

        DART 利用目标模型的隐藏状态，在一次前向计算中并行预测多个后续位置的词元分数。它用 N-gram 连续性约束对候选树剪枝，降低推测解码中生成草稿的开销。

        相关论文：

        <a href="https://aclanthology.org/2026.emnlp-main.492/" target="_blank" rel="noopener">DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding</a>（EMNLP 2026）。

        ### 代表性成果3：动态算子序列下的训练显存管理 {#training-memory-resilience}
        ![SmartSwap 系统和工作流](smartswap-overview.png "SmartSwap 系统和工作流（论文图 2）")

        SmartSwap 面向逐算子执行的 Eager 模式训练，在线监测不同迭代间的算子序列变化，并据此调整激活张量在主机内存与加速器显存之间的换入换出策略，缓解显存压力。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/DAC26-Zibo-SmartSwap.pdf" target="_blank" rel="noopener">SmartSwap: Swap-Based Memory Optimization for LLM Training under Varying Operator Sequences</a>（DAC 2026）。

        ### 代表性成果4：大模型解码阶段的请求重调度 {#decode-scheduling}
        ![STAR 系统总览](star-overview.png "STAR 系统总览（论文图 5）")

        STAR 利用大模型的隐藏状态预测每个请求的剩余生成长度，并结合当前和预测负载，在解码过程中跨实例重新调度请求。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/HPDC26-Zhibin-STAR.pdf" target="_blank" rel="noopener">STAR: Decode-Phase Rescheduling for LLM Inference</a>（HPDC 2026）。

        ### 代表性成果5：共享前缀的 KV 缓存调度与解码算子 {#prefix-sharing}
        ![HotPrefix 缓存调度流程](hotprefix-overview.png "HotPrefix 缓存调度流程（论文图 1）")

        ![CoDec 解码算子总览](codec-overview.png "CoDec 解码算子总览（论文图 3）")

        HotPrefix 跟踪前缀访问热度，将从 GPU 显存淘汰的高热度 KV 缓存选择性保留在主机内存，并将优先级高的缓存异步预取回 GPU，提高前缀缓存复用率。CoDec 在解码阶段用专用注意力算子合并多个请求对共享前缀 KV 缓存的读取，减少重复访存。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Yuhang-HotPrefix.pdf" target="_blank" rel="noopener">HotPrefix: Hotness-Aware KV Cache Scheduling for Efficient Prefix Sharing in LLM Inference Systems</a>（SIGMOD 2026）。

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Zhibin-Codec.pdf" target="_blank" rel="noopener">CoDec: Prefix-Shared Decoding Kernel for LLMs</a>（SIGMOD 2026）。

        ### 代表性成果6：分布式训练的自适应容错 {#training-fault-tolerance}
        ![Chameleon 容错恢复流程](chameleon-overview.png "Chameleon 容错恢复流程（论文图 1）")

        Chameleon 在发生故障时，根据当前训练状态和可用资源评估候选恢复方案，兼顾恢复用时和恢复后的训练吞吐量。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/INFOCOM26-Yuhang-Chameleon.pdf" target="_blank" rel="noopener">Chameleon: Adaptive Fault Tolerance for Distributed Training via Real-time Policy Selection</a>（INFOCOM 2026）。

        ### 代表性成果7：昇腾平台的训练性能分析与优化 {#hermes}
        ![Hermes 训练性能分析流程](hermes-overview.png "Hermes 训练性能分析流程（论文图 3）")

        Hermes 将轻量级性能采集、分层瓶颈分析和优化建议结合，用于诊断和优化昇腾平台上的训练性能。论文用盘古 α、MobileNetV1-SSD 和混合专家模型的实际案例展示了如何定位瓶颈并实施优化。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/ATC25-Yuhang-Ascend.pdf" target="_blank" rel="noopener">Accelerating Model Training on Ascend Chips: An Industrial System for Profiling, Analysis and Optimization</a>（USENIX ATC 2025）。

        ### 代表性成果8：面向Ascend架构的AI算子性能建模与优化技术 {#代表性成果1面向ascend架构的ai算子性能建模与优化技术}
        ![昇腾算子性能分析流程](ascend-operator-overview.png "昇腾算子性能分析流程（论文图 5）")

        本研究针对华为Ascend NPU架构，提出了一种基于组件的Roofline模型，用于分析和优化AI算子性能。Ascend架构作为专用AI加速器，具有独特的计算单元和内存传输设计，但其复杂性给用户的性能优化带来挑战。传统Roofline模型在Ascend上存在可视化复杂和性能评估不准确的问题。
        
        为此，本研究引入了组件抽象概念，区分由单个组件性能上限造成的瓶颈和组件利用率不足。通过改进的组件Roofline模型，研究者们能够识别瓶颈组件并进行针对性优化。该研究详细介绍了三个实际算子优化案例，包括Add_ReLU、Depthwise和AvgPool算子，展示了如何结合改进的Roofline分析识别瓶颈并优化算子，总结了常见的算子瓶颈和优化策略。
        
        实验中，研究者优化了 11 个来自实际深度学习训练和推理任务的模型，覆盖了视觉、自然语言处理、推荐系统和大型语言模型等领域。优化结果表明，计算时间加速比从1.08倍到2.70倍不等，整体加速比在1.07倍到2.15倍之间。此外，还有41个优化后的算子被集成到Ascend算子库中。这些成果不仅提升了模型性能，也为未来AI专用架构的设计提供了有价值的见解。

        相关论文：

        Yuhang Zhou, Zhibin Wang, Guyue Liu, Shipeng Li, Xi Lin, Zibo Wang, Yongzhong Wang, Fuchun Wei, Jingyi Zhang, Zhiheng Hu, Yanlin Liu, Chunsheng Li, Ziyang Zhang, Yaoyuan Wang, Bin Zhou, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-yuhang.pdf" target="_blank">Squeezing Operator Performance Potential for the Ascend Architecture</a>, in ASPLOS 2025.


        ### 代表性成果9：模型训练过程中的细粒度能耗优化工作 {#代表性成果2模型训练过程中的细粒度能耗优化工作}
        ![端到端能耗优化流程](ascend-power-overview.png "端到端能耗优化流程（论文图 1）")

        论文所用的华为昇腾 NPU 支持动态电压频率调节（DVFS），调频延迟约为 1 毫秒。论文将算子执行周期数与频率的关系建模为凸的分段线性函数，并在覆盖 5,000 多个算子和 6 个频点的数据上验证性能模型，平均预测误差为 1.96%。考虑温度影响的功耗模型在 7 项负载上的平均预测误差为 4.62%。

        论文结合算子分类、预处理和遗传算法搜索生成调频策略。以迭代耗时增加 2% 为目标时，GPT-3 训练实验的迭代耗时增加了 1.59%，AICore 功耗下降了 15.27%。

        相关论文：

        Zibo Wang, Yijia Zhang, Fuchun Wei, Bingqiang Wang, Yanlin Liu, Zhiheng Hu, Jingyi Zhang, Xiaoxin Xu, Jian He, Xiaoliang Wang, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-zibo.pdf" target="_blank">Using Analytical Performance/Power Model and Fine-Grained DVFS to Enhance AI Accelerator Energy Efficiency</a>, in ASPLOS 2025.

        更多论文可参阅<a href="https://wzbxpy.github.io/chinese#publications" target="_blank" rel="noopener">王智彬个人主页</a>。
---

南京大学大模型训推系统优化研究小组（NJU-LLMSys）研究大语言模型的训练与推理系统，重点关注分布式推理、请求调度、KV 缓存与算子优化，以及训练性能、显存和能耗。
