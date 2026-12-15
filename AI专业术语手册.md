# AI 专业术语手册

**机器学习 · 神经网络 · Transformer · 模型 · Agent · MCP · Skill · RAG · Harness · Loop · Coding · Eval · Governance · AGI**

*2027 版｜AI 技术交流 · Agent 工程 · AI 编程 · 项目评审*

**概念框架：** Model（模型能力） → Context（信息范围） → Tool/MCP（执行能力） → Skill（方法与知识） → Harness（运行保障） → Loop（持续迭代） → Eval/Governance（验证与治理）。

## 16 组核心概念关系

| 概念关系 | 主要区别 |
| --- | --- |
| LLM vs Agent | LLM 提供语言理解与推理能力；Agent 在模型之外增加工具、状态、执行循环和规则。 |
| Prompt vs Context | Prompt 是指令；Context 是模型本次能看到的全部信息。 |
| Context vs Memory | Context 是当前输入；Memory 是可持久保存、以后再注入 Context 的信息。 |
| Tool vs Skill | Tool = 可执行接口；Skill = 完成某类任务的方法包/知识包。 |
| Plugin vs Tool | Plugin = 宿主扩展方式；一个插件可能提供多个 Tools。 |
| MCP vs API | API = 软件接口；MCP = AI 客户端连接外部能力的标准协议层。 |
| Function Calling vs Tool Execution | 模型生成调用意图和参数，实际执行由宿主程序完成。 |
| RAG vs Fine-tuning | RAG 运行时取知识；Fine-tuning 改模型权重/行为。 |
| RAG vs Memory | RAG 解决知识召回；Memory 解决跨步骤/跨会话状态和经验。 |
| Workflow vs Agent | Workflow 偏固定流程；Agent 偏动态决策。 |
| Harness vs Loop | Harness 提供上下文、工具、权限和验证环境；Loop 定义行动、观察、验证与再次行动的循环。 |
| Reviewer vs Verifier | Reviewer 可做主观/综合审查；Verifier 更强调客观可执行验证。 |
| Eval vs Test | Test 往往是确定性工程检查；Eval 更广，包含模型评分、质量、安全、成本。 |
| KV Cache vs Prompt Cache | KV Cache 保存注意力键和值；Prefix Cache 可跨请求复用相同前缀的 KV 状态。 |
| Vibe Coding vs Engineering | Vibe Coding 偏自然语言驱动快速产出；工程化要求规范、测试、审查、可维护和治理。 |
| Autonomy vs Governance | 自治越强，越需要权限边界、预算、审计、停止条件和人工升级。 |

## 1. 基础模型与核心概念 Foundation Models & Core Concepts

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| AI — Artificial Intelligence | 人工智能 | 让机器完成通常需要人类智能的感知、推理、生成、决策等任务的总称。 | AI 系统除模型外，通常还包括数据、工具、运行环境和治理机制。 | ★ |
| AGI — Artificial General Intelligence | 通用人工智能 | 能跨领域学习、推理和完成广泛任务的通用智能目标；目前没有统一行业判定标准。 | 评估 AGI 不能只依赖单一 benchmark，还需考虑能力范围、迁移能力和自主学习能力。 | ★ |
| ASI — Artificial Superintelligence | 超级人工智能 | 假设中在多数认知任务上显著超过人类的智能形态。 | 交流时宜标明这是前瞻概念，而非已实现产品。 | ★ |
| LLM — Large Language Model | 大语言模型 | 以大规模文本或多模态数据训练、能够理解与生成语言的模型。 | LLM 可以作为 Agent 的推理核心，但不包含 Agent 完整的工具、状态和执行机制。 | ★ |
| Foundation Model | 基础模型 | 在广泛数据上预训练，可适配多个下游任务的大模型。 |  |  |
| Multimodal Model | 多模态模型 | 同时处理文字、图像、音频、视频等多种模态的模型。 |  |  |
| VLM — Vision-Language Model | 视觉语言模型 | 联合理解图像与语言的模型，常用于看图、OCR、GUI 理解、视觉问答。 |  |  |
| Reasoning Model | 推理模型 | 针对复杂推理、规划、数学、代码等任务优化的模型类型。 |  |  |
| Model Family | 模型家族 | 同一技术路线或品牌下的多个模型版本/尺寸/能力档。 |  |  |
| Checkpoint | 模型检查点 | 训练过程中特定时刻保存的模型参数状态。 |  |  |
| Weights / Bias | 权重 / 偏置 | 在线性层 y = Wx + b 中，权重矩阵 W 决定输入如何组合，偏置 b 调整输出的起点。 | 两者通常都是可学习参数。 |  |
| Parameters / Parameter Count | 模型参数 / 参数量 | 参数是模型中的可学习数值，参数量是这些数值的总数。 | 共享权重重复使用时通常只计一次。微调时可训练的参数可能只占一部分。 |  |
| Active Parameters | 激活参数 | MoE 模型一次前向计算实际参与计算的参数子集。 | 总参数与模型容量有关，激活参数更直接影响单次计算成本。 | ★ |
| Dense Model | 稠密模型 | 每次前向基本使用全部主要参数的模型。 |  |  |
| MoE — Mixture of Experts | 混合专家模型 | 通过路由器选择部分专家网络参与计算，以更低激活成本扩展总容量。 |  |  |
| Expert Routing | 专家路由 | MoE 中选择哪些专家处理当前 token 的机制。 |  |  |
| Inference | 推理/推断 | 模型训练完成后，接收输入并生成输出的计算过程。 |  |  |
| Training | 训练 | 通过数据和优化算法更新模型参数。 |  |  |
| Pre-training | 预训练 | 在大规模通用数据上学习语言/世界规律的基础训练阶段。 |  |  |
| Post-training | 后训练 | 预训练之后进行指令遵循、对齐、推理、偏好等能力优化的阶段。 |  |  |
| Fine-tuning | 微调 | 在特定数据/任务上继续训练，使模型适配特定目标。 |  |  |
| SFT — Supervised Fine-Tuning | 监督微调 | 使用输入-理想输出样本进行监督训练。 |  |  |
| RLHF — Reinforcement Learning from Human Feedback | 基于人类反馈的强化学习 | 利用人类偏好信号优化模型行为。 |  |  |
| RLAIF — Reinforcement Learning from AI Feedback | 基于 AI 反馈的强化学习 | 用 AI 评估/偏好替代或补充人工反馈。 |  |  |
| DPO — Direct Preference Optimization | 直接偏好优化 | 直接用偏好对数据优化模型，而不显式训练传统奖励模型的一类方法。 |  |  |
| Distillation | 知识蒸馏 | 用强模型产生的知识/分布训练较小模型，以降低成本或部署难度。 |  |  |
| Quantization | 量化 | 降低权重/激活数值精度（如 FP16→INT8/INT4）以减少显存和计算。 |  |  |
| Context Window | 上下文窗口 | 单次模型调用能够处理的输入与输出 token 总容量范围。 | 上下文窗口表示单次处理容量，不等同于持久记忆。 | ★ |
| Token | 词元 | 模型处理文本的基本离散单位，不等同于中文字符或英文单词。 |  |  |
| Tokenizer | 分词器 | 把文本编码为 token ID、再解码回文本的组件。 |  |  |
| Embedding | 向量嵌入 | 把文本、图像等映射成高维向量，用于语义检索、聚类、相似度等。 |  |  |
| Latent Space | 潜空间 | 模型内部以向量形式表示信息和特征的抽象空间。 |  |  |
| Logits | 未归一化输出分数 | 模型对候选 token 给出的原始分数，随后通常经 softmax 形成概率。 |  |  |
| Temperature | 温度参数 | 控制采样随机性；通常越高越发散，越低越稳定。 |  |  |
| Top-p / Nucleus Sampling | 核采样 | 只从累计概率达到阈值 p 的候选 token 集合中采样。 |  |  |
| Determinism | 确定性 | 相同输入在相同设置下得到一致输出的程度；生成式模型通常并非绝对确定。 |  |  |
| Latency | 延迟 | 请求到首 token 或完整响应所需时间。 |  |  |
| TTFT — Time to First Token | 首 Token 延迟 | 从请求发出到返回第一个 token 的时间。 |  |  |
| Throughput | 吞吐量 | 单位时间内可处理的 token 或请求量。 |  |  |
| TPS — Tokens Per Second | 每秒 Token 数 | 常用于衡量生成速度。 |  |  |
| Hallucination | 幻觉 | 模型生成看似可信但缺乏事实依据或与给定信息冲突的内容。 |  |  |
| Grounding | 事实落地/依据约束 | 让模型输出绑定可靠数据源、工具结果或可验证证据。 |  |  |
| Alignment | 对齐 | 让模型行为符合人类意图、安全要求和任务规范。 |  |  |
| Capability Elicitation | 能力激发 | 通过合适提示、工具、上下文或推理预算把模型已有能力发挥出来。 |  |  |

### 1.1 机器学习的任务和学习方式

