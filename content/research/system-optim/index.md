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

        NetMoE 面向混合专家模型（MoE）的分布式推理，在单个解码批次内细粒度重叠专家计算与跨设备通信。该方法集成到 SGLang 后，在 DeepSeek-V3 和 Qwen3 的解码实验中，相比串行执行基线将端到端延迟降低了 16%–21%。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/EuroSys27-Zibo-NetMoE.pdf" target="_blank" rel="noopener">NetMoE: Orchestrating Fine-Grained Overlap for Efficient Distributed MoE Inference</a>（EuroSys 2027，已录用）。

        ### 代表性成果2：低延迟推测解码 {#dart}

        DART 在一次前向计算中并行预测多个后续位置的候选词元，并利用词元序列的连续性剪枝候选树，以降低推测解码的草稿生成开销。

        相关论文：

        <a href="https://aclanthology.org/2026.emnlp-main.492/" target="_blank" rel="noopener">DART: Low-Latency Parallel Drafting with Continuity-Aware Tree Pruning for Speculative Decoding</a>（EMNLP 2026）。

        ### 代表性成果3：动态算子序列下的训练显存管理 {#training-memory-resilience}

        SmartSwap 在线监测训练算子序列的变化，并动态调整主机与加速器之间的数据换入换出策略，缓解显存压力。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/DAC26-Zibo-SmartSwap.pdf" target="_blank" rel="noopener">SmartSwap: Swap-Based Memory Optimization for LLM Training under Varying Operator Sequences</a>（DAC 2026）。

        ### 代表性成果4：大模型解码阶段的请求重调度 {#decode-scheduling}

        STAR 利用模型的隐藏状态预测请求的剩余生成长度，在解码过程中重新调度请求，缓解不同实例间的负载不均衡。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/HPDC26-Zhibin-STAR.pdf" target="_blank" rel="noopener">STAR: Decode-Phase Rescheduling for LLM Inference</a>（HPDC 2026）。

        ### 代表性成果5：共享前缀的 KV 缓存调度与解码算子 {#prefix-sharing}

        HotPrefix 跟踪不同前缀的访问热度，在 GPU 与 CPU 之间调度 KV 缓存，并按需预取，减少重复计算与显存占用。CoDec 为共享前缀设计专用的解码注意力算子，合并多个请求对同一前缀的 KV 缓存读取，降低显存访问开销。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Yuhang-HotPrefix.pdf" target="_blank" rel="noopener">HotPrefix: Hotness-Aware KV Cache Scheduling for Efficient Prefix Sharing in LLM Inference Systems</a>（SIGMOD 2026）。

        <a href="https://wzbxpy.github.io/paper/SIGMOD26-Zhibin-Codec.pdf" target="_blank" rel="noopener">CoDec: Prefix-Shared Decoding Kernel for LLMs</a>（SIGMOD 2026）。

        ### 代表性成果6：分布式训练的自适应容错 {#training-fault-tolerance}

        Chameleon 在故障发生时根据当前训练状态评估并选择恢复方案，减少恢复阶段和恢复后的性能损失。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/INFOCOM26-Yuhang-Chameleon.pdf" target="_blank" rel="noopener">Chameleon: Adaptive Fault Tolerance for Distributed Training via Real-time Policy Selection</a>（INFOCOM 2026）。

        ### 代表性成果7：昇腾平台的训练性能分析与优化 {#hermes}

        Hermes 将轻量级性能采集、分层瓶颈分析和优化建议整合到同一个系统中，帮助定位昇腾平台上的训练性能问题。论文报告了该系统在盘古 α、MobileNetV1 和混合专家模型训练中的应用。

        相关论文：

        <a href="https://wzbxpy.github.io/paper/ATC25-Yuhang-Ascend.pdf" target="_blank" rel="noopener">Accelerating Model Training on Ascend Chips: An Industrial System for Profiling, Analysis and Optimization</a>（USENIX ATC 2025）。

        ### 代表性成果8：面向Ascend架构的AI算子性能建模与优化技术 {#代表性成果1面向ascend架构的ai算子性能建模与优化技术}
        ![Operator](operator.png)

        本研究针对华为Ascend NPU架构，提出了一种基于组件的Roofline模型，用于分析和优化AI算子性能。Ascend架构作为专用AI加速器，具有独特的计算单元和内存传输设计，但其复杂性给用户的性能优化带来挑战。传统Roofline模型在Ascend上存在可视化复杂和性能评估不准确的问题。
        
        为此，本研究引入了组件抽象概念，将算子性能瓶颈归因于组件bound或利用率不足。通过改进的组件Roofline模型，研究者们能够识别瓶颈组件并进行针对性优化。该研究详细介绍了三个实际算子优化案例，包括Add_ReLU、Depthwise和AvgPool算子，展示了如何结合改进的Roofline分析识别瓶颈并优化算子，总结了常见的算子瓶颈和优化策略。
        
        实验中，研究者对11个真实深度学习训练和推理任务中的模型进行了优化，覆盖了视觉、自然语言处理、推荐系统和大型语言模型等领域。优化结果表明，计算时间加速比从1.08倍到2.70倍不等，整体加速比在1.07倍到2.15倍之间。此外，还有41个优化后的算子被集成到Ascend算子库中。这些成果不仅提升了模型性能，也为未来AI专用架构的设计提供了有价值的见解。

        相关论文：

        Yuhang Zhou, Zhibin Wang, Guyue Liu, Shipeng Li, Xi Lin, Zibo Wang, Yongzhong Wang, Fuchun Wei, Jingyi Zhang, Zhiheng Hu, Yanlin Liu, Chunsheng Li, Ziyang Zhang, Yaoyuan Wang, Bin Zhou, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-yuhang.pdf" target="_blank">Squeezing Operator Performance Potential for the Ascend Architecture</a>, in ASPLOS 2025.


        ### 代表性成果9：模型训练过程中的细粒度能耗优化工作 {#代表性成果2模型训练过程中的细粒度能耗优化工作}
        ![Power](power.png)

        目前大模型训练所用的卡数越来越多，能耗开销越来越高，对模型的训练过程进行能耗的优化已成为一个重要议题。本研究利用了华为昇腾NPU提供的毫秒级生效的调频能力对模型的训练过程进行细粒度的能耗优化。毫秒级调频算子带来了更多能耗优化机会的同时，也带来了爆炸性的调频策略搜索空间，给能耗优化工作带来了挑战。
        
        为了解决该挑战，实现以较低的性能损失代价达到较高的能耗优化，我们对能耗调优的端到端流程进行了优化。具体来说，首先我们发现算子运行消耗的 Cycle 数目与 AICore 的频率之间呈多段线性函数关系，且随着频率的升高，线性函数的斜率逐渐升高。即算子消耗的 Cycle 数目与 AICore 频率之间的关系为下凸函数。据此我们建立了准确的算子性能模型，模型在超过30000个数据点上预测平均误差仅 1.96%。其次，硬件的功耗由动态功耗和静态功耗构成，其中静态功耗由亚阈值漏电电流和栅极氧化物电流构成，其中亚阈值漏电电流和温度呈线性相关。我们的工作在功耗建模中考虑了温度相关项，优化了功耗建模的精确性，模型在多个常用负载上预测平均误差仅 4.62%。最后，在生成调频策略时，我们通过算子分类、预处理和基于遗传算法的搜索，有效地缩小了搜索空间，加快了策略优化。我们以 2% 为性能损失目标时，以平均 1.59% 的性能损失换得了 15.27% 的 AICore 能耗下降。

        相关论文：

        Zibo Wang, Yijia Zhang, Fuchun Wei, Bingqiang Wang, Yanlin Liu, Zhiheng Hu, Jingyi Zhang, Xiaoxin Xu, Jian He, Xiaoliang Wang, Wanchun Dou, Guihai Chen, and Chen Tian. <a href="https://cs.nju.edu.cn/tianchen/lunwen/2025/asplos25-zibo.pdf" target="_blank">Using Analytical Performance/Power Model and Fine-Grained DVFS to Enhance AI Accelerator Energy Efficiency</a>, in ASPLOS 2025.

        更多论文可参阅<a href="https://wzbxpy.github.io/chinese#publications" target="_blank" rel="noopener">王智彬个人主页</a>。
---

南京大学大模型训推系统优化研究小组（NJU-LLMSys）研究大语言模型的训练与推理系统，重点关注分布式推理、请求调度、KV 缓存与算子优化，以及训练性能、显存和能耗。
