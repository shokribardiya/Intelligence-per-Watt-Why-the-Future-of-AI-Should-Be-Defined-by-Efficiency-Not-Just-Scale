# Intelligence-per-Watt-Why-the-Future-of-AI-Should-Be-Defined-by-Efficiency-Not-Just-Scale
A technical perspective from OBLIVION on computational efficiency, intelligent architectures, local AI, and the next generation of AI systems.
Intelligence per Watt: Why the Future of AI Should Be Defined by Efficiency, Not Just Scale

A technical perspective from OBLIVION on computational efficiency, intelligent architectures, local AI, and the next generation of AI systems.

OBLIVION — Intelligence. Engineering. Systems.
<img width="1661" height="947" alt="file_00000000cd8481f4a4e218020b0d6c77" src="https://github.com/user-attachments/assets/eef7129c-cf16-4a42-95fe-621c24d4461a" />

The artificial intelligence industry has become increasingly associated with scale.

Larger models. Larger clusters. More GPUs. More memory. Larger datasets. Increasingly complex infrastructure. More electricity, more cooling capacity, and more computational resources.

These developments have produced remarkable results. Modern frontier models can perform tasks that would have seemed extraordinarily difficult only a few years ago. Their capabilities represent significant progress in machine learning, distributed computing, and large-scale infrastructure engineering.

However, there is a question we believe deserves considerably more attention:

How much intelligence can a computational system deliver relative to the resources it consumes?

At OBLIVION, we believe this question should become one of the central considerations in evaluating the progress of artificial intelligence.

We are not arguing against larger models, advanced hardware, or distributed computation. We are questioning the assumption that increasing computational scale should remain the primary definition of progress.

The next meaningful advancement in AI may not necessarily be a model that requires another enormous cluster. It may be a system that achieves comparable practical capability with substantially less energy, memory, and computational overhead.

This distinction is important.

1. Computational Scale Is Not the Same as Computational Intelligence

A model's capability and the resources used to produce that capability are two different dimensions.

Consider two hypothetical systems.

System A achieves excellent results through substantial computational infrastructure, multiple accelerators, large memory allocations, and high power consumption.

System B performs a specific set of tasks at a comparable quality level using a considerably smaller computational budget.

Which system is more advanced?

There is no universally correct answer without defining the task, reliability requirements, hardware, and measurement methodology.

But from the perspective of computational efficiency, System B represents an important engineering achievement.

Its significance is not that it necessarily possesses greater intelligence. Its significance is that it achieves a useful level of capability with a smaller resource requirement.

This is where we believe the industry needs a more complete definition of progress.

A model should not be evaluated exclusively through benchmark scores or parameter counts. We should also investigate the computational cost of obtaining those results.

A useful distinction is:

- Capability: What can the system accomplish?
- Efficiency: What resources are required to accomplish it?
- Reliability: How consistently can it accomplish the task?
- Accessibility: What hardware and infrastructure are necessary to run it?
- Scalability: Can its capabilities expand without a disproportionate increase in resource consumption?

These dimensions should be examined together.

2. Intelligence per Resource: A More Complete Evaluation Framework

We use the concept of Intelligence per Resource to describe a direction of research and engineering.

It is not a single standardized benchmark or a claim that one mathematical formula can fully measure intelligence.

It is an evaluation philosophy.

A practical assessment should consider several dimensions.

Energy efficiency

How much energy does a system consume while completing a defined task?

Measuring electricity consumption per successful task can provide more meaningful information than simply reporting the theoretical power requirements of an accelerator.

For example, energy per task can be expressed in watt-hours, provided the measurement includes the relevant components and clearly defines the system boundary.

Inference and training should also be evaluated separately. Their computational requirements and energy profiles are substantially different.

Memory efficiency

How much RAM and VRAM are required to run the system?

A model that can operate within limited memory has significant practical advantages. It becomes accessible to more users, can run on more affordable hardware, and offers greater deployment flexibility.

Memory efficiency is particularly important for local AI environments.

Computational efficiency

How much computation is required to produce a useful result?