以房屋数据为例，预测成交价是回归，判断一套房能否在 30 天内售出是分类，按房屋特征寻找相似群组是聚类。

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| ML — Machine Learning | 机器学习 | 从数据或交互经验中学习规律，用于预测、生成或决策。 | 决策树、线性回归和神经网络都属于机器学习方法。 | ★ |
| DL — Deep Learning | 深度学习 | 用多层神经网络逐层学习数据表示。 | Transformer 是深度学习中的一种网络架构。 | ★ |
| Sample / Feature / Label | 样本 / 特征 / 标签 | 一条训练记录是一个样本，输入属性是特征，监督学习的目标值是标签。 | 预测房价时，面积是特征，实际成交价是标签。 |  |
| Supervised Learning | 监督学习 | 用输入和对应的目标值训练模型。 | 目标可以是类别、数值或完整序列。 | ★ |
| Unsupervised Learning | 无监督学习 | 从没有给定目标标签的数据中发现结构。 | 常见任务包括聚类与降维。 |  |
| Self-supervised Learning | 自监督学习 | 从数据本身构造预测目标。 | 语言模型可以用原文中下一个词元作为标签。强化学习则通过奖励信号学习策略，见第 9 节。 | ★ |
| Classification / Regression | 分类 / 回归 | 分类预测离散类别，回归预测数值。 | 逻辑回归常用于分类，输出可解释为类别概率。 |  |
| Clustering | 聚类 | 根据样本的相似性或密度等特征自动分组。 | 聚类结果的业务含义需要结合数据解释。 |  |
| Train / Validation / Test Split | 训练集 / 验证集 / 测试集 | 训练集用于拟合参数，验证集用于选模型和调参，测试集用于最终评估。 | 时间序列预测通常按时间划分，避免未来信息进入训练。 |  |
| Generalization | 泛化 | 模型在未见样本上保持有效表现的能力。 | 评估时要说明测试数据与实际使用场景的关系。 | ★ |
| Overfitting / Underfitting | 过拟合 / 欠拟合 | 过拟合时模型过度适应训练数据，欠拟合时连训练数据中的主要规律也没学好。 | 训练损失继续下降而验证损失持续上升，是过拟合的常见信号。 |  |

### 1.2 神经网络与训练

一次典型的训练步骤从前向传播得到预测，用损失函数衡量误差，再通过反向传播计算梯度，最后由优化器更新参数。

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| NN — Neural Network | 神经网络 | 将带参数的变换和激活函数组合成网络，从数据中学习输入到输出的映射。 | 隐藏层产生中间表示，输出层给出任务所需的分数或数值。 | ★ |
| Tensor | 张量 | 用多个维度组织数值的数组。 | 一批文本的隐藏状态常写成 [批大小, 序列长度, 隐藏维度]。 |  |
| Neuron / Linear Layer | 神经元 / 线性层 | 单个神经元通常对输入加权求和、加偏置后再激活。线性层一次计算多组加权和，可带偏置。 | 深度学习框架通常把激活函数单独实现。 |  |
| Activation Function | 激活函数 | 对中间值施加变换，为网络引入非线性。 | ReLU 取 max(0, x)，GELU 和 SiLU 是常见的平滑激活函数。 | ★ |
| MLP — Multilayer Perceptron | 多层感知机 | 由全连接层与非线性激活组成的前馈网络。 | Transformer 中的逐位置前馈模块常采用 MLP。 |  |
| CNN — Convolutional Neural Network | 卷积神经网络 | 让卷积核在不同位置复用权重，提取局部模式。 | 常用于图像、音频和时间序列。 |  |
| RNN — Recurrent Neural Network | 循环神经网络 | 沿序列逐步更新隐藏状态，将前面位置的信息传给后面的位置。 | LSTM 和 GRU 通过门控调节信息保留与更新。 |  |
| Forward Pass | 前向传播 | 从输入出发，按网络结构计算中间表示和预测值。 | 训练和推理都会进行前向计算。 |  |
| Sigmoid | S 形函数 | 将单个实数映射到 0 与 1 之间。 | 多标签分类可对各标签分别使用 Sigmoid，输出之和可以超过 1。 |  |
| Softmax | 归一化指数函数 | 将一组分数转成总和为 1 的权重。第 i 项为 exp(zᵢ) / Σⱼ exp(zⱼ)。 | 在输出层可沿词表归一化，在注意力中通常沿可见的键位置归一化。 | ★ |
| Loss Function | 损失函数 | 用数值衡量预测与目标之间的差距，为训练提供优化目标。 | 常见选择有回归中的均方误差和分类中的交叉熵。 | ★ |
| Cross-Entropy Loss | 交叉熵损失 | 当标签指定唯一正确类别时，单个样本的损失为正确类别预测概率的负对数。 | 许多框架的交叉熵接口直接接收 logits，内部完成对数概率计算。 |  |
| Gradient / Backpropagation | 梯度 / 反向传播 | 梯度表示损失对各参数的局部变化率。反向传播利用链式法则从输出向前逐层计算梯度。 | 优化器根据梯度决定参数如何更新。 | ★ |
| Gradient Descent / Optimizer | 梯度下降 / 优化器 | 梯度下降沿负梯度方向调整参数。优化器实现具体更新规则，例如 SGD、Adam 和 AdamW。 | AdamW 将权重衰减与自适应梯度更新分开处理。 |  |
| Learning Rate | 学习率 | 控制优化器更新参数时的步长尺度。 | 学习率过大可能使训练发散，过小可能使收敛缓慢。 |  |
| Batch Size / Step / Epoch | 批大小 / 更新步 / 训练轮次 | 批大小表示一批样本的数量，优化步表示一次参数更新，一个 Epoch 通常指遍历一次训练集。 | 使用梯度累积时，多个小批次可以合并为一次更新。 |  |
| Regularization / Dropout | 正则化 / 随机失活 | 正则化用于缓解过拟合。Dropout 在训练时随机将部分激活置零。 | 常规推理时通常关闭 Dropout。 |  |

**Softmax 算例**　假设词表只有三个候选词元，模型给出的 logits 为 [2, 1, 0]。分别取指数得到约 [7.39, 2.72, 1]，再除以总和，概率约为 [66.5%, 24.5%, 9.0%]。若训练标签是第二个词元，交叉熵损失约为 −ln(0.245) ≈ 1.41。生成时则可以选概率最高的词元，或按这个分布采样。

### 1.3 Transformer 与循环深度

以生成下一个词元为例，模型先把已有词元映射为向量，再经多层注意力与前馈计算更新各位置的表示。输出层把最后一个位置的表示映射为词表上的 logits。这里会遇到两种 Softmax，一种分配对上下文各位置的注意力，另一种给出候选词元的概率。

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Transformer | Transformer 架构 | 通过注意力在位置间交换信息，通过前馈网络加工各位置的表示，并用残差连接和归一化组织各层。 | 原始架构包含编码器和解码器，许多生成式语言模型只使用解码器。 | ★ |
| Encoder / Decoder | 编码器 / 解码器 | 编码器将输入转成上下文表示，原始 Transformer 的解码器结合编码结果和已生成内容预测后续词元。 | BERT 是仅编码器模型，GPT 是仅解码器模型，T5 同时使用两者。 |  |
| Attention / Q, K, V | 注意力 / 查询、键、值 | 查询 Q 与各个键 K 的匹配程度决定权重，再用这些权重对值 V 加权求和。 | 缩放点积注意力常写作 softmax(QKᵀ / √dₖ) V，其中 dₖ 是键向量维度。 | ★ |
| Self-Attention / Cross-Attention | 自注意力 / 交叉注意力 | 自注意力的 Q、K、V 来自同一序列，交叉注意力的 Q 和 K、V 来自不同表示序列。 | 翻译时，解码器可用交叉注意力读取编码器的输出。 |  |
| Multi-Head Attention | 多头注意力 | 多组查询、键和值分别计算注意力，再合并结果并投影。 | 不同头可以学习不同的关联模式。 |  |
| Causal Mask | 因果掩码 | 在注意力归一化前屏蔽未来位置，使当前位置只能利用自身及更早位置。 | 训练时可并行计算多个位置的预测，同时避免看到后续答案。 |  |
| Positional Encoding / RoPE | 位置编码 / 旋转位置编码 | 位置编码为模型提供顺序信息。RoPE 按位置旋转查询和键向量，让点积反映相对位置。 | RoPE 全称为 Rotary Position Embedding。 |  |
| FFN — Feed-Forward Network | 前馈网络 | 对各位置的表示分别应用同一组非线性变换。 | 注意力负责跨位置聚合，FFN 主要变换单个位置的特征。 |  |
| Residual Connection | 残差连接 | 把子层输入和子层计算结果相加，例如 y = x + F(x)。 | 为信息和梯度提供直接传递路径。 |  |
| LayerNorm / RMSNorm | 层归一化 / 均方根归一化 | LayerNorm 对特征减均值并按标准差归一化，RMSNorm 直接按均方根缩放。 | 两者通常都包含可学习的缩放参数。 |  |
| FlashAttention | 高效注意力算法 | 通过分块计算减少显存读写，避免在显存中保存完整注意力矩阵。 | 保留标准注意力的数学结果，浮点舍入可能有差异。 |  |
| Autoregressive Generation | 自回归生成 | 根据已有序列预测下一个词元，将选出的词元加入序列后继续预测。 | 每次生成通常会增加序列长度。 | ★ |
| Weight Sharing | 权重共享 | 在不同位置、层或迭代步骤中重复使用同一组参数。 | 复用参数仍会增加计算量。 |  |
| Looped Transformer / Loop Transformer | 循环式 Transformer | 在一次前向计算中重复应用共享参数的 Transformer 块，让上一轮的隐藏状态成为下一轮的输入。 | 也称深度递归。循环次数可固定或由具体模型决定，每一轮都可以只更新隐藏状态。 | ★ |
| Universal Transformer | 通用 Transformer | 在深度方向反复使用共享的变换更新序列表示，并可引入按位置自适应的停止机制。 | 是循环式架构的代表性研究工作。 |  |

