# $\pi_{0.5}$: a Vision-Language-Action Model with Open-World Generalization
# $\pi_{0.5}$：具备开放世界泛化能力的视觉-语言-动作模型（中英文对照翻译稿）

- **论文原文 / Original Paper**：[arXiv:2504.16054](https://arxiv.org/abs/2504.16054)
- **本地原文 PDF / Local PDF**：`pi0.5_2504.16054.pdf`（已保存于同目录）
- **机构 / Affiliation**：Physical Intelligence
- **作者 / Authors**：Kevin Black, Noah Brown, James Darpinian, Karan Dhabalia, Danny Driess, Adnan Esmail, Michael Equi, Chelsea Finn, Niccolo Fusai, Manuel Y. Galliker, Dibya Ghosh, Lachy Groom, Karol Hausman, Brian Ichter, Szymon Jakubczak, Tim Jones, Liyiming Ke, Devin LeBlanc, Sergey Levine, Adrian Li-Bell, Mohith Mothukuri, Suraj Nair, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Laura Smith, Jost Tobias Springenberg, Kyle Stachowicz, James Tanner, Quan Vuong, Homer Walke, Anna Walling, Haohuan Wang, Lili Yu, Ury Zhilinsky
- **项目主页 / Project Blog**：https://pi.website/blog/pi05

---

## Abstract / 摘要

In order for robots to be useful, they must perform practically relevant tasks in the real world, outside of the lab. While vision-language-action (VLA) models have demonstrated impressive results for end-to-end robot control, it remains an open question how far such models can generalize in the wild. We describe $\pi_{0.5}$ , a new model based on $\pi_{0}$ that uses co-training on heterogeneous tasks to enable broad generalization. $\pi_{0.5}$ uses data from multiple robots, high-level semantic prediction, web data, and other sources to enable broadly generalizable real-world robotic manipulation. Our system uses a combination of co-training and hybrid multi-modal examples that combine image observations, language commands, object detections, semantic subtask prediction, and low-level actions. Our experiments show that this kind of knowledge transfer is essential for effective generalization, and we demonstrate for the first time that an end-to-end learning-enabled robotic system can perform long-horizon and dexterous manipulation skills, such as cleaning a kitchen or bedroom, in entirely new homes.

> **译文：** 要让机器人真正发挥实用价值，它们必须在实验室之外的真实世界中执行具有实际意义的任务。尽管视觉-语言-动作（VLA）模型在端到端机器人控制方面已展现出令人瞩目的成果，但这类模型在真实开放环境（in the wild）中究竟能泛化到何种程度仍是一个开放问题。本文提出了 $\pi_{0.5}$——一种基于 $\pi_0$ 的新模型，它通过在异构任务上进行协同训练（co-training）来实现广泛的泛化能力。$\pi_{0.5}$ 融合了来自多种机器人的数据、高层语义预测、互联网数据以及其他来源的数据，从而实现具备广泛泛化能力的真实世界机器人操作。我们的系统结合了协同训练与混合多模态样本，将图像观测、语言指令、目标检测、语义子任务预测与底层动作融为一体。实验表明，这种知识迁移对于实现有效泛化至关重要；我们首次展示了端到端学习型机器人系统能够在完全陌生的家庭环境中，执行诸如清理厨房或卧室等长时程、灵巧操作技能。


---

## 一、引言（I. Introduction）

**Fig. 2: $\pi_{0.5}$ cleaning a new kitchen. The robot is tasked with cleaning a kitchen in a home that was not in the training data. The model is given general tasks (close the cabinets, put the items in the drawer, wipe the spill, and put the dishes in the sink), which it performs by both predicting subtasks to accomplish (e.g., pick up the plate) and emitting low-level actions.**

> **图 2：** $\pi_{0.5}$ 正在清理一间全新的厨房。机器人被要求在训练数据中从未出现过的家庭厨房里执行清理任务。模型接收宏观任务指令（关闭橱柜、将物品放入抽屉、擦拭污渍、将餐具放入水槽），并通过同时预测待执行的子任务（如“拿起盘子”）与输出底层动作来完成任务。

Stuff your eyes with wonder… See the world. It’s more fantastic than any dream made or paid for in factories.

> **译文：** “让你的双眼盛满惊奇……去看看这个世界。它比任何工厂里制造或买来的梦境都要奇妙得多。”

Ray Bradbury, Fahrenheit 451

> **译文：** ——雷·布雷德伯里，《华氏 451 度》

Open-world generalization represents one of the biggest open problems in physical intelligence: embodied systems such as robotic arms, humanoids, and autonomous vehicles only truly become useful when they can leave the lab and handle the diverse situations and unexpected events that occur in the real world. Learning-based systems offer a path to enabling broad generalization, particularly with recent advances that have enabled scalable learning systems in domains ranging from natural language processing [79, 21, 10, 78] to computer vision [34, 66, 35, 43]. However, the diversity of situations that a robot might encounter in the real world requires more than just scale: we need to design training recipes that can provide the breadth of knowledge that will allow robots to generalize at many levels of abstraction. For example, if a mobile robot is asked to clean up a kitchen that it has never seen before, some behaviors generalize readily if they are well represented in the data with a sufficient range of scenes and objects (e.g., picking up a knife or plate), others might require adapting or modifying existing skills to use them in a new way or in a new sequence, and yet others might require understanding the semantics of the scene based on prior knowledge (e.g., which drawer to open, or which object on the counter is most likely to be a drying rack). How can we structure a training recipe for a robotic learning system that can enable this kind of flexible generalization?

> **译文：** 开放世界泛化（open-world generalization）是物理智能领域最大的开放性难题之一：机械臂、人形机器人和自动驾驶汽车等具身系统，只有离开实验室、能够处理真实世界中千变万化的情境与突发状况，才能真正产生实用价值。基于学习的系统为实现广泛泛化提供了一条可行路径，尤其是近年来推动自然语言处理 [79, 21, 10, 78] 与计算机视觉 [34, 66, 35, 43] 实现可扩展学习的重大进展。然而，机器人在真实世界中可能遭遇的情境多样性，远非单纯扩大规模就能解决：我们需要设计能够提供广博知识的训练配方，使机器人能够在多个抽象层级上进行泛化。例如，当一台移动机器人被要求清理一间从未见过的厨房时，某些行为只要在覆盖足够多场景与物体的数据中得到充分体现就较易泛化（如拿起餐刀或盘子）；另一些行为则可能需要调整或改造现有技能，以新的方式或新的顺序加以运用；还有些行为则必须基于先验知识理解场景语义（如判断应打开哪个抽屉，或台面上哪件物体最可能是沥水架）。我们该如何构建机器人学习系统的训练配方，才能促成这种灵活的泛化能力？

A person can draw on a lifetime of experience to synthesize appropriate solutions to each of these challenges. Not all of this experience is firsthand, and not all of it comes from rote practice – for example, we might use facts that we were told by others or read in a book, together with bits of insight from other tasks we have performed in different contexts, combined with direct experience in the target domain. Analogously, we might hypothesize that generalizable robotic learning systems must be able to transfer experience and knowledge from a variety of information sources. Some of these sources are firsthand experience with direct relevance to the task at hand, some require transfer from other robot embodiments, environments, or domains, and some represent entirely different data types, such as verbal instructions, perceptual tasks based on web data, or prediction of high-level semantic commands. The heterogeneity of these different sources of data present a major obstacle, but fortunately recent advances in vision-language-action (VLA) models provide us with a toolkit that can make this possible: by casting different modalities into the same sequence modeling framework, VLAs can be adapted to train on robot data, language data, computer vision tasks, and combinations of the above.

> **译文：** 人类可以调动毕生积累的经验，为上述每一类挑战综合出恰当的解决方案。这些经验并非全部来自亲身经历，也并非全部源于机械重复的练习——例如，我们可能会将从他人处听来或书本上读到的事实、在其他情境下执行不同任务时获得的点滴洞见，与目标领域的直接经验结合起来。类比而言，我们推测具备泛化能力的机器人学习系统也必须能够从多种信息源迁移经验与知识：其中一部分是与当前任务直接相关的一手经验，一部分需要从其他机器人本体、环境或领域迁移而来，还有一些则属于完全不同的数据类型，例如口头指令、基于互联网数据的感知任务或高层语义指令预测。这些数据源的异构性构成了重大障碍，但幸运的是，视觉-语言-动作（VLA）模型的最新进展为我们提供了破局工具：通过将不同模态统一映射到同一个序列建模框架中，VLA 可以灵活地同时在机器人数据、语言数据、计算机视觉任务以及它们的组合上进行训练。

In this paper, we leverage this observation to design a co-training framework for VLAs that can utilize heterogeneous and diverse knowledge sources to enable broad generalization. Building on the $\pi_{0}$ VLA, we propose to include a range of different data sources to create the $\pi_{0.5}$ model (“pi oh five”), which can control mobile manipulators to perform a variety of household tasks even in homes that were never seen during training. $\pi_{0.5}$ draws on experience from many sources: in addition to a medium-sized dataset collected directly with mobile manipulators in a variety of real homes (about 400 hours), $\pi_{0.5}$ uses data from other non-mobile robots, data of related tasks collected under laboratory conditions, training examples that require predicting “high-level” semantic tasks based on robot observation, verbal language instructions provided to the robot by human supervisors, and a variety of multi-modal examples created from web data, such as image captioning, question answering, and object localization (see Figure ). The overwhelming majority of training examples provided to $\pi_{0.5}$ (97.6% during the first training phase) do not come from mobile manipulators performing household tasks, but from these other sources, such as other robots or data from the web. Nonetheless, $\pi_{0.5}$ is able to control mobile manipulators in entirely new homes not seen during training, perform intricate tasks such as hanging up towels or making beds, and can carry out long-horizon manipulation skills 10 to 15 minutes in length, cleaning an entire kitchen or bedroom based on only a high-level prompt.

> **译文：** 本文正是利用这一洞见，设计了一套面向 VLA 的协同训练框架，能够利用异构、多样的知识源实现广泛泛化。在 $\pi_0$ VLA 的基础上，我们引入多种不同数据源，构建了 $\pi_{0.5}$（读作“pi oh five”）模型，使其能够控制移动操作机器人在训练阶段从未见过的真实家庭中执行各类家务任务。$\pi_{0.5}$ 汲取了多源经验：除了直接在约 100 个真实家庭中用移动操作机器人采集的中等规模数据集（约 400 小时）外，$\pi_{0.5}$ 还整合了其他非移动机器人的数据、实验室条件下采集的相关任务数据、基于机器人观测预测“高层”语义任务的训练样本、由人类监督员向机器人下达的口头语言指令，以及由互联网数据构建的多种多模态任务（如图像描述、视觉问答和目标定位，见图 1）。提供给 $\pi_{0.5}$ 的绝大多数训练样本（第一训练阶段高达 97.6%）并非来自执行家务任务的移动操作机器人，而是来自上述其他来源（如其他机器人或互联网数据）。尽管如此，$\pi_{0.5}$ 依然能够在训练中从未见过的全新家庭里控制移动操作机器人，完成挂毛巾、整理床铺等精细任务，并且仅凭一条高层提示词，就能持续 10 至 15 分钟完成清理整间厨房或卧室的长时程操作。

The design of $\pi_{0.5}$ follows a simple hierarchical architecture: we first pre-train the model on the heterogeneous mixture of training tasks, and then fine-tune it specifically for mobile manipulation with both low-level action examples and high-level “semantic” actions, which correspond to predicting subtask labels such as “pick up the cutting board” or “rearrange the pillow.” At runtime, during each step of inference, the model first predicts the semantic subtask, inferring the behavior that is appropriate to perform next based on the task structure and the semantics of the scene, and then predicts the low-level robot action chunk based on this subtask. This simple architecture provides both the ability to reason about long-horizon multi-stage tasks and the ability to leverage different sources of knowledge for the two levels: the low-level action inference procedure readily benefits from action data collected by other robots, including simpler static robots in other environments, while the high-level inference procedure benefits from semantic examples from the web, high-level annotation prediction, and even verbal commands that can be provided to the robot by human “supervisors” that walk the robot through complex tasks step by step, instructing it (much like how they might instruct a person) on the appropriate subtasks to perform to complete a complex task such as cleaning a room. We illustrate this design in Figure .

> **译文：** $\pi_{0.5}$ 采用简洁的分层架构设计：我们先在异构混合任务上对模型进行预训练，随后专门针对移动操作进行后训练微调，同时使用底层动作样本与高层“语义”动作（对应预测子任务标签，例如“拿起砧板”或“整理枕头”）。在运行时，每次推理步骤中，模型首先根据任务结构和场景语义预测下一步应当执行的语义子任务，然后再基于该子任务预测底层机器人动作分块。这一简洁架构兼具两大优势：既能对长时程多阶段任务进行推理，又能为两个层级分别借力不同知识源——底层动作推理可充分受益于其他机器人（包括其他环境中的简单固定式机械臂）采集的动作数据，而高层推理则受益于互联网语义样本、高层标注预测，乃至人类“监督员”像指导他人一样逐步引导机器人完成复杂任务（如打扫房间）时给出的口头指令。图 1 展示了这一架构设计。

Our central contribution is a system for training a highly generalizable VLA, $\pi_{0.5}$ , together with a proof of concept that generalization can emerge from this model when it is trained on appropriately diverse data. We provide a detailed empirical evaluation of both $\pi_{0.5}$ ’s generalization capabilities and the relevance of different co-training ingredients. To our knowledge, our work is the first to demonstrate an end-to-end learning-enabled robotic system that can perform long-horizon and dexterous manipulation skills, such as cleaning a kitchen or bedroom, in entirely new homes. Our experiments and comparisons further show that this is enabled by transferring knowledge from other robots, high-level semantic prediction, verbal language instruction from human supervisors, web data, and other sources.

> **译文：** 本文的核心贡献是提出了一套用于训练高泛化性 VLA（$\pi_{0.5}$）的完整系统，并提供了概念验证：当模型在恰当多样化的数据上训练时，开放世界泛化能力能够自然涌现。我们对 $\pi_{0.5}$ 的泛化能力以及各类协同训练要素的作用进行了详尽的实证评估。据我们所知，这是首个展示端到端学习型机器人系统能在完全陌生的真实家庭中完成清理厨房、卧室等长时程灵巧操作技能的工作。我们的实验与对比进一步证明，这种能力源于从其他机器人、高层语义预测、人类监督员口头语言指令以及互联网数据等多源渠道实现的有效知识迁移。


---

## 二、相关工作（II. Related Work）

Generalist robot manipulation policies. Recent works have demonstrated that broadening the training data distribution for robot manipulation policies from narrow, single-task datasets to diverse datasets that span many scenes and tasks [17, 25, 80, 63, 41, 6, 30, 67, 1] allows the resulting policies to not only solve a wider range of tasks out of the box, but also improves their ability to generalize to new scenes and tasks [9, 63, 62, 22]. Training such generalist policies requires new modeling approaches that can handle the scale and diversity of datasets that often span hundreds of different tasks and scenes. Vision-language-action models (VLAs) [23, 92, 42, 8, 83, 90, 55, 45, 3, 75, 64, 76, 84, 7, 37] offer an appealing solution: by fine-tuning pre-trained vision-language models for robot control, VLAs can leverage the semantic knowledge acquired from web-scale pretraining and bring it to bear on the robotics problem. When combined with highly expressive action decoding mechanisms like flow matching [8], diffusion [55, 84, 52], or advanced action tokenization schemes [64], VLAs can perform a wide range of complex manipulation tasks in the real world. However, despite impressive language following abilities, VLAs are still typically evaluated in environments that closely match their training data. While some studies suggest that simple skills like picking up objects or opening drawers can be made to generalize simply by collecting robot data in a broader set of environments [14, 67, 28, 49, 64], it is challenging to apply the same approach to more complex, long-horizon tasks like cleaning up a kitchen, where achieving broad coverage of plausible scenarios via brute-force scaling of robot data collection is infeasible. In our experiments, we evaluate $\pi_{0.5}$ in entirely new scenes, such as new kitchens and bedrooms that were not seen in training, showing that our VLA can generalize to entirely new scenes by leveraging not only direct first-hand experience on the target mobile manipulator platform, but also information from other data sources. These sources include data from other (non-mobile) robots, high-level semantic subtask prediction, and data from the web.

> **译文：** **通用机器人操作策略。** 近期研究表明，将机器人操作策略的训练数据分布从狭义单任务数据集拓展至涵盖众多场景与任务的多样化数据集 [17, 25, 80, 63, 41, 6, 30, 67, 1]，不仅能使策略开箱即用地解决更广泛的任务，还能提升其向新场景和新任务的泛化能力 [9, 63, 62, 22]。训练此类通用策略需要能够驾驭横跨数百种任务与场景的大规模多样化数据的新型建模方法。视觉-语言-动作模型（VLA）[23, 92, 42, 8, 83, 90, 55, 45, 3, 75, 64, 76, 84, 7, 37] 提供了一种极具吸引力的方案：通过对预训练视觉-语言模型进行微调以用于机器人控制，VLA 能够将互联网规模预训练学得的语义知识引入机器人领域。当与高表达力的动作解码机制——如流匹配 [8]、扩散模型 [55, 84, 52] 或先进的动作分词方案 [64]——结合时，VLA 能够在真实世界中胜任各类复杂操作任务。然而，尽管展现出出色的语言遵循能力，现有 VLA 通常仍只在与训练数据高度相似的环境中评估。尽管有研究表明，仅通过在更广泛环境中采集机器人数据即可让抓取物体、拉抽屉等简单技能实现泛化 [14, 67, 28, 49, 64]，但将同一暴力扩充数据思路套用到清理厨房这类复杂长时程任务上并不可行——通过纯粹堆砌机器人采集数据来覆盖所有可能场景在现实中难以实现。在我们的实验中，我们在训练时从未见过的全新厨房和卧室中评估 $\pi_{0.5}$，证明我们的 VLA 不仅借助目标移动操作平台的直接一手经验，还通过整合其他非移动机器人数据、高层语义子任务预测及互联网数据，成功泛化至全新场景。

**Fig. 3: Model overview. $\pi_{0.5}$ is trained in two stages. First, a pre-training stage combines all of the different data sources to produce an initial VLA with discrete tokens. This stage uses data from diverse robotic platforms, high-level semantic action prediction, and data from the web. Robotic data uses the FAST action tokenizer to represent actions as discrete tokens [64]. Second, a post-training stage specializes the model for low-level and high-level inferences for mobile manipulation, leveraging the most task-relevant data, including verbal instructions from human supervisors. This stage uses flow matching to represent the action distribution, enabling efficient real-time inference and the ability to represent fine-grained continuous action sequences. At inference time, the model first infers a high-level subtask, and then predicts the actions based on this subtask.**

> **图 3：** 模型概览。$\pi_{0.5}$ 分两阶段训练。第一阶段为预训练阶段，融合全部数据源，以离散 token 形式训练初始 VLA；该阶段使用来自多种机器人平台的数据、高层语义动作预测以及互联网数据，其中机器人动作采用 FAST 动作分词器表示为离散 token [64]。第二阶段为后训练阶段，利用任务相关性最高的数据（包括人类监督员的口头指令）将模型专精于移动操作的底层与高层推理；该阶段引入流匹配来表征动作分布，以实现高效实时推理并表达细粒度连续动作序列。推理时，模型先推断高层子任务，再基于该子任务预测底层动作。

Non-robot data co-training. A number of prior works have sought to use diverse non-robot data to improve the generalization of robot policies. Prior methods have explored initializing vision encoders from computer vision datasets [85, 58, 57, 18], or leveraging off-the-shelf task planners [38, 48, 73, 81]. VLA policies are typically initialized from a pre-trained vision-language model, which has been exposed to large amounts of internet vision and language data [23, 92, 42]. Notably, the VLA architecture is flexible and allows to map between input and output sequences of multi-modal vision, language, and action tokens. As such, VLAs broaden the design space of possible transfer approaches beyond simple weight initialization, by supporting the co-training of a single, unified architecture on not just robot action imitation data, but any dataset that interleaves one or multiple of the aforementioned modalities. Prior works have demonstrated that co-training VLAs with data mixtures used for VLM training [23, 92, 86] can improve their generalization ability, e.g., when interacting with new objects or unseen scene backgrounds. In this work, we go beyond VLM data co-training and design a system for co-training VLAs with a broader set of robotics-relevant supervision sources, including data from other robots, high-level semantic subtask predictions, and verbal language instructions. While multitask training and co-training are not new ideas, we show that the specific combination of data sources in our system enables mobile robots to perform complex and long-horizon behaviors in entirely new environments. We believe that this level of generalization, particularly when accounting for the complexity of the tasks, goes significantly beyond the results demonstrated in prior works.

> **译文：** **非机器人数据协同训练。** 已有诸多研究尝试利用多样化的非机器人数据来提升机器人策略的泛化能力，例如使用计算机视觉数据集初始化视觉编码器 [85, 58, 57, 18]，或调用现成的任务规划器 [38, 48, 73, 81]。VLA 策略通常由接触过海量互联网视觉与语言数据的预训练视觉-语言模型初始化 [23, 92, 42]。值得注意的是，VLA 架构十分灵活，能够在多模态视觉、语言和动作 token 序列之间建立映射。因此，VLA 将迁移学习的设计空间从单纯的权重初始化拓展为：用单一统一架构不仅在机器人动作模仿数据上协同训练，还可在任意交织上述一种或多种模态的数据集上协同训练。前人工作已证明，将 VLA 与 VLM 训练混合数据协同训练 [23, 92, 86] 可提升其泛化能力（例如面对新物体或未见场景背景时）。本文更进一步，超越单纯的 VLM 数据协同训练，设计了一套整合更广泛机器人相关监督信号的 VLA 协同训练系统，涵盖其他机器人数据、高层语义子任务预测及口头语言指令。虽然多任务训练与协同训练并非新概念，但我们证明了本系统中这一特定数据源组合能够使移动机器人在全新环境中执行复杂的长时程行为。考虑到任务本身的复杂度，我们认为这一泛化水准显著超越了此前的工作。

Robot reasoning and planning with language. A number of prior works have shown that augmenting end-to-end policies with high-level reasoning can significantly improve performance for long-horizon tasks [2, 36, 44, 74, 71, 4, 16, 11, 53, 88, 51, 59, 13, 70, 91, 65, 72, 47, 76, 89], particularly when high-level subtask inference can benefit from large pre-trained LLMs and VLMs. Our method also uses a two-stage inference procedure, where we first infer a high-level semantic subtask (e.g., “pick up the plate”), and then predict the action based on this subtask. Many prior methods have employed two separate models for this purpose, with a VLM predicting semantic steps and a separate low-level policy executing those steps [2, 71, 13, 24, 70, 72, 47]. Our method uses the same exact model for both high-level and low-level inference, in a recipe that more closely resembles chain-of-thought [82] or test-time compute [39] methods, though unlike embodied chain-of-thought methods [88, 46, 61], the high-level inference process still runs at a lower frequency than low-level action inference.

> **译文：** **基于语言的机器人推理与规划。** 多项先前研究表明，为端到端策略引入高层推理能够显著提升长时程任务的表现 [2, 36, 44, 74, 71, 4, 16, 11, 53, 88, 51, 59, 13, 70, 91, 65, 72, 47, 76, 89]，尤其当高层子任务推断可以借力大型预训练 LLM 和 VLM 时。我们的方法同样采用两阶段推理流程：先推断高层语义子任务（例如“拿起盘子”），再据此预测动作。许多先前方法为此采用两个独立模型，由一个 VLM 预测语义步骤、另一个独立底层策略执行动作 [2, 71, 13, 24, 70, 72, 47]。而我们的方法使用**完全相同的单一模型**同时完成高层与底层推理，这一范式更接近思维链（chain-of-thought）[82] 或测试时计算（test-time compute）[39] 方法；不过与具身思维链方法 [88, 46, 61] 不同的是，我们的高层推理仍以低于底层动作推理的频率运行。

Robotic learning systems with open-world generalization. While most robotic learning systems are evaluated in environments that closely match the training data, a number of prior works have explored broader open-world generalization. When the robot’s tasks are restricted to a more narrow set of basic primitives, such as picking up objects, methods that allow for task-specific assumptions (e.g., grasp prediction, or incorporating model-based planning and control) have been shown to generalize broadly, even to entirely new homes [40, 20, 60, 56, 29]. However, such methods do not readily generalize to the full range of possible tasks that a generalist robot might need to perform. More recently, large-scale datasets collected across many domains [41, 68, 63, 67, 14, 49] have been shown to enable generalization of simple but end-to-end learned tasks to new environments [33, 31, 67, 69, 26, 49, 28, 64]. However, the tasks in these demonstrations are still relatively simple, typically less than a minute in length and often with relatively low success rates. We show that $\pi_{0.5}$ can perform long, multi-stage tasks, such as putting all of the dishes in the sink or picking all of the clothing off the floor of a new bedroom, while generalizing to entirely new homes.

> **译文：** **具备开放世界泛化能力的机器人学习系统。** 尽管大多数机器人学习系统仍在与训练数据高度接近的环境中评测，已有部分研究探索了更广泛的开放世界泛化。当机器人任务局限于较窄的基础原语（如抓取物体）时，引入任务特定假设（如抓取预测或结合基于模型的规划与控制）的方法已被证明可以广泛泛化，甚至进入全新家庭 [40, 20, 60, 56, 29]，但此类方法难以推广到通用机器人所需的全部任务范围。近年来，跨多领域采集的大规模数据集 [41, 68, 63, 67, 14, 49] 已被证明能够让端到端学习的简单任务泛化至新环境 [33, 31, 67, 69, 26, 49, 28, 64]，但这些示范中的任务仍相对简单，通常时长不足一分钟且成功率较低。本文展示了 $\pi_{0.5}$ 能够泛化至完全陌生的家庭，并完成将所有餐具放入水槽、将新卧室地板上的全部衣物捡起等长时程多阶段任务。


---

## 三、预备知识（III. Preliminaries）

Vision-language-action models (VLAs) are typically trained via imitation learning on diverse robot demonstration datasets $\mathcal{D}$ , by maximizing the log-likelihood of an action $\mathbf{a}_{t}$ (or, more generally, an action chunk $\mathbf{a}_{t:t+H}$ ) given an observation $\mathbf{o}_{t}$ and a natural language task instruction $\ell$ : $\max_{\theta}\mathbb{E}_{(\mathbf{a}_{t:t+H},\mathbf{o}_{t},\ell)\sim\mathcal{D}}\log\big(\pi_{\theta}(\mathbf{a}_{t:t+H}|\mathbf{o}_{t},\ell)\big)$ . The observation typically contains one or more images $\mathbf{I}^{1}_{t},...,\mathbf{I}^{n}_{t}$ and proprioceptive state $\mathbf{q}_{t}$ , which captures the position of the robot’s joints. VLA architectures follow the design of modern language and vision-language models, with modality-specific tokenizers that map inputs and outputs to discrete (“hard”) or continuous (“soft”) token representations, and a large, auto-regressive transformer backbone that is trained to map from input to output tokens. The weights of these models are initialized from pre-trained vision-language models. By encoding policy inputs and outputs into tokenized representations, the imitation learning problem described above can be cast as a simple next-token-prediction problem over a sequence of observation, instruction and action tokens, and we can leverage the scalable tools of modern machine learning to optimize it. In practice, the choice of tokenizers for image and text inputs follows those of modern vision-language models. For actions, prior work has developed effective, compression-based tokenization approaches [64], which we use in this work during pretraining. A number of recent VLA models have also proposed to represent the action distribution via diffusion [55, 84, 52] or flow matching [8], providing a more expressive representation over continuous-valued action chunks. During the post-training phase of our model, we will build on the design of the $\pi_{0}$ model [8], which represents the action distribution via flow matching. In this design, the tokens corresponding to actions receive the partially denoised actions from the previous step of flow matching as input, and output the flow matching vector field. These tokens also use a different set of model weights, which we refer to as an “action expert,” analogously to a mixture of experts architecture. This action expert can specialize to flow matching-based action generation, and can be significantly smaller than the rest of the LLM backbone.

> **译文：** 视觉-语言-动作模型（VLA）通常通过在多样化机器人示教数据集 $\mathcal{D}$ 上进行模仿学习来训练，即最大化在给定观测 $\mathbf{o}_t$ 和自然语言任务指令 $\ell$ 条件下动作 $\mathbf{a}_t$（或更一般地，动作分块 $\mathbf{a}_{t:t+H}$）的对数似然：$\max_{\theta}\mathbb{E}_{(\mathbf{a}_{t:t+H},\mathbf{o}_t,\ell)\sim\mathcal{D}}\log\big(\pi_{\theta}(\mathbf{a}_{t:t+H}|\mathbf{o}_t,\ell)\big)$。观测通常包含一张或多张图像 $\mathbf{I}^1_t,...,\mathbf{I}^n_t$ 以及记录机器人关节位置的本体感知状态 $\mathbf{q}_t$。VLA 架构遵循现代语言与视觉-语言模型的设计范式，利用模态特定的分词器将输入输出映射为离散（“硬”）或连续（“软”）token 表征，再由大型自回归 Transformer 主干网络完成输入到输出 token 的映射，其权重通常由预训练视觉-语言模型初始化。通过将策略输入输出编码为 token 化表征，上述模仿学习问题可转化为在观测、指令与动作 token 序列上的标准下一 token 预测问题，从而直接借力现代机器学习的可扩展优化工具。在实践中，图像与文本分词器沿用现代 VLM 的设计；对于动作，前人工作已开发出高效的基于压缩的分词方案 [64]，我们在预训练阶段即采用该方法。近期多个 VLA 模型亦提出使用扩散模型 [55, 84, 52] 或流匹配 [8] 来表征动作分布，以提供对连续动作分块更强的表达力。在本模型的后训练阶段，我们沿用 $\pi_0$ 模型 [8] 的设计，通过流匹配表征动作分布：对应动作的 token 接收上一步流匹配的部分去噪动作作为输入，输出流匹配向量场，并使用一套独立权重——称为“动作专家（action expert）”，类似于混合专家架构。该动作专家可专注于基于流匹配的动作生成，且参数量可远小于其余 LLM 主干网络。


---

## 四、$\pi_{0.5}$ 模型与训练配方（IV. The $\pi_{0.5}$ Model and Training Recipe）

We provide an overview of the $\pi_{0.5}$ model and training recipe in Figure 3. The model weights are initialized from a standard VLM trained on data from the web, and training then proceeds in two stages: a pre-training stage intended to adapt the model to diverse robotic tasks, and a post-training stage intended to specialize it to mobile manipulation and equip it with the mechanisms for efficient test-time inference. During pre-training, all tasks, including tasks with robot actions, are represented with discrete tokens, which leads to simple, scalable, and efficient training [64]. During post-training, we adapt the model to also have an action expert, as with $\pi_{0}$ , in order to both represent actions with finer granularity and enable more compute-efficient inference for real-time control. At inference-time, the model first produces a high-level subtask for the robot to perform and then, conditioned on this subtask, predicts the low-level actions via the action expert. We describe the model architecture below, followed by a description of each of the phases and their corresponding training tasks.

> **译文：** 图 3 给出了 $\pi_{0.5}$ 模型及训练配方概览。模型权重从在互联网数据上训练的标准 VLM 初始化，随后分两个阶段训练：预训练阶段旨在使模型适配多样化的机器人任务，后训练阶段旨在使其专精于移动操作并配备高效测试时推理机制。在预训练阶段，所有任务（包括含机器人动作的任务）均以离散 token 表示，从而实现简洁、可扩展且高效的训练 [64]。在后训练阶段，我们像 $\pi_0$ 一样为模型增配动作专家，既能以更精细的粒度表征动作，又能为实时控制提供更高算力效率的推理。在推理阶段，模型首先生成机器人待执行的高层子任务，随后以该子任务为条件，通过动作专家预测底层动作。下文先介绍模型架构，再依次阐述各训练阶段及其对应任务。


### 四-A、$\pi_{0.5}$ 架构（IV-A. The $\pi_{0.5}$ architecture）

The $\pi_{0.5}$ architecture can flexibly represent both action chunk distributions and tokenized text outputs, with the latter used both for co-training tasks (e.g., question-answering) and for outputting high-level subtask predictions during hierarchical inference. The distribution captured by the model can be written as $\pi_{\theta}(\mathbf{a}_{t:t+H},\hat{\ell}|\mathbf{o}_{t},\ell)$ , where $\mathbf{o}_{t}=[\mathbf{I}^{1}_{t},...,\mathbf{I}^{n}_{t},\mathbf{q}_{t}]$ consists of the images from all of the cameras and the robot’s configuration (joint angles, gripper pose, torso lift pose, and base velocity), $\ell$ is the overall task prompt (e.g., “put away the dishes”), $\hat{\ell}$ represents the model’s (tokenized) textual output, which could be either a predicted high-level subtask (e.g., “pick up the plate”) or the answer to a vision-language prompt in web data, and $\mathbf{a}_{t:t+H}$ is a predicted action chunk. We decompose the distribution as

> **译文：** $\pi_{0.5}$ 架构能够灵活地同时表征动作分块分布与 token 化文本输出，后者既用于协同训练任务（如视觉问答），也用于在分层推理中输出高层子任务预测。模型所建模的联合分布可写为 $\pi_{\theta}(\mathbf{a}_{t:t+H},\hat{\ell}|\mathbf{o}_t,\ell)$，其中 $\mathbf{o}_t=[\mathbf{I}^1_t,...,\mathbf{I}^n_t,\mathbf{q}_t]$ 包含所有相机的图像与机器人构型（关节角度、夹爪姿态、躯干升降位置和底盘速度），$\ell$ 为顶层任务提示（如“把餐具收起来”），$\hat{\ell}$ 为模型的（token 化）文本输出（既可以是预测的高层子任务如“拿起盘子”，也可以是互联网数据中视觉-语言提示的回答），$\mathbf{a}_{t:t+H}$ 为预测的动作分块。我们将该联合分布分解为：

$$\pi_{\theta}(\mathbf{a}_{t:t+H},\hat{\ell}|\mathbf{o}_t,\ell) = \pi_{\theta}(\mathbf{a}_{t:t+H}|\mathbf{o}_t,\hat{\ell})\pi_{\theta}(\hat{\ell}|\mathbf{o}_t,\ell),$$

where the action distribution does not depend on $\ell$ , only on $\hat{\ell}$ . Thus, high-level inference captures $\pi_{\theta}(\hat{\ell}|\mathbf{o}_{t},\ell)$ , and low-level inference captures $\pi_{\theta}(\mathbf{a}_{t:t+H}|\mathbf{o}_{t},\hat{\ell})$ , with both distributions represented by the same model.

> **译文：** 其中动作分布不直接依赖 $\ell$，而仅依赖于 $\hat{\ell}$。由此，高层推理对应 $\pi_{\theta}(\hat{\ell}|\mathbf{o}_t,\ell)$，底层推理对应 $\pi_{\theta}(\mathbf{a}_{t:t+H}|\mathbf{o}_t,\hat{\ell})$，且两个分布均由同一个模型表示。

The model corresponds to a transformer that takes in $N$ multimodal input tokens $x_{1:N}$ (we use the term token loosely here, referring to both discretized and continuous inputs) and produces a sequence of multimodal outputs $y_{1:N}$ , which we can write as $y_{1:N}=f\big(x_{1:N},A(x_{1:N}),\rho(x_{1:N})\big)$ . Each $x_{i}$ can be a text token ( $x_{i}^{w}\in\mathbb{N}$ ), an image patch ( $x_{i}^{I}\in\mathbb{R}^{p\times p\times 3}$ ), or an intermediate denoising value of a robot action in flow matching ( $x_{i}^{a}\in\mathbb{R}^{d}$ ). The observations $\mathbf{o}_{t}$ and $\ell$ form the prefix part of $x_{1:N}$ . Depending on the token type, as indicated by $\rho(x_{i})$ , each token can be processed not only by a different encoder, but also by different expert weights within the transformer. For example, image patches are fed through a vision encoder, and text tokens are embedded with an embedding matrix. Following $\pi_{0}$ [8], we linearly project action tokens $x_{i}^{a}$ into the transformer embedding space and use separate expert weights in the transformer to process the action tokens. The attention matrix $A(x_{1:N})\in[0,1]^{N\times N}$ indicates if a token can attend to another token. Compared to standard causal attention in LLMs, image patch, textual prompt, and continuous action tokens use bidirectional attention.

> **译文：** 该模型是一个接收 $N$ 个多模态输入 token $x_{1:N}$（此处广义地用“token”指代离散和连续输入）并输出多模态序列 $y_{1:N}$ 的 Transformer，可记为 $y_{1:N}=f\big(x_{1:N},A(x_{1:N}),\rho(x_{1:N})\big)$。每个 $x_i$ 可以是文本 token（$x_i^w\in\mathbb{N}$）、图像块（$x_i^I\in\mathbb{R}^{p\times p\times 3}$），或是流匹配中机器人动作的中间去噪值（$x_i^a\in\mathbb{R}^d$）。观测 $\mathbf{o}_t$ 与 $\ell$ 构成 $x_{1:N}$ 的前缀部分。根据由 $\rho(x_i)$ 指示的 token 类型，每个 token 不仅交由不同的编码器处理，在 Transformer 内部也由不同的专家权重处理。例如，图像块送入视觉编码器，文本 token 通过嵌入矩阵嵌入；沿用 $\pi_0$ [8] 的做法，我们将动作 token $x_i^a$ 线性投影至 Transformer 嵌入空间，并在 Transformer 内使用独立专家权重处理动作 token。注意力矩阵 $A(x_{1:N})\in[0,1]^{N\times N}$ 指示任意两个 token 之间是否允许相互关注。与 LLM 标准的因果注意力相比，图像块、文本提示以及连续动作 token 均采用双向注意力。

As we want our model to output both text (to answer questions about the scene or to output next tasks to accomplish) and actions (to act in the world), the output of $f$ is split into text token logits and action output tokens, respectively $\big(y^{\ell}_{1:M},y^{a}_{1:H}\big)$ . The first $M$ correspond to text token logits that can be used to sample $\hat{\ell}$ and the later $H$ tokens are produced by a separate action expert, as in $\pi_{0}$ , and projected via a linear mapping to continuous outputs used to obtain $\mathbf{a}_{t:t+H}$ (see next section). Note that $M+H\leq N$ , i.e., not all outputs are associated with a loss. The robot proprioceptive state is discretized and input to the model as text tokens. More details about the architecture are in Appendix A-E.

> **译文：** 由于我们希望模型同时输出文本（用于回答场景问题或输出下一步子任务）和动作（用于与物理世界交互），$f$ 的输出被划分为文本 token logits 与动作输出 token 两部分，分别记为 $\big(y^{\ell}_{1:M}, y^a_{1:H}\big)$。前 $M$ 个对应文本 token logits，可用于采样 $\hat{\ell}$；后 $H$ 个 token 像 $\pi_0$ 一样由独立的动作专家生成，经线性映射投影为连续输出以得到 $\mathbf{a}_{t:t+H}$（见下一节）。注意 $M+H\leq N$，即并非所有输出都关联损失函数。机器人本体感知状态经离散化后作为文本 token 输入模型。更多架构细节见附录 A-E。


### 四-B、融合离散与连续动作表征（IV-B. Combining discrete & continuous action representations）

**Fig. 4: Examples from pre-training and post-training tasks. $\pi_{0.5}$ is pre-trained on data from mobile manipulators (MM), non-mobile robots in diverse environments (ME), and cross-embodiment data collected under laboratory conditions (CE), as well as high-level subtask prediction (HL), and multi-modal web data (WD). In a post-training phase, we additionally use verbal instructions (VI), and omit the laboratory cross-embodiment data (CE) to focus the model on mobile manipulation and diverse environments. The figure displays an exemplary subset of the tasks in each category.**

> **图 4：** 预训练与后训练任务示例。$\pi_{0.5}$ 在预训练阶段使用移动操作机器人数据（MM）、多环境非移动机器人数据（ME）、实验室跨本体数据（CE），以及高层子任务预测（HL）和多模态互联网数据（WD）。在后训练阶段，我们额外加入口头指令（VI），并移除实验室跨本体数据（CE），以使模型聚焦于移动操作与多样化家庭环境。图中展示了各类别下的代表性任务子集。

Similarly to $\pi_{0}$ , we use flow-matching [50] to predict continuous actions in the final model. Given $\mathbf{a}_{t:t+H}^{\tau,\omega}=\tau\mathbf{a}_{t:t+H}+(1-\tau)\omega$ , $\omega\sim\mathcal{N}(0,\mathbf{I})$ , where $\tau\in[0,1]$ is the flow matching time index, the model is trained to predict the flow vector field $\omega-\mathbf{a}_{t}$ . However, as shown in [64], VLA training can be much faster when actions are represented by discrete tokens, particularly when using a tokenization scheme that is efficient for compressing the action chunks (e.g., FAST). Unfortunately, such discrete representations are less well-suited for real-time inference, because they require expensive autoregressive decoding for inference [64]. Therefore, an ideal model design would train on discretized actions but still allow for use of flow matching to produce continuous actions at inference time.

> **译文：** 与 $\pi_0$ 类似，我们在最终模型中采用流匹配 [50] 预测连续动作。给定 $\mathbf{a}_{t:t+H}^{\tau,\omega}=\tau\mathbf{a}_{t:t+H}+(1-\tau)\omega$（其中 $\omega\sim\mathcal{N}(0,\mathbf{I})$，$\tau\in[0,1]$ 为流匹配时间索引），模型被训练去预测流向量场 $\omega-\mathbf{a}_t$。然而，正如 [64] 所示，当动作以离散 token 表示——特别是采用能够高效压缩动作分块的分词方案（如 FAST）时——VLA 的训练速度会快得多。遗憾的是，此类离散表征不太适合实时推理，因为推理时需要昂贵的自回归解码 [64]。因此，理想的模型设计应当在训练时利用离散动作的高效性，同时在推理时仍能通过流匹配生成连续动作。

Our model is therefore trained to predict actions both through autoregressive sampling of tokens (using the FAST tokenizer) and iterative integration of the flow field, combining the best of both worlds. We use the attention matrix to ensure that the different action representations do not attend to each other. Our model is optimized to minimize the combined loss

> **译文：** 为此，我们训练模型同时具备两种动作预测方式——通过自回归采样离散 token（使用 FAST 分词器）以及通过迭代积分流场生成连续动作，从而兼得二者之长。我们利用注意力掩码矩阵确保两种动作表征之间互不关注。模型优化如下联合损失函数：

$$\mathbb{E}_{\mathcal{D},\tau,\omega}\Big[ H\big(x_{1:M}, f^{\ell}_{\theta}(\mathbf{o}_t,\ell)\big) + \alpha \left\| \omega - \mathbf{a}_{t:t+H} - f^a_{\theta}(\mathbf{a}^{\tau,\omega}_{t:t+H}, \mathbf{o}_t, \ell) \right\|^2 \Big], \quad (1)$$

where $H(x_{1:M},y^{\ell}_{1:M})$ is the cross entropy loss between the text tokens and predicted logits (including the FAST encoded action tokens), $y^{a}_{1:H}=f^{a}_{\theta}(\mathbf{a}^{\tau,\omega}_{t:t+H},\mathbf{o}_{t},\ell)$ is the output from the (smaller) action expert, and $\alpha\in\mathbb{R}$ is a trade-off parameter. This scheme enables us to first pre-train our model as a standard VLM transformer model by mapping actions to text tokens ( $\alpha=0$ ), and then add additional action expert weights predicting continuous action tokens in a non-autoregressive fashion for fast inference in a post-training stage. We find that following this procedure, which is further explained below, leads to stable pre-training and excellent language following abilities of the VLA model. At inference time we then use standard autoregressive decoding for text tokens $\hat{\ell}$ followed by $10$ denoising steps, conditioned on text tokens, to produce actions $\mathbf{a}_{t:t+H}$ .

> **译文：** 其中 $H(x_{1:M}, y^{\ell}_{1:M})$ 为文本 token（含 FAST 编码的动作 token）与预测 logits 之间的交叉熵损失，$y^a_{1:H}=f^a_{\theta}(\mathbf{a}^{\tau,\omega}_{t:t+H},\mathbf{o}_t,\ell)$ 为（较小的）动作专家的输出，$\alpha\in\mathbb{R}$ 为权衡超参数。该方案使我们能够先将动作映射为文本 token，按标准 VLM Transformer 进行预训练（$\alpha=0$），再在后训练阶段引入额外动作专家权重，以非自回归方式预测连续动作 token 实现快速推理。我们发现，遵循下文详述的这一流程不仅预训练极为稳定，还赋予了 VLA 模型出色的语言遵循能力。在推理时，我们先使用标准自回归解码生成文本 token $\hat{\ell}$，再以该文本 token 为条件执行 10 步去噪积分生成动作 $\mathbf{a}_{t:t+H}$。


### 四-C、预训练（IV-C. Pre-training）

In the first training stage, $\pi_{0.5}$ is trained with a broad range of robot and non-robot data, which we summarize below and illustrate in Figure 4. It is trained as a standard auto-regressive transformer, performing next-token prediction of text, object locations, and FAST encoded action tokens.

> **译文：** 在第一训练阶段，$\pi_{0.5}$ 在涵盖广泛的机器人与非机器人数据上进行训练（下文汇总，示意图见图 4）。模型作为标准自回归 Transformer 训练，对文本、物体位置以及 FAST 编码的动作 token 执行下一 token 预测。

Diverse Mobile Manipulator data (MM). We use about 400 hours of data of mobile manipulators performing household tasks in about 100 different home environments, some of which are shown in Figure 7, using the robots in Section IV-E. This slice of the training set is the most directly relevant to our evaluation tasks, which consist of similar cleaning and tidying tasks in new, unseen, home environments.

> **译文：** **多样化移动操作机器人数据（MM）。** 我们使用约 400 小时的数据，由第 IV-E 节介绍的移动操作机器人在约 100 个不同家庭环境中执行家务任务采集而成（部分场景见图 7）。这部分训练集与我们的评估任务最为直接相关，后者同样是在未见过的全新家庭环境中执行类似的清理与整理任务。

Diverse Multi-Environment non-mobile robot data (ME). We also collected non-mobile robot data, either with a single arm or two arms, in a variety of home environments. These arms were fixed to surfaces or mounting platforms, and because they are significantly lighter and easier to transport, we were able to gather a more diverse dataset in a wider range of homes with them. However, this ME data comes from a different embodiment than the mobile robots.

> **译文：** **多样化多环境非移动机器人数据（ME）。** 我们还在各种家庭环境中采集了非移动机器人（单臂或双臂）的数据。这些机械臂固定在桌面或安装平台上，由于重量更轻、更易于搬运，我们得以借助它们在更广泛的家庭中收集到更加多样化的数据集。不过，这部分 ME 数据来自与移动机器人不同的机器人本体。

Cross-Embodiment laboratory data (CE). We collected data for a wide range of tasks (e.g., bussing a table, folding shirts) in the laboratory, with simpler tabletop environments and a variety of robot types. Some of these tasks are highly relevant to our evaluation (e.g., putting dishes in a bin), while others are not (e.g., grinding coffee beans). This data includes single-arm and dual-arm manipulators, and both static and mobile bases. We also include the open-source OXE dataset [15]. This dataset is an extended version of the dataset used by $\pi_{0}$ [8].

> **译文：** **实验室跨本体数据（CE）。** 我们在实验室较简单的桌面环境下，使用多种机器人类型采集了广泛任务（如清理餐桌、叠 T 恤）的数据。其中部分任务与我们的评测高度相关（如将餐具放入收餐箱），另一些则关联度较低（如磨咖啡豆）。该数据集涵盖单臂与双臂操作器以及固定式与移动式底盘，并包含开源的 OXE 数据集 [15]——整体上是 $\pi_0$ [8] 所用数据集的扩展版。

High-Level subtask prediction (HL). Breaking down high-level task commands such as “clean the bedroom” into shorter subtasks like “adjust the blanket” and “pick up pillow”, similar to chain-of-thought prompting for language models, can help a trained policy reason about the current scene and better determine the next action. For robot data in MM, ME, and CE where the task involves multiple subtasks, we manually annotate all data with semantic descriptions of the subtasks and train $\pi_{0.5}$ to jointly predict the subtask labels (as text) as well as the actions (conditioned on the subtask label) based on the current observation and high-level command. This naturally leads to a model that can act both as a high-level policy (outputting subtasks) and low-level policy that executes actions for these subtasks. We also label relevant bounding boxes shown in the current observation and train $\pi_{0.5}$ to predict them before predicting the subtask.

> **译文：** **高层子任务预测（HL）。** 将“打扫卧室”这类高层任务指令拆解为“整理毯子”、“拿起枕头”等较短子任务（类似语言模型的思维链提示），有助于策略对当前场景进行推理并更好地决定下一步动作。对于 MM、ME 和 CE 中涉及多步骤子任务的机器人数据，我们人工标注了所有子任务的语义描述，并训练 $\pi_{0.5}$ 基于当前观测与高层指令联合预测子任务标签（文本形式）及以子任务为条件的底层动作。这自然使得同一模型既可充当高层策略（输出子任务），又可充当执行这些子任务的底层策略。此外，我们还在当前观测中标注了相关物体的边界框（bounding boxes），并训练 $\pi_{0.5}$ 在预测子任务之前先预测这些边界框。

Multi-modal Web Data (WD). Finally we include a diverse set of web data involving image captioning (CapsFusion [87], COCO [12]), question answering (Cambrian-7M [77], PixMo [19], VQAv2 [32]), and object localization in pre-training. For object localization, we further extend the standard datasets with additional web data of indoor scenes and household objects with bounding box annotations.

> **译文：** **多模态互联网数据（WD）。** 最后，我们在预训练中纳入了多样化的互联网数据，涵盖图像描述（CapsFusion [87]、COCO [12]）、视觉问答（Cambrian-7M [77]、PixMo [19]、VQAv2 [32]）以及目标定位任务。在目标定位方面，我们进一步用带有边界框标注的室内场景与家居物品额外网络数据扩充了标准数据集。

For all action data, we train the model to predict target joint and end-effector poses. To differentiate the two, we add ‘ $<$ control_mode $>$ joint/end effector $<$ control_mode $>$ ’ to the text prompt. All action data is normalized to $[-1,1]$ using the 1% and 99% quantile of each action dimension of the individual dataset. We set the dimensionality of the action $\mathbf{a}$ to a fixed number to accommodate the largest action space among all the datasets. For robots with lower-dimensional configuration and action spaces, we zero-pad the action vectors.

> **译文：** 对于所有动作数据，我们均训练模型预测目标关节位姿和末端执行器位姿。为区分二者，我们在文本提示中加入 `<control_mode>joint/end effector<control_mode>` 标记。所有动作数据均按各自数据集每一动作维度的 1% 和 99% 分位数归一化至 $[-1, 1]$。我们将动作向量 $\mathbf{a}$ 的维度固定为所有数据集中最大动作空间的维度；对于构型与动作空间维度较低的机器人，则对动作向量进行零填充。


### 四-D、后训练（IV-D. Post-training）

After pre-training the model with discrete tokens for 280k gradient steps, we perform a second stage of training that we refer to as post-training. The purpose of this stage is to both specialize the model to our use-case (mobile manipulation in homes), and to add an action expert that can produce continuous action chunks via flow matching. This stage jointly trains with next-token prediction, to preserve text prediction capabilities, and flow matching for the action expert (which is initialized with random weights at the beginning of post-training). We optimize the objective in Equation (1), with $\alpha=10.0$ for 80k additional steps. The post-training action dataset consists of the MM and ME robot data, filtered down to successful episodes that are below a fixed length threshold. We include web data (WD) to preserve the model’s semantic and visual capabilities, and the slice of HL data corresponding to the multi-environment datasets. Additionally, to improve the model’s ability to predict appropriate high-level subtasks, we collect verbal instruction demonstrations (VI), which are constructed by expert users providing “language demonstrations,” selecting appropriate sub-task commands to command the robot to perform mobile manipulation tasks step by step. These examples are collected by “teleoperating” the robot in real time with language to perform tasks with the learned low level policy, essentially providing demonstrations of good high-level subtask outputs for a trained policy.

> **译文：** 在用离散 token 完成 280k 梯度步的预训练后，我们执行第二阶段训练，称为后训练。该阶段有两个目标：一是使模型专精于我们的目标应用场景（家庭移动操作），二是引入可通过流匹配生成连续动作分块的动作专家。该阶段联合优化下一 token 预测损失（以保留文本预测能力）和动作专家的流匹配损失（动作专家权重在后训练开始时随机初始化），按公式 (1) 取 $\alpha=10.0$ 再训练 80k 步。后训练的动作数据集由 MM 与 ME 机器人数据构成，并筛选保留时长低于固定阈值的成功回合。我们继续保留互联网数据（WD）以维持模型的语义与视觉能力，并保留与多环境数据集对应的 HL 数据子集。此外，为进一步提升模型预测恰当高层子任务的能力，我们采集了**口头指令示教数据（VI）**：由人类专家提供“语言示教”，实时选择恰当的子任务指令，通过已训练的底层策略以语言“遥操作”机器人逐步完成移动操作任务，从而为已训练策略提供高质量高层子任务输出的直接示教。

**Fig. 5: Robot system overview. We use two mobile manipulator platforms – each has four cameras (forward, backward, and both wrists), two 6 DoF arms with parallel jaw grippers, a mobile base, and a torso lift mechanism. The $\pi_{0.5}$ model controls the joints and grippers of each arm, base velocity, and the lift position, resulting in 18-19 DoF state and action spaces.**

> **图 5：** 机器人系统概览。我们使用了两种移动操作机器人平台——每种均配备 4 路相机（前视、后视及双腕相机）、两条带平行二指夹爪的 6 自由度机械臂、一个移动底盘以及一个躯干升降机构。$\pi_{0.5}$ 模型统一控制双臂关节与夹爪、底盘速度及升降位置，形成 18–19 自由度的状态与动作空间。


### 四-E、机器人系统细节（IV-E. Robot system details）

The robot systems used in our mobile manipulation experiments are illustrated in Figure 5. We conducted all of our experiments using two types of mobile manipulators. Both platforms are equipped with two 6 DoF arms with parallel jaw grippers and wrist-mounted monocular RGB cameras, a wheeled holonomic base, and a torso lift mechanism. The state and action spaces for the base correspond to linear (2D) and angular (1D) velocity, and the torso lift mechanism is either 1D (up/down) or 2D (up/down and forward/backward). In addition to the two wrist cameras, the robots have a forward and backward facing camera mounted between the arms. We use all four cameras for high-level inference, and the wrist and forward cameras for the low-level inference process. The total dimensionality of the state and action spaces is 18 or 19, depending on the platform.

> **译文：** 图 5 展示了移动操作实验所使用的机器人系统。我们全部实验均在两类移动操作机器人平台上开展。两种平台均配备两条带平行二指夹爪和腕部单目 RGB 相机的 6 自由度机械臂、一个轮式全向移动底盘，以及一套躯干升降机构。底盘的状态与动作空间对应二维线速度（2D）和一维角速度（1D）；躯干升降机构为 1 维（上下）或 2 维（上下与前后）。除两路腕部相机外，双臂之间还装有前向与后向相机。高层推理使用全部 4 路相机，底层推理使用双腕相机与前向相机。视平台而定，状态与动作空间的总维度为 18 或 19 维。

The control system is very simple: the $\pi_{0.5}$ model directly commands target poses for the arms, gripper, and torso lift, and the target base velocities at 50 Hz (with action chunking). These targets are tracked with simple PD controllers, without any additional trajectory planning or collision detection. All manipulation and navigation control is fully end-to-end.

> **译文：** 控制系统极为简洁：$\pi_{0.5}$ 模型以 50 Hz 的频率（配合动作分块）直接输出机械臂、夹爪和躯干升降的目标位姿以及底盘的目标速度，随后由简单的 PD 控制器跟踪执行，不依赖任何额外的轨迹规划或碰撞检测模块。所有操作与导航控制均为完全端到端实现。


---

## 五、实验评估（V. Experimental Evaluation）

**Fig. 6: Evaluation environments. We evaluate $\pi_{0.5}$ in entirely new kitchens and bedrooms that were not seen during training, with novel objects, backgrounds, and layouts. We use a set of mock rooms for controlled, reproducible quantitative comparisons (left) and real homes for a realistic final evaluation (right).**

> **图 6：** 评估环境。我们在训练期间从未见过的全新厨房与卧室中评估 $\pi_{0.5}$，这些环境具有全新的物体、背景与布局。我们使用一组模拟房间（左）进行受控、可复现的定量对比，并在真实家庭（右）中进行最贴近现实的最终评估。

The $\pi_{0.5}$ model is designed to generalize broadly to new environments. While it is common to evaluate VLAs in environments that match the training data, we conduct all of our experiments in novel environments that were not seen in training. For quantitative comparisons, we use a set of mock home environments to provide a controlled and reproducible setup, while the most realistic final evaluation is conducted in three real homes that were not part of the training set (see Figure 6). Our experiments focus on the following questions:

> **译文：** $\pi_{0.5}$ 模型专为广泛泛化至新环境而设计。与通常在与训练数据高度一致的环境中评估 VLA 不同，我们的全部实验均在训练时从未见过的全新环境中开展。为保证定量对比的受控性与可复现性，我们使用一组模拟家庭环境；同时在三处未纳入训练集的真实家庭中进行了最具现实意义的最终评估（见图 6）。实验围绕以下五个核心问题展开：

- 1. Can $\pi_{0.5}$ effectively generalize to complex multi-stage tasks in entirely new homes?

> **译文：** 1. $\pi_{0.5}$ 能否有效泛化至完全陌生的真实家庭中执行复杂多阶段任务？

- 2. How does the generalization of $\pi_{0.5}$ scale with the number of distinct environments in the training data?

> **译文：** 2. $\pi_{0.5}$ 的泛化能力如何随训练数据中不同环境数量的增加而扩展？

- 3. How do the individual co-training ingredients in the $\pi_{0.5}$ training mixture contribute to its final performance?

> **译文：** 3. $\pi_{0.5}$ 训练混合配方中的各个协同训练要素分别对其最终性能有多大贡献？

- 4. How does $\pi_{0.5}$ compare to the $\pi_{0}$ VLA?

> **译文：** 4. 与 $\pi_0$ VLA 相比，$\pi_{0.5}$ 表现如何？

- 5. How important is the high-level inference component of $\pi_{0.5}$ , and how does it compare to flat, low-level inference as well as oracle high-level baselines?

> **译文：** 5. $\pi_{0.5}$ 的高层推理模块有多重要？与无高层的扁平底层推理及理想高层基线相比表现如何？


### 五-A、$\pi_{0.5}$ 能否泛化到真实家庭？（V-A. Can $\pi_{0.5}$ generalize to real homes?）

**(a) Example rollouts. We visualize an exemplary $\pi_{0.5}$ episode for one task from each home. Top to bottom: putting items in a drawer in Home 1, followed by putting dishes in the sink in Home 2, and putting clothes in the laundry basket in Home 3. The human instruction for each is given on the left, and the high-level subtask prediction from $\pi_{0.5}$ is shown beneath each frame in blue.**

> **(a) 执行示例。** 我们可视化了 $\pi_{0.5}$ 在每个真实家庭中执行一项任务的典型回合。从上到下依次为：在家庭 1 中将物品放入抽屉、在家庭 2 中将餐具放入水槽、在家庭 3 中将衣物放入洗衣篮。左侧给出了人类指令，每帧下方蓝色文字为 $\pi_{0.5}$ 预测的高层子任务。

**(b) Quantitative evaluation. We show the task progress per task and environment averaged over 10 trials. We find that $\pi_{0.5}$ ’s performance in the mock evaluation setups is representative of its performance in real homes.**

> **(b) 定量评估。** 展示了各任务与各环境下 10 次试验的平均任务进度。结果显示，$\pi_{0.5}$ 在模拟评估环境中的表现能够准确反映其在真实家庭中的表现。

**Fig. 7: Evaluation in real homes. We evaluated $\pi_{0.5}$ in three kitchens and three bedrooms in real homes that were not seen during training. We evaluate the tasks ‘items in drawer’, ‘laundry basket’, and ‘dishes in sink,’ and find $\pi_{0.5}$ to be successful at these tasks in these completely new, real homes.**

> **图 7：** 真实家庭评估。我们在训练中从未见过的三处真实家庭的三间厨房和三间卧室中评估了 $\pi_{0.5}$，测试任务包括“物品入抽屉”、“衣物入洗衣篮”和“餐具入水槽”，结果表明 $\pi_{0.5}$ 在这些完全陌生的真实家庭中均取得了成功。

To answer Question (1), we evaluated $\pi_{0.5}$ in three real homes that were not present in the training set, using both types of robots. In each of the homes, the robots were instructed to perform a bedroom and kitchen cleaning task. The evaluation rubrics for each task are provided in Appendix A-B and roughly correspond to the percentage of steps in each task that were completed successfully (e.g., placing half the dishes in the sink corresponds to around 50%). The results in Figure 7 show that $\pi_{0.5}$ was able to consistently succeed on a variety of tasks in each home (we note that, additionally, the model is capable of performing many more tasks than used in our quantitative evaluation). Many of the tasks involve multiple stages (e.g., moving multiple objects) lasting about 2 to 5 minutes. For these trials, the model is provided with a simple high-level command (e.g., “place the dishes in the sink”), and the high-level inference process autonomously determines appropriate steps (e.g., “pick up the cup”). This level of in-the-wild generalization goes significantly beyond the results demonstrated with prior vision-language-action models, both in terms of the degree of novelty that the model must handle, and the task duration and complexity.

> **译文：** 为回答问题 (1)，我们使用两种机器人平台在三处未出现在训练集中的真实家庭中评估了 $\pi_{0.5}$。在每个家庭中，机器人都被要求执行卧室和厨房清理任务。各任务评分细则见附录 A-B，大致对应成功完成的任务步骤百分比（例如将一半餐具放入水槽约得 50%）。图 7 结果表明，$\pi_{0.5}$ 能够在每个家庭的多项任务上稳定成功（需要指出的是，模型实际能完成的任务远不止定量评估所涵盖的这几项）。许多任务包含多个阶段（例如搬运多个物体），持续约 2 至 5 分钟。在这些测试中，模型仅接收一条简单的高层指令（如“把餐具放进水槽”），高层推理过程会自动决策恰当的步骤（如“拿起杯子”）。无论是从模型需应对的环境新颖程度，还是从任务时长与复杂度来看，这种真实开放世界中的泛化水准都显著超越了先前的视觉-语言-动作模型。


### 五-B、泛化能力如何随训练场景数量扩展？（V-B. How does generalization scale with the number of scenes?）

In the next set of experiments, we aim to measure how generalization scales with the number of environments seen in the training data. We vary the number of environments in the mobile manipulation data and measure its impact on generalization by training with data from 3, 12, 22, 53, 82, and 104 locations. Since applying the entire pre-training and post-training recipe to each of these datasets is prohibitively compute-intensive, for these experiments we pre-train on the mixture of robot action prediction data without mobile manipulation data, and then compare models post-trained on datasets that comprise mobile manipulation data from varying numbers of environments. While the datasets split by location in principle differ in size, in practice the number of training steps (40k) is chosen such that each model sees the same number of unique data samples, which allows us to control for dataset size when varying the number of locations used within a post-training experiment.

> **译文：** 在下一组实验中，我们衡量泛化能力如何随训练数据中所见环境数量的增加而提升。我们改变移动操作数据中的环境数量，分别使用来自 3、12、22、53、82 和 104 个地点的数据进行训练，并测量其对泛化的影响。由于对每个数据集都跑完完整预训练+后训练配方的算力开销过高，本组实验中我们先在不含移动操作数据的机器人动作预测混合数据上进行预训练，再对比在包含不同地点数量移动操作数据上后训练得到的模型。尽管按地点划分的数据集在绝对大小上有所不同，但实践中我们固定训练步数（40k 步），确保每个模型见到相同数量的独立数据样本，从而在改变后训练地点数量的同时控制数据集规模这一变量。

Each model is evaluated in the mock environments shown in Figure 6, which are not seen in training. We conduct two types of evaluations. First, to evaluate overall performance on multi-stage tasks, we use the standard rubric in Appendix A-B and the mock test homes to evaluate each model’s end-to-end performance on putting dishes in the sink, packing items into a drawer, putting away laundry, and making a bed. Second, we conduct a more fine-grained evaluation of each model’s ability to follow language instructions and interact with novel objects, where the robot must pick up specific objects from a kitchen counter based on language commands. These experiments use both in-distribution objects from similar categories as those in the training data (but new instances), as well as out-of-distribution objects from unseen categories. The latter necessitates broad semantic generalization.

> **译文：** 每个模型均在图 6 所示、训练中未见的模拟环境中进行评估。我们开展了两类评估：第一，为了评估多阶段任务的综合性能，我们依据附录 A-B 的标准评分细则在模拟测试家庭中评估各模型在“餐具入水槽”、“物品入抽屉”、“收纳待洗衣物”和“整理床铺”四项任务上的端到端表现；第二，我们对模型遵循语言指令并与新物体交互的能力进行更细粒度的评估——机器人需根据语言指令从厨房台面上拾取指定物体，实验同时涵盖与训练数据同类但为新实例的“分布内（in-distribution）”物体，以及训练中从未见过类别的“分布外（out-of-distribution）”物体，后者要求广泛的语义泛化能力。

**Fig. 8: Evaluating performance with different numbers of locations. Performance over the four test tasks — “dishes in sink”, “items in drawer”, “laundry basket”, “make bed” — improves with more training environments. The dashed green line and green bar show a baseline model that includes the test homes in the training set. Compared to this model, our best model achieves similar performance, despite not seeing any data from the test homes.**

> **图 8：** 不同训练地点数量下的性能评估。在“餐具入水槽”、“物品入抽屉”、“衣物入洗衣篮”和“整理床铺”四项测试任务上，性能随训练环境数量增加而稳步提升。绿色虚线和绿色柱状条表示将测试家庭本身纳入训练集的对照基线模型。与该模型相比，我们最好的模型在完全未见过测试家庭数据的情况下取得了相近的性能。

The results of the first experiment are shown in Figure 8. The average performance among the tasks generally improves with more training locations. To quantify how much the final model (with 104 locations) bridges the generalization gap, we include a control (shown in green) that is trained directly on data from the test homes. This control attains similar performance as the final 104-location model, suggesting that our co-training recipe effectively enables broad generalization, reaching similar performance to a model trained on the test environment. To confirm that this generalization performance requires our full co-training recipe, we additionally include two baselines that do not use any of the other co-training tasks in the pre-training phase, but instead train directly on either data from the test environment (light green) or mobile manipulation data from the 104 training locations (light yellow). The performance for both those baselines is significantly worse — this indicates that the other data sources leveraged by our full training recipe are essential for good generalization, even when the policy has seen robot data from test homes. When not using data from test homes, pre-training with our recipe is especially important, as can be seen by the large gap between the green bars and light yellow bar in Figure 8.

> **译文：** 第一项实验的结果见图 8：各任务的平均表现总体上随训练地点数量的增加而提升。为了量化最终模型（104 个地点）在多大程度上弥合了泛化鸿沟，我们引入了一个直接在测试家庭数据上训练的对照模型（绿色所示）。该对照模型与最终的 104 地点模型性能相近，说明我们的协同训练配方有效促成了广泛泛化，使其达到与在测试环境中直接训练的模型相媲美的水准。为进一步证实这种泛化性能确实依赖于完整协同训练配方，我们额外加入了两个在预训练阶段不使用其他协同训练任务的基线：一个直接在测试环境数据上训练（浅绿色），另一个在 104 个训练地点的移动操作数据上训练（浅黄色）。这两个基线的性能均显著更差——这表明即便策略见过测试家庭的机器人数据，完整训练配方所整合的其他数据源对于实现良好泛化依然不可或缺；而在无法使用测试家庭数据时，采用本配方进行预训练的重要性尤为突出（如图 8 中绿色柱条与浅黄色柱条之间的巨大差距所示）。

**Fig. 9: Evaluating language following with different numbers of training locations. We evaluate language following rate and success rate for picking up user-indicated items and placing them into drawers or sinks, averaged over seen object categories (“in-distribution”) or unseen categories (“out-of-distribution”). Performance increases steadily as we increase the number of training locations.**

> **图 9：** 不同训练地点数量下的语言遵循能力评估。我们在已见物体类别（“分布内”）与未见物体类别（“分布外”）上，分别评估抓取用户指定物品并放入抽屉或水槽的语言遵循率与任务成功率。随着训练地点数量增加，两项指标均稳步上升。

The results of the second experiment (language following) are shown in Figure 9. We report the language following rate, which measures how often the robot selects the object indicated in the language command, and success rate, which measures how often the robot successfully places that object in the correct location (either inside the drawer or inside the sink, depending on the test scenario). We separately measure performance on object categories seen in training (but new object instances) and unseen (“out-of-distribution”) object categories. Details of this experiment are shown and discussed in Appendix A-C. Figure 9 shows that, as the number of locations in the training data increases, both language following performance and success rate improve. As expected, the performance on in-distribution objects improves more quickly than that of out-of-distribution objects. As each new environment introduces new household items, the model becomes generally more robust and starts to generalize to task categories that were not present in the training data.

> **译文：** 第二项实验（语言遵循）结果见图 9。我们汇报两项指标：“语言遵循率”衡量机器人选中语言指令所指物体的比例，“成功率”衡量机器人将该物体成功放入正确位置（抽屉内或水槽内，视场景而定）的比例，并分别统计训练中已见类别（但为新实例）与未见（“分布外”）物体类别的表现（实验细节见附录 A-C）。图 9 表明，随着训练数据中地点数量增加，语言遵循率与成功率双双提升。符合预期的是，分布内物体的性能提升快于分布外物体；随着每个新环境不断引入新的家居物品，模型整体愈发鲁棒，并开始泛化至训练集中从未出现过的新物体类别。


### 五-C、协同训练配方中各部分有多重要？（V-C. How important is each part of our co-training recipe?）

To study Question (3), we compare our full $\pi_{0.5}$ model to other training mixtures to study the importance of each mixture component, again using end-to-end task performance in the mock homes and the language following evaluation described in Section V-B. As a reminder, our full recipe uses data from mobile manipulators in many environments (MM), static manipulators in many environments (ME), and diverse cross-embodiment data collected in laboratory settings (CE). It also includes high-level data where the prediction corresponds to a high-level language command (HL), and web data corresponding to captioning, VQA, and object localization tasks (WD). Post-training also uses verbal instruction data (VI), which we analyze in Section V-E. In these experiments, we ablate different parts of the mixture:

> **译文：** 为研究问题 (3)，我们将完整的 $\pi_{0.5}$ 模型与其他训练数据配比进行对比，以考察每个混合成分的重要性，依然采用第 V-B 节所述的模拟家庭端到端任务与语言遵循评估。回顾前文，我们的完整配方包含：多环境移动操作机器人数据（MM）、多环境固定操作机器人数据（ME）、实验室采集的多样化跨本体数据（CE）、预测高层语言指令的高层数据（HL），以及涵盖图像描述、视觉问答与目标定位的互联网数据（WD）；后训练还使用了口头指令数据（VI，将在第 V-E 节分析）。在本组实验中，我们对混合数据的不同部分进行消融：

- 1. no WD: this ablation excludes web data.

> **译文：** 1. **no WD：** 移除互联网数据。

- 2. no ME: this ablation excludes multi-environment non-mobile data.

> **译文：** 2. **no ME：** 移除多环境非移动机器人数据。

- 3. no CE: this ablation excludes the laboratory cross-embodiment data.

> **译文：** 3. **no CE：** 移除实验室跨本体数据。

- 4. no ME or CE: this ablation excludes both data sources from other robots, such that the model is trained on only data from the target mobile manipulator platform as well as web data.

> **译文：** 4. **no ME or CE：** 同时移除来自其他机器人的两类数据源，使模型仅在目标移动操作平台数据与互联网数据上训练。

**Fig. 10: Training recipe ablations, mock homes. We evaluate variants of our model that exclude different parts of the training mixture on all four test tasks (10 trials per policy and task). Including cross-embodiment data, both in diverse environments (ME) and for diverse tasks in laboratory settings (CE) is important for good performance, with large degradation when either or both of these data sources are removed. Web data (WD) does not make a significant difference in these experiments, but we will see in Figures 11 and 13 that it impacts object generalization and high-level performance.**

> **图 10：** 模拟家庭中的训练配方消融实验。我们在全部四项测试任务上评估了移除不同训练数据成分的模型变体（每策略每任务 10 次试验）。纳入跨本体数据——无论是多环境非移动数据（ME）还是实验室多任务数据（CE）——对取得良好性能都至关重要，移除任一或两者均会导致性能大幅下滑。互联网数据（WD）在本实验中未造成显著差异，但后续图 11 与图 13 将表明它对物体泛化与高层推理性能影响显著。

**Fig. 11: Training recipe ablations, language following. Evaluating language following with in-distribution and out-of-distribution objects after training on different numbers of locations. Including web data (WD) is important for out-of-distribution (OOD) performance in particular. Cross-embodiment (CE) and diverse environment (ME) data both have a large impact on in-distribution and out-of-distribution performance.**

> **图 11：** 语言遵循任务上的训练配方消融实验。评估在不同地点数量训练后，模型在分布内与分布外物体上的语言遵循表现。纳入互联网数据（WD）对分布外（OOD）物体性能尤为关键；跨本体数据（CE）与多环境数据（ME）则对分布内与分布外性能均有重大影响。

The results on the full mock home tasks are shown in Figure 10 (detailed breakdown of performance on each task in Appendix A-D). First, we see in the results that excluding either of the two cross-embodiment data sources (ME and CE) significantly degrades performance, indicating that $\pi_{0.5}$ benefits considerably from cross-embodiment transfer, from both other environments (ME) and other tasks (CE). Excluding both sources harms performance even more. Interestingly, the difference in performance with the no WD ablation is not statistically significant in this experiment, though we show later that web data has a large impact on language following (below) and high-level subtask inference (Section V-E).

> **译文：** 完整模拟家庭任务的结果见图 10（各单项任务的详细拆分见附录 A-D）。首先可以看到，移除任意一类跨本体数据源（ME 或 CE）都会导致性能显著下降，表明 $\pi_{0.5}$ 从跨本体迁移中获益匪浅——无论是来自其他环境的迁移（ME）还是来自其他任务的迁移（CE）；同时移除两者则性能受损更为严重。有趣的是，在本实验中 `no WD` 消融带来的性能差异并不具有统计显著性，但下文（语言遵循）与第 V-E 节（高层子任务推理）将证明互联网数据在这两方面具有巨大影响。

The results of the language following experiment, shown in Figure 11, show a similar trend as Figure 10 — excluding ME or/and CE data leads to a significant degradation in performance. What differs now is that removing web data (no WD) causes significantly worse performance on out-of-distribution (OOD) objects — we conjecture that training with web data, which contains very broad knowledge of physical objects, allows the model to understand and follow language commands involving unseen object categories.

> **译文：** 语言遵循实验的结果如图 11 所示，呈现出与图 10 相似的趋势——移除 ME 和/或 CE 数据会导致性能显著下滑。但此时出现了一个关键差异：移除互联网数据（`no WD`）会导致分布外（OOD）物体上的性能大幅恶化。我们推测，包含极广泛物理物体知识的互联网数据训练，使模型能够理解并遵循涉及未见物体类别的语言指令。


### 五-D、$\pi_{0.5}$ 与其他 VLA 模型相比如何？（V-D. How does $\pi_{0.5}$ compare to other VLAs?）

**Fig. 12: Comparing $\pi_{0.5}$ with other models. Our full model significantly outperforms both $\pi_{0}$ and $\pi_{0}\text{-FAST}$ +Flow in the mock home test environments.**

> **图 12：** $\pi_{0.5}$ 与其他模型的对比。我们的完整模型在模拟家庭测试环境中显著优于 $\pi_0$ 与 $\pi_0\text{-FAST+Flow}$。

We compare $\pi_{0.5}$ to the original $\pi_{0}$ VLA as well as an improved version of $\pi_{0}$ which we denote as $\pi_{0}$ -FAST+Flow. This version is trained via the joint diffusion and FAST action prediction formulation from Equation (1), but on action data only, without the HL or WD datasets. These models provide a strong point of comparison, since $\pi_{0}$ has been demonstrated to perform strongly on complex and dexterous mobile manipulation tasks, and the enhancement in $\pi_{0}$ -FAST+Flow brings it as close to $\pi_{0.5}$ as possible. $\pi_{0.5}$ builds on these models with a combination of co-training tasks. For a fair comparison, all models receive the same cross-embodiment robot training set and are trained for a comparable number of steps. The differences then are: (1) $\pi_{0.5}$ additionally uses HL and WD data; (2) $\pi_{0.5}$ uses a hybrid training procedure, with discrete tokenized training in the pre-training phase, and training with a flow matching action expert only in the post-training phase, while $\pi_{0}$ always uses the action expert. $\pi_{0}$ -FAST+Flow follows the hybrid training recipe but is trained only with data containing robot actions and thus cannot perform high-level inference. The results in Figure 12 show that $\pi_{0.5}$ significantly outperforms both $\pi_{0}$ and our enhanced version. This result holds even when we allow for longer training up to 300k training steps of $\pi_{0}$ , confirming that as in Pertsch et al. 2025 training with FAST tokens is more effective in terms of compute than pure diffusion based training.

> **译文：** 我们将 $\pi_{0.5}$ 与原始 $\pi_0$ VLA 以及一个增强版 $\pi_0$（记作 $\pi_0$-FAST+Flow）进行对比。后者采用公式 (1) 中的联合扩散与 FAST 动作预测目标进行训练，但仅使用动作数据，不含 HL 或 WD 数据集。这两个模型构成了极强的参照基线，因为 $\pi_0$ 已在复杂灵巧的移动操作任务上展现出卓越性能，而 $\pi_0$-FAST+Flow 的改进使其尽可能接近 $\pi_{0.5}$。$\pi_{0.5}$ 在此基础上引入了多种协同训练任务。为保证公平对比，所有模型均接收相同的跨本体机器人训练集，并训练相近的步数。核心差异在于：(1) $\pi_{0.5}$ 额外使用 HL 和 WD 数据；(2) $\pi_{0.5}$ 采用混合两阶段训练流程，预训练阶段仅做离散 token 训练，后训练阶段再加入流匹配动作专家，而 $\pi_0$ 全程使用动作专家；$\pi_0$-FAST+Flow 遵循混合训练配方，但仅在含机器人动作的数据上训练，因此无法执行高层推理。图 12 结果表明，$\pi_{0.5}$ 显著优于 $\pi_0$ 及增强版 $\pi_0$-FAST+Flow。即使允许 $\pi_0$ 延长训练至 300k 步，该结论依然成立，印证了 Pertsch 等人（2025）的发现：在同等算力下，使用 FAST token 训练比纯扩散训练更为高效。


### 五-E、高层推理有多重要？（V-E. How important is high-level inference?）

Finally, we evaluate the importance of high-level inference, and compare the performance of several alternative high-level inference methods. The high-level inference mechanism in $\pi_{0.5}$ takes in a high-level command (e.g., “clean the bedroom”) and outputs the subtask to complete (e.g., “pick up pillow”), which is then used as context for inferring the lower-level actions, analogously to chain of thought inference [82]. While $\pi_{0.5}$ uses a unified architecture where the same model performs both high-level and low-level inference, we can also construct baseline methods that either forego the high-level inference process and feed the task prompt directly into the low-level system, as is common in standard VLA models [92, 8], or use another model for high-level inference to ablate the importance of different dataset components in terms of their impact on the high-level policy. We consider the following methods and ablations, all of which use the full $\pi_{0.5}$ low-level inference process with different high-level policies:

> **译文：** 最后，我们评估高层推理的重要性，并对比多种替代高层推理方法。$\pi_{0.5}$ 的高层推理机制接收顶层指令（如“打扫卧室”），输出待完成的子任务（如“拿起枕头”），再将其作为上下文用于推断底层动作，类似于思维链推理 [82]。尽管 $\pi_{0.5}$ 采用统一架构由同一模型完成高层与底层推理，我们仍可构造多种基线：或跳过高层推理、直接将任务提示输入底层系统（如标准 VLA 模型常见做法 [92, 8]），或换用其他模型执行高层推理以消融不同数据集成分对高层策略的影响。以下所有方法与消融均采用完整的 $\pi_{0.5}$ 底层推理，仅替换高层策略：

- 1. $\pi_{0.5}$ model for high-level and low-level inference.

> **译文：** 1. **$\pi_{0.5}$：** 同时使用 $\pi_{0.5}$ 模型进行高层与底层推理。

- 2. no WD: an ablation of $\pi_{0.5}$ that excludes web data.

> **译文：** 2. **no WD：** 移除互联网数据的 $\pi_{0.5}$ 消融版本。

- 3. no VI: an ablation of $\pi_{0.5}$ that excludes the verbal instruction (VI) data.

> **译文：** 3. **no VI：** 移除口头指令（VI）数据的 $\pi_{0.5}$ 消融版本。

- 4. implicit HL: no high-level inference at runtime but includes high-level data in training, which may teach the model about subtasks implicitly.

> **译文：** 4. **implicit HL：** 运行时不执行显式高层推理，但在训练中包含高层数据（使模型隐式学习子任务结构）。

- 5. no HL: no high-level inference, and no high-level data in training at all.

> **译文：** 5. **no HL：** 运行时不执行高层推理，且训练中完全不含高层数据。

- 6. GPT-4: use GPT-4 as the high-level policy, evaluating the importance of training the high-level policy on robot data. To align the model with our domain, we prompt GPT-4 with a description of the task and a list of the most used labels to choose from.

> **译文：** 6. **GPT-4：** 使用 GPT-4 作为高层策略，以评估在机器人数据上训练高层策略的重要性。为与本领域对齐，我们在提示词中向 GPT-4 提供任务描述及最常用子任务标签列表供其选择。

- 7. human HL: use an expert human as an “oracle” high-level policy, to provide an upper bound on performance.

> **译文：** 7. **human HL：** 由人类专家充当“理想（oracle）”高层策略，以提供性能上界参考。

**Fig. 13: Evaluation of the high-level inference process. While the full $\pi_{0.5}$ model with high-level and low-level inference attains the best results, using only low-level inference (“implicit HL”) with the full $\pi_{0.5}$ model also benefits from the inclusion of high-level subtask examples in training. In contrast, excluding verbal instructions (no VI) or web data (no WD) leads to a significant degradation in performance, and zero-shot prompting a large API-based model (GPT-4) performs worse.**

> **图 13：** 高层推理过程评估。兼具高层与底层推理的完整 $\pi_{0.5}$ 模型取得最佳表现；仅使用底层推理的完整 $\pi_{0.5}$ 模型（`implicit HL`）也因训练中纳入了高层子任务样本而受益。相比之下，移除口头指令（`no VI`）或互联网数据（`no WD`）会导致性能大幅下降，而零样本提示大型 API 模型（GPT-4）表现最差。

The results of these experiments are shown in Figure 13. The full $\pi_{0.5}$ model performs the best, and outperforms even the human HL “oracle” baseline. Perhaps surprisingly, the second best model is the implicit HL ablation, which does not perform any high-level inference, but includes the full data mixture, i.e. also subtask prediction, in training. This strongly suggests the importance of the co-training recipe used by our model: while there is a benefit to explicitly infer high-level subtasks, a significant portion of that benefit is already obtained simply by including subtask prediction data in the training mixture. The no HL ablation, excluding HL task even in training, performs significantly worse. The results also show that the relatively small verbal instruction dataset, which only constitutes about 11% of the high-level mobile manipulation examples, is critical to strong performance as the no VI ablation is significantly weaker. The no WD ablation is also significantly worse, indicating that much of the benefit of web data (perhaps unsurprisingly) lies in improving the high-level policy. Finally, the zero-shot GPT-4 ablation attains the worst performance, indicating the importance of adapting VLMs with robot data. We provide a detailed breakdown of performance on each task in Appendix A-D, Figure 17.

> **译文：** 实验结果如图 13 所示。完整的 $\pi_{0.5}$ 模型表现最佳，甚至超越了人类专家高层“理想”基线（`human HL`）。颇令人意外的是，表现第二好的是 `implicit HL` 消融版本——它在运行时不执行任何显式高层推理，但在训练中纳入了包含子任务预测在内的完整混合数据。这有力印证了我们协同训练配方的价值：虽然显式推断高层子任务确实能带来增益，但其中相当大一部分收益仅通过在训练混合中加入子任务预测数据即可获得。而训练中完全移除高层任务的 `no HL` 消融版本表现明显更差。结果同时表明，规模相对较小的口头指令数据集（仅占高层移动操作样本的约 11%）对高性能至关重要，`no VI` 消融版本明显更弱；`no WD` 消融版本同样显著下滑，说明互联网数据的大量收益（不出所料）体现在提升高层策略能力上。最后，零样本 GPT-4 消融版本表现最差，凸显了用机器人数据对 VLM 进行领域适配的重要性。各单项任务的详细拆分见附录 A-D 图 17。


---

## 六、讨论与未来工作（VI. Discussion and Future Work）

We described $\pi_{0.5}$ , a co-trained model that builds on the $\pi_{0}$ VLA to integrate a variety of data sources and enable generalization to new environments. The $\pi_{0.5}$ VLA can control mobile manipulators to perform tasks in homes that were never seen in the training data, cleaning kitchens and bedrooms, making beds, hanging towels, and performing other multi-stage and dexterous behaviors. $\pi_{0.5}$ is trained on about 400 hours of mobile manipulation data, but includes a much larger amount of data from other robots, including non-mobile manipulators in diverse environments and data collected under laboratory conditions. It is also co-trained jointly with data from the web, as well as high-level prediction data for outputting language commands based on robot observations. The generalization capabilities of $\pi_{0.5}$ demonstrate that this co-training recipe facilitates effective transfer, enabling highly generalizable control of a mobile manipulator with only a medium-sized mobile manipulation dataset.

> **译文：** 本文提出了 $\pi_{0.5}$——一个建立在 $\pi_0$ VLA 之上的协同训练模型，通过整合多种数据源实现向全新环境的泛化。$\pi_{0.5}$ 能够控制移动操作机器人在训练数据从未见过的家庭中执行任务，包括清理厨房和卧室、整理床铺、挂毛巾及其他多阶段灵巧操作。$\pi_{0.5}$ 仅使用约 400 小时的移动操作数据，但同时融合了远更大规模的其他机器人数据（包括多环境下的非移动机械臂数据与实验室采集数据），并与互联网数据及基于机器人观测输出语言指令的高层预测数据联合训练。$\pi_{0.5}$ 所展现的泛化能力表明，这一协同训练配方能够促进高效的知识迁移，仅凭中等规模的移动操作数据集即可实现高泛化性的移动操作控制。

$\pi_{0.5}$ is not without its limitations. While our VLA exhibits broad generalization, it still makes mistakes. Some environments present persistent challenges (e.g., unfamiliar handles on drawers, or cabinets that are physically hard for the robot to open), some behaviors present challenges with partial observability (e.g., the robot arm occluding a spill that should be wiped), and in some cases the high-level sub-task inference is easily distracted (e.g., closing and opening a drawer multiple times while putting away items). Addressing these challenges with better co-training, transfer, and larger datasets is a promising direction for future work. Other future work directions could address the technical constraints of our method. While $\pi_{0.5}$ can perform a variety of behaviors to clean up kitchens and bedrooms, it processes relatively simple prompts. The complexity of the prompts that the model can accommodate is determined by the training data, and more complex preferences and instructions could be incorporated by producing more intricate and diverse annotations, either with human labelers or synthetically. The model also uses a relatively modest context, and incorporating richer context and memory could make the model significantly more capable in settings with more partial observability, such as tasks that require navigating between different rooms or remembering where objects are stored. More broadly, $\pi_{0.5}$ explores a particular combination of heterogeneous data sources, but the specific sources of data can be explored even more broadly. For instance, the ability of our system to learn from verbal instructions provides a powerful new supervision modality, and future work could explore this and other ways that people can provide robots with additional contextual knowledge. We hope that our work will serve as a foundation for a new generation of VLAs that exhibit broad generalization to diverse real-world environments.

> **译文：** $\pi_{0.5}$ 仍存在若干局限。尽管展现出广泛泛化能力，模型依然会犯错：某些环境带来持续挑战（例如样式陌生的抽屉把手，或物理上极难拉开的橱柜门）；部分行为受限于局部可观测性（例如机械臂遮挡了需要擦拭的污渍）；在少数情况下高层子任务推理容易分心（例如放东西时反复开关同一个抽屉）。借助更优的协同训练、迁移策略及更大规模数据集来解决这些难题，是极具前景的未来方向。此外，还有若干技术限制值得探索：虽然 $\pi_{0.5}$ 能执行多种厨房和卧室清理行为，但目前处理的提示词仍相对简单，其可理解提示的复杂度受限于训练数据；未来可通过人工标注或合成方式构建更精细、多样的标注，以融入更复杂的用户偏好与指令。模型目前使用的上下文窗口也较为有限，引入更丰富的上下文与记忆机制将显著增强模型在强局部可观测场景下的能力（例如跨房间导航或记住物品存放位置）。更广泛而言，$\pi_{0.5}$ 探索了一种特定的异构数据源组合，而数据源本身仍有极大拓展空间——例如我们的系统能够从口头指令中学习，提供了一种强大的新型监督模态，未来可进一步探索人类向机器人传递额外情境知识的多样方式。我们希望本文能为具备广泛真实世界泛化能力的新一代 VLA 奠定基础。


---

## 致谢（Acknowledgements）

We thank our robot operators for data collection, evaluations, logistics, and video recording. See Appendix A-A for a full contributions statement.

> **译文：** 感谢我们的机器人操作员在数据采集、实验评估、后勤保障及视频录制方面的辛勤付出。完整作者贡献声明见附录 A-A。


---

*（参考文献列表在本中英文对照稿中省略，完整文献请查阅同目录原文 PDF `pi0.5_2504.16054.pdf`。）*


---

## 附录 A（Appendix A）


### 附录 A-A、作者贡献（A-A. Contributions）

Data collection and operations. Noah Brown, Michael Equi, Chelsea Finn, Lachy Groom, Suraj Nair, Lucy Xiaoyang Shi, Anna Walling.

> **译文：** **数据采集与运营：** Noah Brown, Michael Equi, Chelsea Finn, Lachy Groom, Suraj Nair, Lucy Xiaoyang Shi, Anna Walling.

Annotation and supplemental data. Danny Driess, Chelsea Finn, Niccolo Fusai, Lachy Groom, Brian Ichter, Karl Pertsch, Allen Z. Ren, Laura Smith, Kyle Stachowicz, Quan Vuong, Anna Walling, Lili Yu.

> **译文：** **标注与补充数据：** Danny Driess, Chelsea Finn, Niccolo Fusai, Lachy Groom, Brian Ichter, Karl Pertsch, Allen Z. Ren, Laura Smith, Kyle Stachowicz, Quan Vuong, Anna Walling, Lili Yu.

Policy training and research. Kevin Black, Danny Driess, Michael Equi, Chelsea Finn, Niccolo Fusai, Dibya Ghosh, Brian Ichter, Liyiming Ke, Sergey Levine, Suraj Nair, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Laura Smith, Jost Tobias Springenberg, Kyle Stachowicz, Quan Vuong, Homer Walke, Lili Yu.

> **译文：** **策略训练与研究：** Kevin Black, Danny Driess, Michael Equi, Chelsea Finn, Niccolo Fusai, Dibya Ghosh, Brian Ichter, Liyiming Ke, Sergey Levine, Suraj Nair, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Laura Smith, Jost Tobias Springenberg, Kyle Stachowicz, Quan Vuong, Homer Walke, Lili Yu.

Policy infrastructure. Kevin Black, Karan Dhabalia, Danny Driess, Manuel Y. Galliker, Dibya Ghosh, Adrian Li-Bell, Quan Vuong, Haohuan Wang, Ury Zhilinsky.

> **译文：** **策略基础设施：** Kevin Black, Karan Dhabalia, Danny Driess, Manuel Y. Galliker, Dibya Ghosh, Adrian Li-Bell, Quan Vuong, Haohuan Wang, Ury Zhilinsky.

Robot hardware. Noah Brown, Adnan Esmail, Tim Jones, Devin LeBlanc, Mohith Mothukuri.

> **译文：** **机器人硬件：** Noah Brown, Adnan Esmail, Tim Jones, Devin LeBlanc, Mohith Mothukuri.

Robot infrastructure. James Darpinian, Adnan Esmail, Manuel Y. Galliker, Karol Hausman, Szymon Jakubczak, James Tanner.

> **译文：** **机器人软件基础设施：** James Darpinian, Adnan Esmail, Manuel Y. Galliker, Karol Hausman, Szymon Jakubczak, James Tanner.

Writing and illustration. Kevin Black, Danny Driess, Chelsea Finn, Karol Hausman, Brian Ichter, Sergey Levine, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Jost Tobias Springenberg.

> **译文：** **撰写与配图：** Kevin Black, Danny Driess, Chelsea Finn, Karol Hausman, Brian Ichter, Sergey Levine, Karl Pertsch, Allen Z. Ren, Lucy Xiaoyang Shi, Jost Tobias Springenberg.


### 附录 A-B、任务评估评分细则（A-B. Task evaluation rubric）

For a quantitative evaluation of our method we performed rigorous evaluation of a subset of four tasks that are included in the training dataset (but evaluated in entirely new scenes and configurations). Among these are two kitchen cleanup tasks and two bedroom cleanup tasks. Each task is evaluated with a consistent set of items for each of the policies within a comparison (but items varied between locations) in three different homes and three different mock kitchens and mock bedrooms respectively (a total of 12 different locations). For each evaluation and each policy, unless otherwise stated, we perform 10 evaluations per task; note that each of these evaluation episodes can span multiple minutes and they are thus time intensive. We present results as percent of total points achieved in each evaluation rubric (as outlined below) and present either per task metrics or metrics averaged across all tasks in four different locations, that are consistent for all policies in a comparison, leading to a total of $40$ evaluations per policy for our standard evaluations. Evaluations were carried out by interleaving execution of policies to control for environmental changes. Some evaluations include cancelled episodes due to robot failures, time limitations or other causes, which are removed. In all cases we control the sample size to be close and report statistical significance according to a two-sided t-test assuming variable number of trials within the plots. The language following evaluations follow a different protocol as described in the main text.

> **译文：** 为了定量评估我们的方法，我们对训练集中涵盖的四个代表性任务子集（但在完全全新的场景与物品配置下）开展了严格评估，包括两项厨房清理任务与两项卧室清理任务。在同一组对比中，每个策略在同一地点使用完全一致的物品集合（不同地点物品有所不同），分别在三处真实家庭及三间模拟厨房、三间模拟卧室中进行评测（共 12 个不同地点）。除非另有说明，每项任务对每个策略均执行 10 次评估（每次评估回合可持续数分钟，耗时极高）。我们以各评分细则（见下文）的得分百分比汇报结果，既展示单任务指标，也展示在四个一致地点上跨全部任务的平均指标（标准评估中每个策略共执行 40 次评估）。评估时交替运行各对比策略以控制环境变化；因机器人硬件故障、超时等原因中止的回合予以剔除。所有情况下均保持样本量接近，并在图中按变样本量双侧 t 检验报告统计显著性。语言遵循评估采用正文所述的不同协议。

The evaluation metrics for the kitchen cleanup tasks, which include placing dishes into a sink and storing items in a drawer, are detailed below.

> **译文：** 厨房清理任务（包括将餐具放入水槽和将物品收纳进抽屉）的评分标准如下：

- • Dishes in Sink: The task begins with 4 dishes (e.g., plates, bowls, cutting boards, utensils) placed near a sink. The robot’s goal is to place all of them in the sink. +1 For each item picked up. +1 For each item placed in the sink. Maximum score: 8 points.

> **译文：** - **餐具入水槽（Dishes in Sink）：** 初始时水槽旁放置 4 件餐具（如盘子、碗、砧板、刀叉等），机器人需将它们全部放入水槽。每拿起 1 件 +1 分，每放入水槽 1 件 +1 分。满分 8 分。

- • Items in Drawer: The task begins with an item on a countertop. The robot must place the item into a drawer beneath the counter. +1 Picking up the object. +1 Opening the drawer. +1 Putting the object into the drawer. +1 Closing the drawer (if the object is inside). Maximum score: 4 points.

> **译文：** - **物品入抽屉（Items in Drawer）：** 初始时台面上放置 1 件物品，机器人需将其放入台面下方的抽屉中。拿起物体 +1 分，拉开抽屉 +1 分，将物体放入抽屉 +1 分，关上抽屉（物体在抽屉内）+1 分。满分 4 分。

Next, we outline the evaluation metrics for the bedroom cleanup tasks: putting laundry away and making a bed.

> **译文：** 卧室清理任务（收纳待洗衣物与整理床铺）的评分标准如下：

- • Laundry in Basket: The task begins with an article of clothing lying on the ground. The robot’s goal is to pick up the laundry and place it in the laundry basket. +1 Navigating to and picking up the clothing. +1 Placing the clothing into or on the laundry basket. +1 Clothing is fully inside the basket. Maximum score: 3 points.

> **译文：** - **衣物入洗衣篮（Laundry in Basket）：** 初始时地板上有一件衣物，机器人需将其捡起并放入洗衣篮。导航并捡起衣物 +1 分，将衣物放进或放到洗衣篮上 +1 分，衣物完全进入洗衣篮内 +1 分。满分 3 分。

- • Make the Bed: The bed starts unmade. The robot must tidy the blanket and place two pillows at the head of the bed. +1 Straightening the blanket so it covers the sheets. +1 Placing one pillow at the head of the bed. +1 Placing the second pillow at the head of the bed. +1 Blanket is straightened very neatly. +1 Both pillows are placed very neatly. Maximum score: 5 points.

> **译文：** - **整理床铺（Make the Bed）：** 床铺初始处于未整理状态，机器人需理顺毯子并将两个枕头放到床头。拉平毯子覆盖床单 +1 分，放好第一个枕头 +1 分，放好第二个枕头 +1 分，毯子铺得非常平整 +1 分，两个枕头摆放非常整齐 +1 分。满分 5 分。


### 附录 A-C、语言遵循实验设置（A-C. Language following experiment setup）

The language following experiments use two unseen kitchen scenes to test how well the model follows more specific user commands, such as “put the scissors in the drawer” or “put the cutting board into the sink”. Each trial requires the robot to interpret the instruction, identify the correct object amidst distractors, and perform the task. We evaluate on two scenarios:

> **译文：** 语言遵循实验在两间未见过的厨房场景中进行，用于测试模型遵循更具体用户指令的能力（如“把剪刀放进抽屉”或“把砧板放进水槽”）。每次试验要求机器人理解指令、在干扰物中识别正确目标并完成任务。我们评估两个场景：

- 1. Items in the drawer: common kitchen items (tongs, wooden serving spoon, can opener, scissors, and small yellow mustard).

> **译文：** 1. **抽屉收纳物品：** 常见厨房用品（食物夹、木制大勺、开罐器、剪刀和一小瓶黄芥末酱）。

- 2. Items in the sink: common dining items (cup, bowl, plate, plastic spoon, and cutting board).

> **译文：** 2. **水槽放置物品：** 常见餐具（杯子、碗、盘子、塑料勺和砧板）。

In each trial, the robot is presented with five objects and is instructed to move one of them. To discourage shortcut behaviors, the target object is placed further away than the distractors, such that a policy that is unable to interpret the command should achieve only $\sim$ 20% language following accuracy. We report two metrics, averaged over both scenarios: language following rate, which measures whether the correct object was selected, and task success rate, which evaluates whether the object was successfully placed in the specified location. We further investigate how the number of distinct training environments influences the model’s ability to generalize to previously unseen objects. We design a similar Items in the drawer task with novel household items (a funnel, a pill bottle, a grill lighter, a lighter, and a pair of safety goggles). None of these object categories were present in the training set, ensuring that this task tests the robot’s performance on out-of-distribution objects. We show the example initial scene of each task in Figure 14.

> **译文：** 每次试验向机器人呈现 5 件物体并指示移动其中 1 件。为防止策略走捷径，目标物体故意摆放在比干扰物更远的位置，使无法理解指令的策略仅能达到约 20% 的语言遵循准确率。我们汇报两个场景平均后的两项指标：语言遵循率（是否选中了正确物体）与任务成功率（是否成功将物体放入指定位置）。我们进一步考察训练环境数量对未见新物体泛化能力的影响，设计了一个类似的“物品入抽屉”任务，使用 5 种全新家居物品（漏斗、药瓶、长柄点火器、打火机和护目镜）；这些类别均未出现在训练集中，以确保严格检验分布外物体上的表现。各任务的初始场景示例如图 14 所示。

Along with data ablation experiments in Figure 11 and location scaling experiments in Figure 9, Figure 15 presents language following results across model classes. We find that $\pi_{0.5}$ follows language at a slightly higher rate than $\pi_{0}$ -FAST+Flow, and a much higher rate than $\pi_{0}$ , indicating the importance of discrete token training on language following abilities.

> **译文：** 除图 11 的数据消融实验和图 9 的地点扩展实验外，图 15 还展示了跨模型类别的语言遵循对比结果。我们发现 $\pi_{0.5}$ 的语言遵循率略高于 $\pi_0$-FAST+Flow，且大幅领先 $\pi_0$，凸显了离散 token 训练对提升语言遵循能力的重要性。

**(a) In-distribution objects, items in drawer**

> **(a)** 分布内物体：物品入抽屉

**(b) In-distribution objects, dishes in sink**

> **(b)** 分布内物体：餐具入水槽

**(c) Out-of-distribution objects, items in drawer**

> **(c)** 分布外物体：物品入抽屉

**Fig. 14: Example initial states of different language following experiments.**

> **图 14：** 不同语言遵循实验的初始状态示例。

**Fig. 15: Comparing $\pi_{0.5}$ with other models on language following. We evaluate language following capabilities of $\pi_{0.5}$ , $\pi_{0}$ , and $\pi_{0}$ -FAST+Flow, finding $\pi_{0.5}$ outperforms each, and $\pi_{0}$ by a wide margin.**

> **图 15：** $\pi_{0.5}$ 与其他模型在语言遵循上的对比。我们评估了 $\pi_{0.5}$、$\pi_0$ 与 $\pi_0$-FAST+Flow 的语言遵循能力，结果显示 $\pi_{0.5}$ 均占优，且大幅领先 $\pi_0$。


### 附录 A-D、各单项任务性能拆分（A-D. Per-task performance breakdown）

**Fig. 16: Per-task performance breakdown for training recipe ablations. We evaluate each training mixture variant on four representative household tasks: Items in Drawer, Dishes in Sink, Laundry Basket, and Make Bed. Removing cross-embodiment data (ME or CE) leads to significant degradation in specific tasks, particularly Items in Drawer and Dishes in Sink. Web data (WD) shows greater effect on the task (Items in Drawer) where the broad knowledge of the scene is desired.**

> **图 16：** 训练配方消融实验的单任务性能拆分。我们在“物品入抽屉”、“餐具入水槽”、“衣物入洗衣篮”和“整理床铺”四项代表性家务任务上评估了各训练混合变体。移除跨本体数据（ME 或 CE）会导致特定任务显著退化，尤其是物品入抽屉与餐具入水槽；互联网数据（WD）在需要广泛场景知识的“物品入抽屉”任务上影响更为明显。


#### 协同训练配方消融分析（Co-training recipe ablations）

To better understand the influence of different training data sources on specific task categories, we provide a per-task performance breakdown (Figure 16). Here we consider four representative household tasks: Items in Drawer, Dishes in Sink, Laundry Basket, and Make Bed. In summary, the results indicate that cross-embodiment transfer and diverse data co-training are critical for generalization across a range of tasks, with varying degrees of reliance depending on task requirements.

> **译文：** 为了更深入地理解不同训练数据源对特定任务类别的影响，我们在图 16 中给出了四项代表性家务任务（物品入抽屉、餐具入水槽、衣物入洗衣篮、整理床铺）的单任务性能拆分。总体而言，跨本体迁移与多样化数据协同训练对跨任务泛化至关重要，不同任务的依赖程度各有侧重。

For Items in Drawer, performance drops substantially when cross-embodiment data (ME or CE) or web data (WD) is removed, with the largest degradation observed when all are excluded. This task requires recognizing and understanding a very broad class of common objects, and such knowledge may be learned from diverse data sources. In contrast, Dishes in Sink remains relatively robust to the removal of web data (WD) but degrades when cross-embodiment data (ME or CE) is excluded, anchoring the intuition that this task primarily requires general manipulation strategies learned from robotic data. Laundry Basket and Make Bed also exhibit performance degradation when cross-embodiment data is removed, but are generally less sensitive to other changes in the data mixture.

> **译文：** 对于“物品入抽屉”，移除跨本体数据（ME 或 CE）或互联网数据（WD）均会导致性能大幅下滑，全部移除时退化最严重——该任务需要识别和理解极为广泛的日常物体，而这类知识需要从多样化数据源中习得。相比之下，“餐具入水槽”对移除互联网数据（WD）相对鲁棒，但移除跨本体数据（ME 或 CE）时明显下降，印证了该任务主要依赖从机器人数据中学得的通用操作策略。“衣物入洗衣篮”和“整理床铺”在移除跨本体数据时也出现退化，但对其他数据配比变化敏感度较低。


#### 高层模型分析（High-level model analysis）

**Fig. 17: Per-task performance breakdown for high-level inference methods. We evaluate the full $\pi_{0.5}$ model and various high-level inference baselines across four representative household tasks.**

> **图 17：** 高层推理方法的单任务性能拆分。我们在四项代表性家务任务上评估了完整 $\pi_{0.5}$ 模型与各类高层推理基线。

For a more granular view of how different high-level inference methods affect specific task categories, we again provide a per-task breakdown (Figure 17). We evaluate the full $\pi_{0.5}$ model and all high-level inference baselines across four representative tasks: Items in Drawer, Dishes in Sink, Laundry Basket, and Make Bed. The results show that explicit high-level inference improves performance across tasks, with the full $\pi_{0.5}$ model achieving the best overall results.

> **译文：** 为了更细致地观察不同高层推理方法对各类任务的影响，图 17 同样给出了单任务拆分结果。在全部四项任务上，显式高层推理普遍提升表现，且完整 $\pi_{0.5}$ 模型取得最佳综合成绩。

For Items in Drawer and Dishes in Sink, high-level inference is critical: performance drops substantially with the no HL variant, indicating the importance of structured subtask prediction and long-horizon planning. In these two tasks, the $\pi_{0.5}$ model also outperforms GPT-4 HL, showing the benefit of in-domain fine-tuning and demonstrating that the high-level model learns strategies that help the low-level policy succeed. In Items in Drawer, performance also declines sharply when web data is removed — this echos the result from the co-training recipe ablation and highlights the importance of semantic knowledge for generalizing to less seen objects. For Laundry Basket and Dishes in Sink, the model is less sensitive to the choice of the high-level policy. These tasks are either relatively shorter in horizon or require less detailed semantic reasoning.

> **译文：** 在“物品入抽屉”和“餐具入水槽”两项任务上，高层推理尤为关键：`no HL` 变体性能大幅下滑，说明结构化子任务预测与长时程规划不可或缺；在这两项任务上 $\pi_{0.5}$ 也优于 `GPT-4 HL`，表明领域内微调的价值以及高层模型学会了真正帮助底层策略成功的策略。此外，在“物品入抽屉”上移除互联网数据后性能急剧下降，与协同训练配方消融的结论相呼应，再次强调了语义知识对泛化至生僻物体的重要性。对于“衣物入洗衣篮”和“餐具入水槽”，模型对高层策略选择的敏感度相对较低，因为这些任务时域相对较短或所需的细粒度语义推理较少。


### 附录 A-E、模型技术细节（A-E. Model technical details）

The $\pi_{0.5}$ model builds upon $\pi_{0}$ and adopts the PaliGemma VLM [5] as the backbone for visual-language understanding as well as an “action expert” for fast action generation. The VLM backbone takes in a sequence of images $[\mathbf{I}^{1}_{t},\dots,\mathbf{I}^{n}_{t}]$ and a language prompt $\ell$ as in $\pi_{0}$ , but also the robot’s proprioceptive state $q_{t}$ in tokenized form and tokenized actions [64], which will be auto-regressively predicted. The action expert is a smaller transformer that takes in a sequence of noisy action tokens $\mathbf{a}_{t:t+H}^{\tau,\omega}$ for an action horizon of 50, i.e. $H=49$ , and is trained with the flow matching objective. The noisy action chunk (with action dimension $d$ ) is first projected to the transformer embedding dimension using a single linear layer. Unlike $\pi_{0}$ that fuses the flow-matching timestep $\tau$ with the noisy action before being fed into the transformer, $\pi_{0.5}$ uses a separate MLP for projecting $\tau$ only and then applies adaptive RMSNorm to inject the timestep information to each layer of the action expert. The timestep MLP takes in the form of $\mathrm{swish}(W_{2}\cdot\mathrm{swish}(W_{1}\cdot\phi(\tau)))$ , where $\phi:\mathbb{R}\to\mathbb{R}^{w}$ is a sinusoidal positional encoding function [79] and $W_{1},W_{2}\in\mathbb{R}^{w\times w}$ . The action expert outputs action tokens $y^{a}_{1:H}$ , which are then decoded into the target vector field using a final linear projection.

> **译文：** $\pi_{0.5}$ 模型建立在 $\pi_0$ 之上，采用 PaliGemma VLM [5] 作为视觉-语言理解主干网络，并配备一个用于快速动作生成的“动作专家”。与 $\pi_0$ 一样，VLM 主干接收图像序列 $[\mathbf{I}^1_t,\dots,\mathbf{I}^n_t]$ 和语言提示 $\ell$，但同时以 token 化形式接收机器人本体感知状态 $q_t$ 及 token 化动作 [64]（用于自回归预测）。动作专家是一个较小的 Transformer，接收动作时域为 50（即 $H=49$）的加噪动作 token 序列 $\mathbf{a}_{t:t+H}^{\tau,\omega}$，并以流匹配目标训练。加噪动作分块（动作维度为 $d$）先经由单个线性层投影至 Transformer 嵌入维度。与 $\pi_0$ 在送入 Transformer 前将流匹配时间步 $\tau$ 与加噪动作拼接融合不同，$\pi_{0.5}$ 使用一个独立的 MLP 仅对 $\tau$ 进行投影，再通过自适应 RMSNorm（adaptive RMSNorm）将时间步信息注入动作专家的每一层。该时间步 MLP 形式为 $\mathrm{swish}(W_2\cdot\mathrm{swish}(W_1\cdot\phi(\tau)))$，其中 $\phi:\mathbb{R}\to\mathbb{R}^w$ 为正弦位置编码函数 [79]，$W_1,W_2\in\mathbb{R}^{w\times w}$。动作专家输出动作 token $y^a_{1:H}$，再经最终线性投影解码为目标向量场。

The dimensions of the two transformers are the same as $\pi_{0}$ : {width=2048, depth=18, mlp_dim=16,384, num_heads=18, num_kv_heads=1, head_dim=256} for the 2B VLM initialized from PaliGemma weights, and the same except for {width=1024, mlp_dim=4096} for the action expert with 300M parameters.

> **译文：** 两个 Transformer 的维度配置与 $\pi_0$ 一致：由 PaliGemma 权重初始化的 2B 语言模型主干为 `{width=2048, depth=18, mlp_dim=16384, num_heads=18, num_kv_heads=1, head_dim=256}`；参数量为 300M 的动作专家仅将宽度与 MLP 维度调整为 `{width=1024, mlp_dim=4096}`。

Embeddings from the VLM and action expert interact only through self-attention. A full prefix mask is used on images, prompt tokens, and proprioceptive state; FAST action tokens attend to this prefix and auto-regressively on previous action tokens. Embeddings from the action expert embeddings attend to the prefix and to one another, but do not attend to FAST action tokens to avoid information leakage between the two representations of actions. In effect, information flows unidirectionally from the VLM to the action expert; no VLM embedding attends to the action expert. An example of the attention mask at each layer is visualized in Figure 18.

> **译文：** VLM 与动作专家的嵌入仅通过自注意力层交互。图像、提示词 token 与本体感知状态使用全前缀双向掩码；FAST 动作 token 关注该前缀并对其之前的动作 token 施加自回归因果掩码；动作专家的嵌入关注前缀及彼此，但不关注 FAST 动作 token，以避免两种动作表征之间发生信息泄漏。实质上，信息从 VLM 单向流向动作专家，没有任何 VLM 嵌入关注动作专家。每层注意力掩码模式示例如图 18 所示。

**Fig. 18: Example of the $\pi_{0.5}$ attention masking pattern.**

> **图 18：** $\pi_{0.5}$ 注意力掩码模式示例。

We follow $\pi_{0}$ for sampling the flow-matching timestep $\tau$ . In summary we deviate from standard uniform sampling $\tau\sim\mathcal{U}(0,1)$ [50, 54] or methods emphasizing midrange timesteps [27], and instead use a time-step sampling distribution that emphasizes low time-steps [8], given by $p(\tau)=\mathrm{Beta}(\frac{s-\tau}{s};\alpha=1.5,\beta=1)$ . Timesteps above the threshold $s$ are excluded from sampling, as they are not needed if the integration step $\delta$ satisfies $\delta>1-s$ . We use $s=0.999$ in our experiments, which accommodates up to 1,000 integration steps ( $\delta>0.001$ ).

> **译文：** 流匹配时间步 $\tau$ 的采样策略沿用 $\pi_0$：不同于标准的均匀采样 $\tau\sim\mathcal{U}(0,1)$ [50, 54] 或侧重中间时间步的采样 [27]，我们采用侧重低时间步（高噪声）的采样分布 [8]，即 $p(\tau)=\mathrm{Beta}(\frac{s-\tau}{s};\alpha=1.5,\beta=1)$。高于阈值 $s$ 的时间步不予采样（只要积分步长满足 $\delta>1-s$ 即可）。实验中取 $s=0.999$，支持多达 1,000 个积分步（$\delta>0.001$）。

We apply image augmentation (random crop, resizing, rotation, and color jittering) to all input images using the following hyper-parameters and in this order

> **译文：** 我们对所有输入图像依次施加以下超参数的图像增强（随机裁剪、缩放、旋转和色彩抖动，具体增强代码见下方及原文 PDF 附录 A-E）：