This involves more than parameter count. Architecture, attention mechanisms, quantization, context management, memory access, batching, and runtime implementation can all influence the actual computational cost.

Performance under constrained hardware

A system should also be evaluated on realistic hardware configurations.

A model that performs well only with an extensive accelerator infrastructure has a different deployment profile from one capable of delivering useful results on a consumer workstation.

Neither category is inherently superior. They solve different engineering problems.

However, the ability to maintain useful performance under constrained hardware is an important achievement in its own right.

Reliability and quality

Efficiency without quality is not progress.

A system that produces inexpensive but unreliable results cannot be considered a successful efficiency improvement.

The objective is to reduce unnecessary computational requirements while preserving the quality, reliability, and suitability of the output.

3. The Human Brain as an Engineering Reference

One of the most interesting references in this discussion is the human brain.

The human brain operates using a relatively small amount of power compared with the electrical infrastructure required by large-scale AI computing facilities.

Its operation demonstrates an extraordinary form of biological energy efficiency.

However, comparing an artificial neural network directly with the human brain requires caution.

They have different architectures, operating principles, memory mechanisms, learning processes, and workloads. A direct comparison based solely on watts would be scientifically misleading.

Nevertheless, the broader question remains relevant:

Why should the development of intelligent computational systems be permanently associated with increasing energy consumption and infrastructure requirements?

Biological intelligence gives us a reason to investigate alternative computational approaches.

Rather than treating more hardware as the only available path, we should continue exploring better architectures, more efficient memory systems, sparse computation, adaptive processing, and systems that activate only the resources required by a particular task.

The objective is not to imitate every aspect of biology.

It is to recognize that intelligence and resource consumption are not necessarily required to grow at the same rate.

4. Smaller Models and the Importance of Efficient Architecture

Open-weight and locally executable models have made an important contribution to this discussion.

Models such as GPT-OSS 20B and Gemma 4 12B illustrate the category of systems that developers can investigate and operate within more constrained environments than large, centralized AI infrastructure.

Their importance should not be reduced to parameter count.

The actual value of a model depends on what it can accomplish under a specific deployment configuration.

Quantization, hardware acceleration, context length, runtime implementation, memory allocation, and task selection can substantially influence the final result.

A smaller model may be preferable for a particular workflow because it is sufficiently capable, significantly easier to deploy, and more economical to operate.

A large model may remain preferable for another task requiring broader reasoning or capabilities.

We do not believe that every smaller model is automatically more efficient, or that every larger model is unnecessarily expensive.

Our position is more precise:

The correct model is not necessarily the largest available model. It is the model that delivers the required capability at an appropriate computational cost.

This also changes how we approach AI software development.

Instead of relying on one model to perform every operation, a system can distribute responsibilities across specialized components.

One model can interpret a request. Another can support an analysis. A coordinator can organize execution. Tools can perform deterministic operations. A verification layer can inspect the resulting artifacts.

Such an architecture may reduce unnecessary model calls and make better use of available computational resources.

However, orchestration itself has costs. Additional model calls, communication, tool execution, and context transfer can increase latency and energy consumption.

Therefore, multi-model collaboration must be measured rather than assumed to be more efficient.

5. From Model-Centric AI to System-Level Intelligence

A language model is only one component of an AI product.

The software architecture surrounding it can have a considerable influence on the system's overall performance.

We believe future AI engineering should pay more attention to the relationship between:

- Model architecture.
- Task decomposition.
- Context and memory management.
- Agent coordination.
- Tool execution.
- Permission boundaries.
- Resource allocation.
- Output verification.

A capable model without an effective runtime can still produce an inefficient product.

Likewise, a well-designed runtime can improve the practical utility of models without changing their underlying weights.

This is especially relevant to local AI.

A local-first system should not merely provide a chat window connected to a model running on a personal computer.

It should be able to organize work, manage the available models, allocate tasks, control tool access, preserve user authority over sensitive operations, and produce useful artifacts.

The complete system should be evaluated as an integrated computational architecture.

6. Why We Are Building ANGRA

These ideas are directly related to the direction we are pursuing at OBLIVION.