**三种循环如何区分**　假设一个语言模型使用同一个两层模块连续计算四轮，然后生成一个词元。

- **深度循环**中，两层模块共执行八次单层计算，四轮共享该模块的参数。中间三轮无需生成词元。
- **自回归生成**中，模型把新词元接到序列末尾，再预测下一个词元。
- **Agent Loop** 中，应用可以执行模型提出的工具调用，把结果交回模型，再决定下一步。一个 Agent 步骤可能包含多次词元生成。

## 2. Prompt、Context 与 Memory 提示词/上下文/记忆

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Prompt | 提示词 | 发送给模型的自然语言或结构化指令。 |  |  |
| System Prompt | 系统提示词 | 最高优先级的行为、角色、规则与安全约束之一。 |  |  |
| Developer Prompt | 开发者指令 | 由应用开发者提供的产品/工作流级行为约束。 |  |  |
| User Prompt | 用户提示词 | 用户当前任务请求。 |  |  |
| Instruction Hierarchy | 指令层级 | 不同来源指令的优先级与冲突解决机制。 |  |  |
| Prompt Engineering | 提示词工程 | 通过设计指令、示例、格式和约束提高单次/少数轮输出质量。 |  |  |
| Context | 上下文 | 当前调用中模型可见的指令、历史、文件、工具定义、检索结果等信息总和。 |  |  |
| Context Engineering | 上下文工程 | 系统性选择、组织、压缩并注入与任务相关的信息。 | Prompt Engineering 侧重指令设计，Context Engineering 侧重模型可见信息的选择与组织。 | ★ |
| Context Management | 上下文管理 | 控制历史保留、摘要、检索、裁剪、优先级与 token 预算。 |  |  |
| Context Packing | 上下文装配 | 把任务相关文档、规则、示例、工具说明组织进有限上下文。 |  |  |
| Context Compression | 上下文压缩 | 对历史/工具输出进行摘要、去重或结构化以降低 token 消耗。 |  |  |
| Context Rot | 上下文腐化/上下文污染 | 长上下文中无关、过时或冲突信息累积，导致模型判断变差的现象。 |  |  |
| Lost in the Middle | 中间信息遗失效应 | 模型在长上下文中对中部信息利用率可能低于首尾信息。 |  |  |
| Prompt Injection | 提示词注入 | 不可信内容试图诱导模型忽略原规则或泄露/执行不应执行的行为。 |  |  |
| Jailbreak | 越狱提示 | 试图绕过模型安全或行为限制的提示策略。 |  |  |
| Few-shot Prompting | 少样本提示 | 在提示中给少量示例，让模型模仿任务格式/规律。 |  |  |
| Zero-shot Prompting | 零样本提示 | 不提供示例，仅凭任务描述完成任务。 |  |  |
| In-context Learning | 上下文学习 | 模型利用当前上下文中的示例/规律临时适配，而不更新模型权重。 |  |  |
| CoT — Chain of Thought | 思维链 | 将复杂问题拆成多步推理过程的能力或方法。 | 内部推理过程不可见，并不表示模型没有进行推理。 | ★ |
| Scratchpad | 草稿区/推理草稿 | 供模型或 Agent 临时记录中间状态、计划和计算的工作区概念。 |  |  |
| Memory | 记忆 | 跨步骤或跨会话保存并可再次调用的信息机制；通常由外部系统实现。 |  |  |
| Short-term Memory | 短期记忆 | 当前任务/会话内保留的状态和近期信息。 |  |  |
| Long-term Memory | 长期记忆 | 跨会话持久化的用户偏好、经验、事实或 Agent 状态。 |  |  |
| Episodic Memory | 情景记忆 | 保存过去任务/事件经历，用于以后类比或复用。 |  |  |
| Semantic Memory | 语义记忆 | 保存较稳定事实、概念和知识。 |  |  |
| Working Memory | 工作记忆 | 当前推理和执行所需的临时任务状态。 |  |  |
| KV Cache — Key-Value Cache | 键值缓存 | Transformer 推理时缓存已计算 attention 的 Key/Value，减少重复计算。 | 相同前缀的 KV 状态可以由 Prefix Cache 跨请求复用。 | ★ |
| Prompt Cache / Prefix Cache | 提示前缀缓存 | 复用重复输入前缀的计算结果，常见做法是缓存其 KV 状态，以降低延迟和成本。 |  |  |
| Cache Hit | 缓存命中 | 请求中可复用既有缓存的部分被成功命中。 |  |  |
| Cache Miss | 缓存未命中 | 无法复用缓存，需要重新计算。 |  |  |
| Context Compaction | 会话上下文压缩 | 用摘要、结构化状态或精简历史延续长会话。 | 应保留目标、约束、决定和待办。 |  |
| Context Isolation | 上下文隔离 | 为不同会话或 Agent 保留独立上下文，并显式共享协作所需信息。 | 文件和凭据权限由执行环境控制。 |  |

## 3. Agent、规划、执行、审核、决策与自治

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Agent / AI Agent | 智能体/代理 | 以模型为核心，能观察环境、规划、调用工具、执行动作并根据结果迭代的系统。 | 常见组成包括 Model、Context、Tools、State、Loop 和 Guardrails。 | ★ |
| Agentic AI | 智能体式 AI | 强调自主执行、工具使用、多步迭代和目标驱动的 AI 系统范式。 |  |  |
| Agentic Workflow | 智能体工作流 | 含一个或多个 Agent 的任务流，可能部分固定、部分由模型动态决策。 | Dynamic Workflow 指在运行时决定分支、执行者或子任务数量，动态决策也可由规则完成。 |  |
| Workflow | 工作流 | 按预定义步骤流转的过程；可以完全没有 Agent。 | Agent 强调动态决策；Workflow 强调流程编排。 | ★ |
| Planner | 规划器/规划 Agent | 把目标拆成步骤、依赖、里程碑和完成条件。 |  |  |
| Executor | 执行器/执行 Agent | 根据计划执行代码、工具调用、文件修改、检索等动作。 |  |  |
| Reviewer / Critic | 审核器/批评器 | 独立检查输出是否符合需求、规范与质量门槛。 |  |  |
| Evaluator | 评估器 | 通过规则、测试、模型评分或人工评价判断结果质量。 |  |  |
| Verifier | 验证器 | 验证结果是否满足可客观检查的条件，如测试通过、文件存在、接口返回正确。 |  |  |
| Decision Agent | 决策 Agent | 根据证据、约束和目标在多个选项中选择下一步行动。 |  |  |
| Supervisor Agent | 监督 Agent | 负责分配任务、检查子 Agent 结果、控制终止或升级。 |  |  |
| Orchestrator | 编排器 | 调度多个 Agent、工具、队列、状态与依赖的系统组件。 |  |  |
| Subagent | 子代理/子智能体 | 由主 Agent 派生或调用、处理特定子任务的 Agent。 |  |  |
| Multi-Agent System | 多智能体系统 | 多个 Agent 分工、协作、竞争或互相验证的系统。 |  |  |
| Agent Team | Agent 团队 | 围绕共同目标协调工作的多个 Agent，分工可以预设或动态产生。 | Claude Code 的 Agent Teams 支持独立会话、共享任务列表与队员通信。 |  |
| Delegation | 任务委派 | 主 Agent 将子任务交给子 Agent 或工具执行。 |  |  |
| Handoff | 交接 | 一个 Agent 将任务、上下文、状态移交给另一个 Agent。 |  |  |
| Routing | 路由 | 根据任务类型选择合适模型、Agent、工具或技能。 |  |  |
| Model Routing | 模型路由 | 高难任务用强模型，简单任务用低成本模型的动态选择机制。 |  |  |
| Tool Routing | 工具路由 | 根据意图与权限选择应调用的工具。 |  |  |
| Plan-and-Execute | 规划-执行模式 | 先生成计划，再按步骤执行；适合复杂长任务。 |  |  |
| ReAct — Reason + Act | 推理-行动范式 | 模型交替进行推理、工具行动、观察结果，再继续下一步。 |  |  |
| Observe-Think-Act Loop | 观察-思考-行动循环 | Agent 持续读取环境状态、决策、行动、再观察的基本循环。 |  |  |
| Reflection | 反思 | Agent 对已有输出/失败进行复盘并调整策略。 |  |  |
| Self-Correction | 自我修正 | 根据错误、测试或反馈自动修复自身输出。 |  |  |
| Self-Verification | 自验证 | 模型/Agent 对自己的输出进行检查；最好结合外部可执行验证。 |  |  |
| Generator-Evaluator Pattern | 生成器-评估器模式 | 一个组件生成候选，另一个独立评分/选择/退回修改。 |  |  |
| Human-in-the-Loop — HITL | 人在回路 | 关键步骤由人审批、纠错、补充判断。 |  |  |
| Human-on-the-Loop | 人在环上监督 | 系统大多自治运行，人主要监控并在异常时介入。 |  |  |
| Human-out-of-the-Loop | 无人参与闭环 | 系统无需人工审批即可持续执行，高风险场景通常需要更强控制。 |  |  |
| Bounded Autonomy | 有界自治 | 通过权限、成本、次数、时间、范围、停止条件约束 Agent 自治边界。 |  |  |
| Escalation | 升级/人工介入 | 当置信度低、风险高或多次失败时把任务交还人类。 |  |  |
| Stop Condition | 停止条件 | 明确 Agent 何时判定完成、失败或需要升级。 |  |  |
| Retry Policy | 重试策略 | 失败后重试次数、退避时间、是否换模型/换方法的规则。 |  |  |
| Budget / Token Budget | 预算/Token 预算 | 限制一次任务可使用的 token、金额、调用次数或时间。 |  |  |
| State | 状态 | Agent 当前任务进度、变量、计划、历史动作与外部环境的结构化表示。 |  |  |
| State Machine | 状态机 | 以状态与转移规则显式管理 Agent 工作流。 |  |  |
| Idempotency | 幂等性 | 相同动作重复执行不会造成额外副作用，Agent 自动化中非常重要。 |  |  |
| Hierarchical Orchestration | 层级编排 | 上层 Agent 分解任务、委派下层 Agent 并汇总结果，可形成多级结构。 | Hierarchical Agent 指采用这种结构的 Agent 或系统。 | ★ |
| Centralized Orchestration | 集中式编排 | 由中央编排器协调任务分派、执行顺序和完成条件。 | 执行者可以分布在多台机器上。 |  |
| Decentralized Orchestration | 去中心化编排 | 协调决策由多个 Agent 分担，Agent 可以自行领任务、协商或交接。 | 分布式描述执行位置，去中心化描述决策权如何分布。 |  |
| Swarm | 群体式协作 | 多个 Agent 依据局部规则或直接交接开展协作的一类模式。 | 定义随项目而异。OpenAI Swarm 以 Agent 与 Handoff 为主要抽象。 |  |
| Hybrid Orchestration / Hybrid Multi-Agent | 混合编排 / 混合多智能体 | 组合固定流程、层级委派、直接交接等模式。 | 例如 Supervisor 负责分解和验收，执行期间允许专家直接交接。 |  |
| Shared Task List | 共享任务列表 | 多个 Agent 共同登记、认领和更新任务。 | 并行认领通常需要并发控制。 |  |
| Blackboard Pattern | 黑板模式 | 组件通过共享工作区交换事实、假设和中间结果。 |  |  |
| Graph-based Orchestration / State Graph | 图编排 / 状态图 | 用节点表示步骤，用边表示转移，并让节点读取或更新工作流状态。 | Graph Engineering 有多种用法，Agent 编排语境优先使用图编排。 | ★ |
| DAG — Directed Acyclic Graph | 有向无环图 | 用有向边表达依赖关系，沿边无法回到起点。 | 带有返工或重试环路的状态图可以有环。 |  |
| Conditional Edge | 条件边 | 根据运行时的结果、状态或规则选择下一节点。 |  |  |
| Fan-out / Fan-in | 扇出 / 扇入 | 将工作分发给多个分支，再等待或汇聚结果。 | Dynamic Fan-out 指在运行时决定分支数量或输入。 |  |
| Session Handoff | 会话交接 | 把目标、约束、进度、证据及待办交给后续会话。 | 可通过检查点或交接摘要实现。 |  |