ANGRA is being developed as a local-first AI desktop environment built around locally operated models and a structured execution architecture.

Its current development line, ANGRA 9.5.4, brings together several components:

- A local Core Runtime.
- Model connectivity through LM Studio.
- An agent execution harness with defined resource budgets.
- Specialist agents for research, software development, analysis, security, and Studio workflows.
- Optional two-model collaboration, with a primary and helper model.
- Workspace and file operations.
- A task sandbox for isolated computational work.
- Approval-controlled workspace modifications and selected operations.
- A Studio environment covering CAD, BIM-style geometry, graphs, mathematics, and molecular or protein visualisation.

These capabilities represent the direction of the current development build. They should not be interpreted as a claim that every possible workflow is already production-validated.

For us, the important architectural question is not simply which model can generate the longest or most impressive response.

It is how an AI environment can use available computational intelligence effectively.

We want to investigate how model collaboration, task distribution, resource budgets, and structured tool execution can work together.

The goal is to create a system in which the user retains control over the environment, models can be selected according to the task, and computational work is organized rather than performed indiscriminately.

Local-first does not automatically mean offline-only. Some research and integrations can require external services. It also does not automatically guarantee lower energy consumption. These properties must be measured for each configuration.

What matters is building the architecture around those constraints instead of ignoring them.

7. Measuring Progress Instead of Advertising It

We believe the next generation of AI products should be evaluated through transparent technical measurements.

For that reason, a meaningful efficiency comparison should specify:

1. The exact model and model version.
2. Hardware configuration, including CPU, GPU, RAM, and VRAM.
3. Quantization and runtime settings.
4. The evaluation task and quality criteria.
5. Energy consumption at the system level.
6. Execution time and output reliability.
7. Memory utilization.
8. The number of model calls and tool operations.
9. Whether the reported result includes orchestration overhead.

A fair comparison must use equivalent tasks and comparable measurement conditions.

We should distinguish between energy consumed by the model itself and the total energy consumed by the complete application.

We should also distinguish between a single successful demonstration and repeatable performance over a meaningful test set.

Without these conditions, statements about superior efficiency are difficult to verify.

We would rather publish a measurable limitation than make an unsupported performance claim.

8. Our Position: Efficiency Is an Engineering Objective

At OBLIVION, we do not define technological progress exclusively through scale.

We are interested in systems that achieve more with carefully allocated resources.

We are interested in architectures that can run locally, operate under hardware constraints, distribute work intelligently, and remain understandable and controllable.

We believe the development of AI should not become an endless competition over who can consume the largest amount of electricity and computational infrastructure.

Increasing scale will continue to have a place in research. Large models are valuable and will remain important.

But another direction deserves equal attention: computational systems that deliver increasingly useful intelligence with less resource overhead.

This is not a rejection of large-scale AI.

It is an argument for a broader definition of technological advancement.

9. ANGRA Desktop: The First Official Product Step from OBLIVION

We are developing ANGRA Desktop as the first formal product initiative that OBLIVION is preparing to introduce publicly.

The desktop application has not yet been released.

On Friday, December 4, 2026, we plan to publicly introduce ANGRA Desktop, marking the first public product milestone for our team.

This introduction is not intended to represent the completion of every long-term objective.

It is the beginning of a product direction that we intend to develop through engineering, testing, feedback, and further iterations.

We have chosen to approach this process carefully.

We believe a first public product should be a real piece of software with defined capabilities and documented limitations, rather than a collection of ambitious promises.

ANGRA is our first step toward bringing our engineering work into a formal public product.

The work will continue beyond its initial introduction.

Conclusion

The future of artificial intelligence should not be defined solely by the size of its models, the number of accelerators behind them, or the amount of electricity required to operate them.

We should also ask how effectively a system transforms computational resources into useful intelligence.

A better architecture, a more efficient model, or a more intelligent execution strategy can represent progress even without increasing the scale of the underlying infrastructure.

For us, the objective is clear:

More useful intelligence. Less unnecessary computation. Better systems engineering.

This is the direction we believe is worth building toward.

OBLIVION

Intelligence. Engineering. Systems.