## 4. Tool、Function Calling、MCP、Skill、Plugin 与常用集成

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Tool | 工具 | 模型/Agent 可调用的外部能力，如搜索、Shell、文件、数据库、浏览器。 |  |  |
| Tool Use | 工具使用 | 模型根据任务选择并调用外部工具完成动作或获取实时数据。 |  |  |
| Tool Call | 工具调用 | 一次具体的工具请求，通常包含工具名与结构化参数。 |  |  |
| Function Calling | 函数调用 | 模型输出结构化函数名和参数，由宿主程序执行相应函数或接口。 | 模型负责选择函数和生成参数，宿主程序负责权限检查与实际执行。 | ★ |
| Structured Output | 结构化输出 | 约束模型输出 JSON/Schema 等可机器解析格式。 |  |  |
| JSON Schema | JSON 模式 | 描述结构化参数字段、类型、必填项等的规范，常用于 Tool/Function Calling。 |  |  |
| MCP — Model Context Protocol | 模型上下文协议 | 连接 AI 应用与外部数据、工具、工作流的开放标准。 | MCP 提供标准化接入层，但工具并非必须通过 MCP 暴露。 | ★ |
| MCP Host | MCP 宿主 | 承载 AI 应用并发起 MCP 连接的应用，如 AI IDE/助手。 |  |  |
| MCP Client | MCP 客户端 | 宿主内部连接 MCP Server、处理协议通信的组件。 |  |  |
| MCP Server | MCP 服务器 | 通过 MCP 暴露 Tools、Resources、Prompts 等能力的服务。 |  |  |
| MCP Tool | MCP 工具 | MCP Server 向模型暴露的可执行能力。 |  |  |
| MCP Resource | MCP 资源 | MCP 提供的可读取上下文数据，如文件、数据库内容。 |  |  |
| MCP Prompt | MCP 提示模板 | MCP Server 暴露的预定义交互模板。 |  |  |
| Skill / Agent Skill | 技能 | 把特定领域的指令、脚本、资源打包成可发现、可加载的专业能力模块。 | Skill 侧重方法与知识的组织，Tool 侧重可执行接口。 | ★ |
| Plugin | 插件 | 扩展宿主应用能力的安装式集成概念；不同产品对 Plugin 的定义并不统一。 | MCP Server、Tool 和 Skill 各有独立含义，不宜统一称为插件。 | ★ |
| Connector | 连接器 | 连接外部 SaaS、数据源或企业系统的集成组件。 |  |  |
| API — Application Programming Interface | 应用程序接口 | 软件之间交换数据和调用能力的接口。 |  |  |
| SDK — Software Development Kit | 软件开发工具包 | 封装 API、类型、鉴权和常用功能的开发库。 |  |  |
| CLI — Command-Line Interface | 命令行接口 | 通过终端命令操作软件或平台。 |  |  |
| Shell Tool | Shell 工具 | 允许 Agent 执行终端命令、脚本、构建、测试等。 |  |  |
| Filesystem Tool | 文件系统工具 | 读取、搜索、创建、修改文件的工具。 |  |  |
| Browser Tool / Web Tool | 浏览器/网页工具 | 搜索互联网、打开网页、点击、抓取信息或执行浏览器操作。 |  |  |
| Computer Use | 计算机操作 | 模型通过视觉/GUI 控制鼠标、键盘和桌面应用。 |  |  |
| Playwright | 浏览器自动化框架 | 常用于 Agent 自动操作网页、E2E 测试、截图和 DOM 交互。 | Playwright 本身是框架；接给 Agent 后才成为它可用的工具能力。 | ★ |
| Git Tool | Git 工具 | 让 Agent 查看 diff、提交、分支、worktree、历史等。 |  |  |
| GitHub Integration | GitHub 集成 | 让 Agent 访问仓库、Issue、PR、Actions 等。 |  |  |
| Database Tool | 数据库工具 | 执行 SQL/查询数据库、读取结构化业务数据。 |  |  |
| Vector Database | 向量数据库 | 存储/检索 embedding 向量，常用于语义搜索与 RAG。 |  |  |
| Search Tool | 搜索工具 | 面向网页、代码、文档或内部知识的检索能力。 |  |  |
| Code Interpreter | 代码解释器 | 让模型执行 Python 等代码进行计算、数据处理、文件生成。 |  |  |
| Sandbox | 沙箱 | 隔离代码/工具运行环境，限制文件、网络、系统权限。 |  |  |
| Permission Model | 权限模型 | 规定 Agent 能读/写什么、是否需批准、哪些操作禁止。 |  |  |
| Approval Gate | 审批门 | 在高风险写操作、部署、删除、付款等动作前要求人工批准。 |  |  |
| Webhook | Webhook 回调 | 事件发生时由外部系统主动通知另一个系统的 HTTP 机制。 |  |  |
| Cron / Scheduler | 定时调度 | 按时间周期触发 Agent 或工作流。 |  |  |
| LangChain | LangChain 框架 | 用于构建 LLM 应用、Agent、Tool、RAG 等组件的开源框架生态。 |  |  |
| LangChain Tool | LangChain 工具 | 在 LangChain 中封装并暴露给 Agent 的可调用函数/接口。 |  |  |
| LangGraph | LangGraph | 以图/状态机方式构建有状态 Agent 工作流的框架。 |  |  |
| LlamaIndex | LlamaIndex | 聚焦数据连接、索引、RAG 与 Agent 数据层的框架。 |  |  |
| Cocos CLI | Cocos 命令行工具 | 面向 Cocos 项目自动化、构建或工程操作的 CLI；是否能直接做 UI/Prefab 取决于具体命令能力。 |  |  |
| Figma Integration | Figma 集成 | 将设计稿、节点、样式或资源提供给 Agent，辅助 UI 还原/生成。 |  |  |
| Slack/Teams Connector | 协作平台连接器 | 让 Agent 搜索消息、发通知或自动化团队流程。 |  |  |
| Calendar/Gmail Connector | 日历/邮件连接器 | 让 Agent 查询日程、邮件并在授权下执行操作。 |  |  |
| A2A — Agent2Agent Protocol | 智能体间协作协议 | 支持独立 Agent 发现能力、交换消息与协作完成任务。 | MCP 侧重接入工具和数据，A2A 侧重 Agent 间协作。 | ★ |
| Agent Card | 智能体能力描述 | 在 A2A 中声明 Agent 身份、连接地址、能力和认证要求。 |  |  |
| Code Mode / Programmatic Tool Calling | 代码式工具调用 | 让 Agent 编写程序组合工具调用，在执行环境中完成循环、筛选或聚合。 | 具体命名和接口因平台而异。 |  |
| Tool Discovery | 工具发现 | 按任务意图或能力描述查找工具并加载相关定义。 |  |  |
| Progressive Disclosure | 渐进式披露 | 先暴露名称和摘要，需要时再加载完整技能说明、资源或工具详情。 |  |  |
| ACI — Agent–Computer Interface | 智能体—计算机接口 | 面向 Agent 设计的操作接口、参数、输出格式和错误反馈。 | 可以通过终端、API 或图形界面实现。 |  |

## 5. RAG、检索、知识库与数据层

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| RAG — Retrieval-Augmented Generation | 检索增强生成 | 从外部知识库检索相关信息，再将结果作为上下文交给生成模型。 | RAG 侧重运行时知识检索，Memory 侧重状态或经验的保存与复用，二者可以组合。 | ★ |
| Retriever | 检索器 | 根据查询从知识库中召回相关文档/片段。 |  |  |
| Index | 索引 | 为加速检索建立的数据结构，如倒排索引、向量索引。 |  |  |
| Chunking | 分块 | 把长文档切成适合 embedding 和检索的片段。 |  |  |
| Chunk Size | 分块大小 | 单个 chunk 的长度，影响召回粒度与上下文完整度。 |  |  |
| Overlap | 分块重叠 | 相邻 chunk 保留部分重复文本，以降低语义被切断的风险。 |  |  |
| Semantic Search | 语义搜索 | 按向量语义相似度而非纯关键词进行检索。 |  |  |
| Keyword Search | 关键词搜索 | 基于词项匹配的传统检索。 |  |  |
| Hybrid Search | 混合检索 | 结合关键词与向量语义检索。 |  |  |
| BM25 | BM25 排序算法 | 经典关键词相关性打分方法，常与向量检索混合。 |  |  |
| ANN — Approximate Nearest Neighbor | 近似最近邻 | 在大规模向量库中快速寻找相似向量的算法类。 |  |  |
| Reranker | 重排模型 | 对初步召回结果再次排序，提高最终上下文相关性。 |  |  |
| Top-k Retrieval | Top-k 检索 | 取相关性最高的 k 个结果。 |  |  |
| Metadata Filtering | 元数据过滤 | 按时间、来源、权限、标签等过滤检索结果。 |  |  |
| Query Rewriting | 查询改写 | 把用户问题改写为更适合检索的查询。 |  |  |
| Query Expansion | 查询扩展 | 用同义词、相关术语或查询变体扩大原问题的召回范围。 |  |  |
| Multi-hop Retrieval | 多跳检索 | 一个问题分多步检索，后一步依赖前一步结果。 |  |  |
| Knowledge Base | 知识库 | 组织企业/项目文档、FAQ、代码、规范等供检索使用的数据集合。 |  |  |
| Corpus | 语料库 | 用于训练、检索或评测的文本/多模态数据集合。 |  |  |
| Provenance | 来源追溯 | 记录答案由哪些文档、数据或工具结果支持。 |  |  |
| Citation Grounding | 引用依据约束 | 让模型给出可追溯引用并尽量只基于来源作答。 |  |  |
| Freshness | 数据新鲜度 | 知识库/检索数据更新到什么时间。 |  |  |
| Data Ingestion | 数据摄取 | 把文档/数据库/网页清洗、切分、向量化并导入知识系统的流程。 |  |  |
| ETL — Extract, Transform, Load | 抽取-转换-加载 | 把源数据加工后装载到目标系统的传统数据工程流程。 |  |  |
| Agentic RAG | 智能体式检索增强生成 | Agent 根据已有证据决定是否检索、查哪些来源、如何迭代以及何时停止。 | 多跳检索可以是固定流程，Agentic RAG 强调运行时决策。 | ★ |
| Adaptive Retrieval | 自适应检索 | 根据问题或证据质量调整是否检索、检索来源、召回深度与次数。 | 可由规则或模型驱动。 |  |
| Query Decomposition | 查询分解 | 把复杂问题拆成可分别检索和验证的子问题。 | Query Expansion 扩大对原问题的匹配范围，Query Decomposition 拆出不同的信息需求。 |  |
| GraphRAG | 图检索增强生成 | 借助实体关系、图遍历或社区摘要检索和综合证据。 | 可以和图编排组合。两处的图分别组织知识和执行。 | ★ |
| Corrective RAG / CRAG | 纠错式检索增强生成 | 评估召回质量，证据不足时重新检索、切换来源或补充信息。 | CRAG 也是具体论文的方法名。 |  |
| Self-RAG | 自反思检索增强生成 | 通过训练让模型判断何时检索，并评估检索内容和生成结果。 | 具名研究方法。 |  |
| Agentic Search / Deep Research | 智能体式搜索 / 深度研究 | Agent 根据证据迭代搜索；深度研究通常还包括多源比对、综合与带引用的报告。 | Deep Research 也常用作产品功能名称。 |  |
| Faithfulness | 证据忠实性 | 衡量答案中的主张是否得到提供的证据支持。 | 证据的正确性和时效性需要单独检查。 |  |
| Citation Verification | 引用验证 | 检查引用能否追溯，及其是否实际支持对应主张。 |  |  |

## 6. Harness Engineering、Loop Engineering 与 Agent 工程

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Harness | Agent 执行支架/运行框架 | 包围模型的执行环境，包括提示、上下文、工具、权限、日志、测试、状态和规则。 | 模型能力需要通过 Harness 的工程约束才能稳定用于实际任务。 | ★ |
| Harness Engineering | Harness 工程/智能体支架工程 | 系统设计 Agent 的上下文、工具、权限、测试、状态、观测和运行环境，让 Agent 在单次会话及跨会话任务中可靠执行和接受验证。 |  |  |
| Loop | 循环 | 围绕目标反复执行行动、观察、评估和调整的迭代过程。 |  |  |
| Agent Loop | 智能体循环 | Agent 为完成目标不断感知、推理、调用工具、验证、修正的内循环。 |  |  |
| Loop Engineering | 循环工程 | 设计让 Agent 自动反复运行的外层系统：目标、触发、验证、重试、停止、状态与人类升级机制。 | 这里特指任务级外循环。系统可以用同一个 Harness 启动多轮运行。 | ★ |
| Outer Loop | 外循环 | 调度完整 Agent 运行、验证结果、持久化状态并决定是否开启下一轮的系统。 |  |  |
| Inner Loop | 内循环 | 一次 Agent 会话内部的 observe/reason/act/verify 迭代。 |  |  |
| Verification Loop | 验证循环 | 产出→测试/检查→失败→修复→再次验证，直到满足条件。 |  |  |
| Feedback Loop | 反馈回路 | 系统根据输出质量或环境反馈调整下一次行动。 |  |  |
| Closed Loop | 闭环 | 结果能被检测并反馈到下一轮动作，而不是只生成一次输出。 |  |  |
| Open Loop | 开环 | 执行后没有自动反馈/纠错机制。 |  |  |
| Guardrail | 护栏 | 约束 Agent 不越权、不超预算、不违反安全/业务规则的机制。 |  |  |
| Policy | 策略/政策规则 | 系统必须遵循的行为、权限、安全和业务规则。 |  |  |
| Governance | 治理 | 围绕模型/Agent 的权限、审计、责任、风险、数据、安全、成本的组织机制。 |  |  |
| Observability | 可观测性 | 通过日志、trace、指标、事件了解 Agent 在做什么、为什么失败、成本多少。 |  |  |
| Tracing | 链路追踪 | 记录每次模型调用、Tool Call、输入输出、耗时和依赖关系。 |  |  |
| Telemetry | 遥测数据 | 系统运行时采集的指标、日志和事件数据。 |  |  |
| Audit Log | 审计日志 | 记录谁在何时触发什么 Agent、调用了什么工具、修改了什么。 |  |  |
| Checkpointing | 状态检查点 | 在长任务中保存中间状态，失败后可恢复而非从头开始。 |  |  |
| Persistence | 持久化 | 将 Agent 状态、记忆、任务结果写入稳定存储。 |  |  |
| Queue | 任务队列 | 缓冲并调度待执行任务，支持并发、重试、优先级。 |  |  |
| Concurrency | 并发 | 多个 Agent/任务同时运行。 |  |  |
| Parallelism | 并行 | 多个独立步骤同时执行以提高速度。 |  |  |
| Isolation | 隔离 | 不同 Agent/任务在文件、分支、容器、权限上相互不干扰。 |  |  |
| Worktree / Git Worktree | Git 工作树 | 同一 Git 仓库同时检出多个分支到不同目录，适合多个 Coding Agent 并行。 |  |  |
| Factory Model / Agent Factory | Agent 工厂模型 | 把软件交付视为由 Agent、检查、队列和流水线组成的生产系统。 |  |  |
| Dark Factory | 黑灯工厂（AI 工程比喻） | 指极少人工值守、Agent 可长时间自主生产与验证的软件工程形态。 |  |  |
| Agent Runtime | 智能体运行时 | 推进 Agent 循环、调用工具、传递结果并管理取消、超时和运行状态。 | Runtime 和 Harness 在不同框架中的范围可能重叠。 | ★ |
| Agent Environment / Environment Reset | 智能体环境 / 环境重置 | Agent 在文件、浏览器、模拟器等环境中观察和行动，重置可将环境恢复到已知起点。 | 支持重复测试、评测和训练。 |  |
| Background Agent / Asynchronous Execution | 后台智能体 / 异步执行 | 任务可以独立于当前交互继续运行，结果稍后查询或送达。 | 进程退出后的恢复能力取决于持久化机制。 |  |
| Long-running Agent | 长任务智能体 | 面向耗时较长、可能跨多次会话的工作设计的 Agent。 | 常用持久化状态、检查点和会话交接。 |  |
| Durable Execution | 持久化执行 | 保存足够的工作流状态或事件，使任务中断后能够继续执行。 | 恢复外部操作时需要考虑幂等或去重。 | ★ |
| Interrupt / Resume | 中断 / 恢复 | 在已知状态暂停任务，等待输入、审批或条件满足后继续。 |  |  |
| Event Sourcing / Replay | 事件溯源 / 回放 | 保存状态变更事件，按序回放以重建状态或诊断运行。 | 重建状态与重复执行外部动作需要分别处理。 |  |
| Agent Trajectory | 智能体执行轨迹 | 一次任务中动作、环境反馈和状态变化的有序记录。 | 可用于诊断、评测和训练。 |  |
| Trace Grading | 轨迹评分 | 按规则、测试或模型评分检查 Agent 的中间行为及最终结果。 | 可评估证据使用、路径效率和权限遵循。 |  |

## 7. AI Coding、Vibe Coding 与工程化开发术语

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| AI Coding | AI 辅助编程 | 使用 LLM/Agent 生成、修改、解释、测试和审查代码。 |  |  |
| Coding Agent | 编程智能体 | 能读取仓库、修改代码、运行命令/测试、迭代修复的 Agent。 |  |  |
| Vibe Coding | 氛围编程/凭感觉编程 | 主要以自然语言描述意图，由 AI 生成大量代码，人更关注结果而非逐行实现的开发方式。 | 适合快速原型；生产代码仍需要规范、测试、审查和可维护性约束。 | ★ |
| Spec-driven Development | 规格驱动开发 | 先形成明确需求、验收标准和接口契约，再让人/Agent 实现。 |  |  |
| AI-native Development | AI 原生开发 | 从流程设计之初就把 Agent、自动验证、上下文与工具链作为核心生产方式。 |  |  |
| Repo-level Agent | 仓库级 Agent | 能够理解并跨多个文件/模块修改完整代码仓库的 Agent。 |  |  |
| Codebase Context | 代码库上下文 | 与当前任务相关的代码、架构、规范、历史、依赖和测试信息。 |  |  |
| AGENTS.md / Rules File | Agent 规则文件 | 向 Coding Agent 提供仓库级约束、命令、风格、验证方式等。 |  |  |
| PR Context | Pull Request 上下文 | 当前 PR 的需求背景、diff、讨论、相关文件、测试与变更范围。 |  |  |
| Diff | 差异 | 版本之间新增、删除、修改的代码内容。 |  |  |
| Patch | 补丁 | 一组可应用到代码/文件的修改。 |  |  |
| Apply Patch | 应用补丁 | 把结构化 diff/patch 写入工作区。 |  |  |
| Refactor | 重构 | 不改变外部行为前提下改善代码结构。 |  |  |
| Technical Debt | 技术债 | 为快速交付做出的折中导致未来维护/扩展成本增加。 |  |  |
| Scaffolding | 脚手架 | 快速生成项目、模块、目录、模板代码的工具/过程。 |  |  |
| Code Generation | 代码生成 | 由模板、编译器或 AI 自动产生代码。 |  |  |
| Static Analysis | 静态分析 | 不运行程序即可检查类型、风格、潜在错误和安全问题。 |  |  |
| Lint / Linter | 代码规范检查 | 检查格式、风格、常见错误的工具。 |  |  |
| Type Check | 类型检查 | 验证类型系统约束，如 TypeScript tsc。 |  |  |
| Build | 构建 | 把源代码转换为可运行/可发布产物。 |  |  |
| Artifact | 构建产物/制品 | 编译、打包、测试产生的 APK/AAB/二进制/包等。 |  |  |
| CI — Continuous Integration | 持续集成 | 提交代码后自动执行构建、测试、检查。 |  |  |
| CD — Continuous Delivery/Deployment | 持续交付/部署 | 自动把通过验证的版本交付或部署到环境。 |  |  |
| Pipeline | 流水线 | 按阶段自动执行构建、测试、审查、部署等步骤。 |  |  |
| Unit Test | 单元测试 | 验证最小函数/类/模块行为。 |  |  |
| Integration Test | 集成测试 | 验证多个模块/服务组合后的行为。 |  |  |
| E2E — End-to-End Test | 端到端测试 | 从用户入口到后端/结果的完整链路测试。 |  |  |
| Regression Test | 回归测试 | 确认新改动没有破坏已有功能。 |  |  |
| Smoke Test | 冒烟测试 | 快速验证关键路径是否基本可用。 |  |  |
| Golden Test / Golden File | 黄金测试/基准文件 | 用已确认的期望输出与当前输出对比。 |  |  |
| Snapshot Test | 快照测试 | 保存输出快照，后续改动时自动比较差异。 |  |  |
| Visual Regression | 视觉回归测试 | 通过截图像素/结构对比发现 UI 视觉偏差。 |  |  |
| Benchmark | 基准测试 | 用统一任务/指标比较模型或系统表现。 |  |  |
| Eval / Evaluation | 评测 | 系统化评价模型/Agent 的正确性、稳定性、安全性、成本等。 |  |  |
| Eval Harness | 评测框架 | 自动运行测试集、收集结果、评分和生成报告的系统。 |  |  |
| Pass@k | k 次通过率指标 | 生成 k 个候选时至少一个正确的概率，常见于代码评测。 |  |  |
| RCA — Root Cause Analysis | 根因分析 | 从表面故障追溯根本原因，并提出防止复发的措施。 | 完整 RCA 应包含触发条件、根因、修复、验证和预防措施。 | ★ |
| Postmortem | 事故复盘 | 对故障过程、影响、根因、改进措施进行结构化总结。 |  |  |
| Acceptance Criteria | 验收标准 | 任务完成必须满足的可验证条件。 |  |  |
| Definition of Done — DoD | 完成定义 | 团队用于判断任务完成状态的一组统一质量门槛。 |  |  |
| Green / Test Green | 测试全绿 | 所有要求的自动化检查均通过。 |  |  |
| Red-Green-Refactor | 红-绿-重构 | TDD 循环：先失败测试，再实现通过，再重构。 |  |  |

## 8. 评测、可靠性、安全、治理与企业术语

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Reliability | 可靠性 | 系统在重复任务、异常条件和长期运行下稳定完成目标的能力。 |  |  |
| Robustness | 鲁棒性 | 面对噪声、变化输入、工具失败时仍保持合理表现。 |  |  |
| Accuracy | 准确率 | 预测/回答正确的比例；不同任务定义不同。 |  |  |
| Precision | 精确率 | 预测为正的样本中真正为正的比例。 |  |  |
| Recall | 召回率 | 真正为正的样本中被识别出来的比例。 |  |  |
| F1 Score | F1 分数 | Precision 与 Recall 的调和平均。 |  |  |
| Ground Truth | 标准答案/真值 | 用于训练或评测的可信目标结果。 |  |  |
| Judge Model / LLM-as-a-Judge | 裁判模型/模型评审 | 让另一个 LLM 按规则评分输出；方便但可能有偏差。 |  |  |
| Rubric | 评分量表 | 把质量要求拆成明确评分维度和标准。 |  |  |
| A/B Test | A/B 测试 | 将不同模型/提示/产品方案随机分流比较真实效果。 |  |  |
| Offline Eval | 离线评测 | 在固定数据集上离线比较模型/Agent。 |  |  |
| Online Eval | 在线评测 | 在真实流量或运行环境中衡量效果。 |  |  |
| Canary Release | 金丝雀发布 | 先向小比例用户/流量发布，确认稳定后逐步扩大。 |  |  |
| Guardrails | 安全护栏 | 输入/输出/工具/权限/成本层的安全与业务约束。 |  |  |
| Policy Engine | 策略引擎 | 集中判断哪些动作允许、需要审批或禁止。 |  |  |
| Least Privilege | 最小权限 | 只给 Agent 完成任务所需的最低权限。 |  |  |
| RBAC — Role-Based Access Control | 基于角色的访问控制 | 根据角色分配系统权限。 |  |  |
| Auditability | 可审计性 | 系统行为可以被追踪、还原与问责。 |  |  |
| Compliance | 合规 | 满足法律、行业、公司数据和安全规范。 |  |  |
| PII — Personally Identifiable Information | 个人可识别信息 | 可识别具体个人的数据，AI 系统处理时需谨慎。 |  |  |
| Data Residency | 数据驻留 | 数据必须存储/处理在特定国家或区域的要求。 |  |  |
| Data Governance | 数据治理 | 数据质量、权限、血缘、隐私、生命周期管理。 |  |  |
| Model Governance | 模型治理 | 模型选择、版本、风险、验证、监控和退役等管理机制。 |  |  |
| AI Governance | AI 治理 | 涵盖模型、Agent、数据、安全、风险、责任与组织政策的整体治理。 |  |  |
| Red Teaming | 红队测试 | 主动寻找模型/Agent 安全漏洞、越权路径和极端失败模式。 |  |  |
| Adversarial Testing | 对抗测试 | 用恶意或极端输入检验系统鲁棒性与安全。 |  |  |
| Rate Limit | 限流 | 限制单位时间请求/token 数，避免过载或滥用。 |  |  |
| Quota | 配额 | 账号/项目在周期内允许使用的资源上限。 |  |  |
| SLA — Service Level Agreement | 服务等级协议 | 对可用性、响应时间、支持等服务指标的正式承诺。 |  |  |
| SLO — Service Level Objective | 服务等级目标 | 内部设定的服务可靠性目标。 |  |  |
| Cost per Task | 单任务成本 | 完成一次完整任务所消耗的模型、工具、算力和人工成本。 |  |  |
| Token Economics | Token 经济性 | 围绕输入/输出/缓存 token、模型价格和任务成功率的成本分析。 |  |  |
| Unit Economics | 单位经济模型 | 每个用户/任务/Agent 的收入、成本与毛利结构。 |  |  |
| Pass^k / Pass-all | 多次运行全部通过率 | 衡量同一任务重复运行 k 次时所有尝试均通过的概率。 | Pass@k 关注至少一次成功。 |  |
| Eval-driven Development | 评测驱动开发 | 用任务集、评分标准和回归检查驱动模型、提示词或 Harness 迭代。 | 可把真实失败轨迹转为回归用例。 |  |
| Task Time Horizon | 任务时间跨度 | 用人类完成任务的典型用时标定任务长度，再估计 Agent 在指定成功率下能完成多长的任务。 | 与 Agent 的实际运行时长是不同指标。 |  |
| Benchmark Contamination | 基准污染 | 评测题、答案或近似数据进入训练、调优或开发过程，影响基准分数的解释。 |  |  |
| Holdout Set | 留出集 | 开发与调优期间保留、用于独立验证泛化表现的数据集。 |  |  |
| Reward Hacking | 奖励投机 | 系统利用奖励或指标的漏洞取得高分，偏离指标代表的目标。 |  |  |
| Indirect Prompt Injection | 间接提示词注入 | 通过网页、文件、邮件或工具结果向 Agent 植入试图改变其行为的指令。 |  |  |
| Confused Deputy | 混淆代理人 | 有权限的组件受误导，替请求方执行其自身无权执行的操作。 |  |  |
| Tool Call Approval | 工具调用审批 | 按目标、参数和影响范围决定是否允许指定调用。 |  |  |
| Credential Scoping | 凭据范围约束 | 把工具凭据限制在指定身份、资源、操作和有效期内。 |  |  |

## 9. 推理、训练与高级技术黑话

神经网络训练、注意力机制与 Looped Transformer 见第 1.2、1.3 节。

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Inference-time Compute | 推理时计算 | 在回答阶段投入更多计算/迭代以换取更高推理质量。 |  |  |
| Test-time Compute / TTC | 测试时计算 | 广义上指推理/测试阶段额外计算，如多采样、搜索、验证。 |  |  |
| Reasoning Effort | 推理强度/推理预算 | 控制模型在复杂任务上投入多少内部推理资源的产品/接口概念。 |  |  |
| Self-Consistency | 自洽采样 | 生成多个推理路径并以一致性/投票选择答案。 |  |  |
| Best-of-N | N 选一 | 生成 N 个候选，再由评分器选择最佳。 |  |  |
| Beam Search | 束搜索 | 保留若干高概率序列候选进行搜索的解码方法。 |  |  |
| Speculative Decoding | 推测解码 | 用小模型/草稿模型先预测，再由大模型验证，以提高推理速度。 |  |  |
| RL — Reinforcement Learning | 强化学习 | 通过奖励信号学习行为策略。 |  |  |
| Reward Model | 奖励模型 | 对候选输出质量/偏好打分，用于 RLHF 等。 |  |  |
| Policy Model | 策略模型 | 强化学习中根据状态选择动作的模型。 |  |  |
| Synthetic Data | 合成数据 | 由模型、程序或仿真自动生成的训练/评测数据。 |  |  |
| Data Flywheel | 数据飞轮 | 产品使用→产生反馈/数据→提升模型→提升产品→产生更多数据的循环。 |  |  |
| Curriculum Learning | 课程学习 | 按难度或能力阶段组织训练数据，让模型循序学习。 |  |  |
| Continual Learning | 持续学习 | 模型在部署/长期过程中持续吸收新知识与经验，同时尽量避免遗忘。 |  |  |
| Catastrophic Forgetting | 灾难性遗忘 | 模型学习新任务后显著丢失旧能力的现象。 |  |  |
| Self-Improvement | 自我改进 | AI 利用自身生成、评估、研究或数据生产能力提升后续系统。 |  |  |
| Recursive Self-Improvement | 递归自我改进 | 系统改进自身能力后，改进后的系统继续加速下一轮改进的理论概念。 |  |  |
| World Model | 世界模型 | 对环境状态、变化规律和行动后果进行内部建模的模型/系统概念。 |  |  |
| Embodied AI | 具身智能 | AI 通过机器人/设备在物理世界中感知、决策、行动并学习。 |  |  |
| Digital Twin | 数字孪生 | 现实对象/系统在数字环境中的动态映射，可用于仿真与 Agent 控制。 |  |  |
| Simulation | 仿真 | 在虚拟环境中模拟真实系统，用于训练、测试或决策。 |  |  |
| Scaling Laws | 缩放定律 | 模型规模、数据、计算量与性能之间的经验规律。 |  |  |
| Compute-optimal Training | 计算最优训练 | 在给定计算预算下平衡模型参数与训练数据以获得更高性能。 |  |  |
| Emergent Capability | 涌现能力 | 模型规模/训练达到一定程度后表现出的新能力；具体“涌现”定义在研究中有争议。 |  |  |
| Capability Overhang | 能力悬置 | 模型已有能力未被产品、提示、工具或评测充分激发/发现。 |  |  |
| RLVR — Reinforcement Learning with Verifiable Rewards | 基于可验证奖励的强化学习 | 用答案匹配、测试通过或其他可验证结果构造奖励。 | 核验器的可靠性影响训练信号质量。 | ★ |
| GRPO — Group Relative Policy Optimization | 组相对策略优化 | 对同一输入采样一组响应，按组内相对奖励估计优势并更新策略。 | 可以与可验证奖励组合。 |  |
| Process Reward / Outcome Reward | 过程奖励 / 结果奖励 | 过程奖励评价中间步骤，结果奖励评价最终答案或任务结果。 |  |  |
| RSI — Recursive Self-Improvement | 递归自我改进 | 系统改进自身的模型、策略或 Harness 后，由改进后的系统参与下一轮自我改进。 | 需说明改进对象、下一轮如何接手及如何验证收益。参见 [RSI 专题](codex-news/2026-09-08-rsi-research-acceleration.md)。 | ★ |
| Prefill / Decode | 预填充 / 解码 | Prefill 处理输入并建立 KV 状态，Decode 利用已有状态逐步生成输出。 |  |  |
| Continuous Batching | 连续批处理 | 在生成过程中动态加入新请求并移出已完成请求。 | 用于提高推理设备利用率。 |  |
| TTFT — Time to First Token | 首 Token 延迟 | 从提交请求到收到第一个输出 Token 的时间。 | 受排队、前缀复用和预填充等环节影响。 |  |

## 10. 行业常见产品/框架/模型命名与易误用词

| **English / Acronym** | **中文** | **定义** | **使用边界** | **★** |
| --- | --- | --- | --- | --- |
| Sol | Sol（产品/模型档位名） | 某些 AI 产品中用于区分模型或推理配置的命名；不是全行业统一技术术语。 | 单独使用时含义不明确，通常需要同时注明厂商和版本，例如 GPT-5.6 Sol。 | ★ |
| Terra / Luna | Terra / Luna（产品/模型档位名） | 与 Sol 类似，属于具体产品体系内的模型/能力档位命名时，应以对应厂商文档为准。 |  |  |
| Model Tier | 模型档位 | 同一产品内按能力、速度、成本区分的模型层级。 |  |  |
| Reasoning Tier | 推理档位 | 同一模型使用不同推理预算/强度的配置。 |  |  |
| Plugin vs Tool | 插件 vs 工具 | Plugin 是宿主扩展形态；Tool 是模型可调用的动作能力。 | 一个 Plugin 可以暴露多个 Tools。 | ★ |
| Tool vs Skill | 工具 vs 技能 | Tool 偏执行接口；Skill 偏领域方法、说明、脚本和资源集合。 |  |  |
| MCP vs API | MCP vs API | API 是具体软件接口；MCP 是让 AI 客户端标准化发现/调用外部能力的协议层。 |  |  |
| Agent vs Workflow | Agent vs 工作流 | Agent 动态决定下一步；Workflow 更多由预定义流程控制。 |  |  |
| RAG vs Fine-tuning | RAG vs 微调 | RAG 运行时取外部知识；微调修改模型权重/行为。 |  |  |
| RAG vs Memory | RAG vs 记忆 | RAG 检索知识；Memory 保存并恢复任务/用户/经验状态。 |  |  |
| Context vs Memory | 上下文 vs 记忆 | Context 是这次调用模型可见内容；Memory 是可持久化并在需要时重新注入 Context 的信息。 |  |  |
| KV Cache vs Prompt Cache | KV Cache vs 提示缓存 | KV Cache 描述缓存的注意力键和值；Prompt/Prefix Cache 描述相同输入前缀计算结果的跨请求复用。 |  |  |
| Function Calling vs API Call | 函数调用 vs API 调用 | Function Calling 通常由模型生成结构化调用意图，实际 API 请求由宿主程序执行。 |  |  |
| Langchat Tool | Langchat Tool（常见误写） | 行业中更常见的名称是 LangChain Tool；Langchat 也可能是特定产品名或拼写错误。 | 使用前需结合来源确认具体含义。 |  |
| Karpathy | Karpathy（Andrej Karpathy） | AI 研究者与工程师；在大模型、自动驾驶、神经网络教育与 AI 编程实践等语境中，常用其姓名指代其观点、课程、方法或相关项目。 | 原写法 “Kappay” 应更正为 “Karpathy”；它是人名，并非 Kappa。 | ★ |
| RCA | 根因分析 | 不是 AI 专属词，但在 Agent 工程里非常常见，用来要求 Agent 不只修复表象，还要给根因证据。 |  |  |

## 11. AI 工程发展脉络：从 Prompt 到 Loop

| 阶段 | 中文 | 核心对象 | 关注问题 | 关键指标 |
| --- | --- | --- | --- | --- |
| Prompt Engineering | 提示词工程 | 优化一次指令 | 指令的表达与约束 | 单轮质量 |
| Context Engineering | 上下文工程 | 优化模型看到的信息 | 上下文的选择与组织 | 相关性、完整性、token 效率 |
| RAG / Memory | 检索与记忆 | 补充外部知识和长期状态 | 信息来源与状态保留 | 召回、事实性、持续性 |
| Tool / MCP / Skill | 能力接入 | 让模型能行动并掌握专业方法 | 执行能力与方法复用 | 工具成功率、权限、可组合性 |
| Harness Engineering | 支架工程 | 让 Agent 执行、恢复和验证过程可靠 | 模型运行环境的工程约束 | 可靠性、测试、日志、权限 |
| Loop Engineering | 循环工程 | 让 Agent 自动反复完成目标 | 持续执行、验证与停止机制 | 停止条件、验证、重试、状态、成本 |
| Agent Factory / AI-native SDLC | AI 原生交付系统 | 多 Agent + Pipeline + Governance | 规模化任务交付 | 吞吐、质量、成本、审计 |

## 12. 梁文锋公开交流中的 AGI 阶梯路线（2026 年公开报道整理）

**口径说明：**公开报道存在两种计数方式：从语言模型开始计算时为六阶；将语言模型视为前置基础、从 CoT 开始计算时为五阶。下表采用六阶口径。

| 阶梯 | English | 中文 | 核心含义 | 阶段判断 |
| --- | --- | --- | --- | --- |
| 1 | Language Model | 语言模型 | 基础语言能力与知识表示 | 前置基础 |
| 2 | CoT — Chain of Thought | 思维链 | 通过推理提升智能上限 | 报道中称前一阶段重点 |
| 3 | Agent | 智能体 | 从回答问题扩展到调用工具、执行任务 | 2026 年重点；优先 Coding/General Agent |
| 4 | Continual Learning | 持续学习 | 像员工一样在长期工作中积累经验，而非每次都靠完整上下文 | 被视为关键瓶颈 |
| 5 | Self-Iteration / AI accelerates AI R&D | 自我迭代 / AI 加速 AI 研发 | AI 参与研发下一代 AI，形成渐进式加速 | 接近渐进奇点概念 |
| 6 | Embodied Intelligence | 具身智能 | 把智能扩展到物理世界的感知与行动 | 更后期阶段 |

按照该阶梯路线，Agent 之后的关键阶段是 Continual Learning，随后是 AI 参与并加速下一代 AI 的研发，最终延伸至具身智能。

## 13. 工程讨论中的常用表述

01. AI 系统可以按 Model、Context、Tool、Harness 和 Eval 五个层面进行分析。

02. LLM 是推理组件，Agent 是包含模型、工具、状态和执行机制的完整系统。

03. 可验证的 Done Condition 是判断 Agent 是否完成任务的基础。

04. 长任务的主要工程难点包括状态持久化、失败恢复和结果验证。

05. 由信息选择或组织不当引起的问题通常属于 Context Engineering 范畴，仅调整 Prompt 可能无法解决。

06. 对更新频繁的知识，RAG 或 Tool Grounding 通常比将知识写入模型权重更便于维护。

07. Function Calling 由模型生成结构化调用意图，权限控制和实际执行仍由宿主系统负责。

08. MCP 提供工具和资源的标准化接入方式，但不保证工具质量、权限设计或业务语义正确。

09. Skill 用于组织领域流程、脚本和资源，Tool 用于提供可执行接口。

10. 生产环境中的 Agent 需要具备可重复、可验证、可观测和可恢复等特性。

11. 多 Agent 架构适用于可独立拆分且通信成本可控的任务。

12. Planner 与 Executor 分离有助于减少执行过程中目标变化造成的偏移。

13. Reviewer 与 Coder 解耦可以降低同源偏差。

14. 能够使用确定性测试验证的结果，不宜只依赖 LLM-as-a-Judge。

15. Agent 自验证可作为初步检查，最终结果仍需要外部 verifier 或真实环境反馈。

16. 完整的 RCA 包括触发条件、根因、修复措施、回归验证和预防机制。

17. Worktree 可隔离并行任务，避免多个 Agent 修改同一工作区。

18. Prompt、Context、Harness 和 Loop 反映了 AI 工程从指令设计向系统运行机制扩展的过程。

19. Loop Engineering 涵盖重试条件、验证方法、状态管理和停止规则。

20. Agent 自治程度提高时，权限控制、预算、审计和治理要求也会相应增加。

21. 模型评估除 benchmark 外，还应包含任务成功率、重试率、人工接管率和单任务成本。

22. 模型选型通常需要综合考虑能力、成本和延迟。

23. 混合模型架构可以由低成本模型处理路由和简单任务，由高推理模型处理规划、异常和高价值决策。

24. 会话质量下降可能与上下文装配、摘要和状态恢复有关，不能只根据缓存命中情况判断。

25. KV Cache 保存注意力计算状态，Prompt Cache 可复用相同请求前缀的 KV 状态，Memory 保存可再次调用的任务或用户信息。

26. Vibe Coding 适合快速原型，生产代码仍需要规范、测试、审查和维护边界。

27. 工程化 AI Coding 通常由 Agent 在 CI 和验收标准约束下完成开发与验证。

28. RAG 的效果通常受 chunking、retrieval、rerank 和数据时效性影响。

29. Observability 用于区分模型能力、工具、上下文和 Harness 引起的问题。

30. 术语的有效使用依赖于明确的定义、适用边界和上下文。

## 14. 关键术语依据与备注

| 主题 | 依据与说明 |
| --- | --- |
| 机器学习与神经网络 | [《动手学深度学习》](https://zh.d2l.ai/)涵盖线性模型、多层感知机、优化与注意力机制。 |
| Transformer / Softmax | [Attention Is All You Need](https://arxiv.org/abs/1706.03762) 第 3 节介绍了缩放点积注意力、多头注意力与输出层。 |
| Looped Transformer | [Universal Transformers](https://arxiv.org/abs/1807.03819) 和 [Looped Transformers as Programmable Computers](https://arxiv.org/abs/2301.13196) 讨论了共享参数的迭代计算。 |
| MCP | Model Context Protocol 官方文档将 MCP 定义为连接 AI 应用与外部系统的数据、工具和工作流的开放标准，并将 Server 能力分为 Prompts、Resources、Tools 等。 |
| Agent Skills | Anthropic Engineering 在 2025 年介绍了 Agent Skills：将 instructions、scripts、resources 组织成可发现、可动态加载的专业能力模块。 |
| A2A / Agent Card | [A2A 协议文档](https://a2a-protocol.org/latest/specification/)介绍了 Agent 发现、消息与任务。 |
| Graph-based Orchestration / Swarm / Agent Team | 参见 [LangGraph 编排示例](https://blog.langchain.com/langgraph-multi-agent-workflows/)、[OpenAI Swarm](https://github.com/openai/swarm)与 [Claude Code Agent Teams](https://code.claude.com/docs/en/agent-teams)。 |
| CRAG / Self-RAG | 参见 [CRAG](https://arxiv.org/abs/2401.15884)和 [Self-RAG](https://arxiv.org/abs/2310.11511)原始论文。 |
| Task Time Horizon | [METR 的长任务评测](https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/)以人类用时标定任务长度。 |
| RLVR / GRPO | [DeepSeek-R1](https://arxiv.org/abs/2501.12948)展示了规则式可验证奖励与 GRPO 的一种组合。 |
| Function Calling / Tools | OpenAI API 文档说明，模型可以选择 function、custom、MCP 和内置工具，并使用 JSON Schema 描述参数。 |
| RAG | Lewis 等人在 2020 年发表的《Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks》是 RAG 的代表性论文。 |
| Loop Engineering | IBM Think 在 2026 年将其概括为设计 Agentic workflows 或 loops，使 Agent 能行动、观察、决策并持续迭代，直到满足目标。 |
| 梁文锋 AGI 阶梯 | 根据 2026 年 7 月多家媒体对投资者交流会内容的公开整理，核心顺序为语言模型→CoT→Agent→持续学习→自我迭代或 AI 加速 AI 研发→具身智能。不同报道对“5 阶/6 阶”的计数口径不同，正式信息应以 DeepSeek 后续发布的原文为准。 |

**版本说明：**AI 行业术语变化较快，尤其是模型档位、Agent 框架及插件或连接器名称。本文区分稳定的通用术语与产品特定名称；新出现的概念可能属于行业标准、论文术语、厂商命名或社区用语。
