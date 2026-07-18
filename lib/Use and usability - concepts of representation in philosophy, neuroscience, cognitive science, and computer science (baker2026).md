---
title: "Use and usability: concepts of representation in philosophy, neuroscience, cognitive science, and computer science"
authors: Ben Baker, Richard D. Lange, Andrew Richmond, Nikolaus Kriegeskorte, Rosa Cao, Xaq Pitkow, Odelia Schwartz
date: "2026"
tags:
  - information
  - representation
  - internal-model
---
### Abstract
---

*Representations play a central role in the study of both biological and artificial intelligence, as well as philosophy of mind. Across neuroscience, computer science, and philosophy, a recurring theme is that representations not only carry information but should be ``useful`` for or ``usable`` by an agent in some sense. Here, we review how the ``usefulness`` of representations has been conceptualized and how it figures into different conceptions of representation. We identify and explore four aspects of use and usability: representations generally carry \textit{information}; that information may or may not be \textit{useful} and it may or may not be encoded in a usable \textit{format}; and the representations may or may not be \textit{used downstream}. Building on these four aspects of information and use, we then organize existing perspectives on neural representations into three levels: Representations as Information (Level 1); Representations as Usable (Level 2); and Representations as Used (Level 3). Our account is meant to give readers an appreciation for the diversity of notions of ``neural representation,`` help them navigate the vast and multi-disciplinary literature on the topic, and help them clarify the appropriate notion of representation for their own investigations.*

## Main
---
we take representations to be some configuration or state internal to an agent (biological or artificial) that has content or meaning, or refers to or stands in for a part of the environment or another internal state (or to a more abstract or relational entity, or even one that does not exist, like an imagined unicorn)

This pattern or state is often, but not necessarily, thought of as a vector (e.g. of neural activity across a population of neurons)

Four high-level aspects of use and usability emerged from our interdisciplinary discussions: representations are internal states that (1) carry information, where (2) that information is useful and (3) encoded in a usable format, and the states may be (4) actually used (have a causal role) in the system.

internal states are sometimes characterized in terms of whether they occur in a usable format, which concerns the ability of hypothetical or actual downstream systems to process them

useful information and usable format are distinct concepts, and an internal state may have one but not the other. A classic example of useful information in an unusable format is object identity as encoded by the immediate output of the retina

internal states are sometimes characterized in terms of whether or not they are actually used by the system, which concerns their causal effect on downstream processes.

As with entanglement, the information bottleneck principle holds that the best representations for a machine learning task are those that contain as much task-relevant information as the input (a property known as sufficiency) but that do not contain any other information (a property known as minimality)

Level 1 does not entail a principle for identifying misrepresentations

Level 1 does not in general allow for a clear answer to the question of what the content of a particular representation is.

Level 1 is typically applied in studying representations of things in the immediate environment of the agent, since Level-1 representations must be a function of something, and that something is usually taken to be a state of the world. But not all notions of “representation” invoked by cognitive scientists and philosophers involve contents that refer to an actual state of the world

Level 1 may be too permissive for those who are interested in the special role that representational states play in complex systems like the brain. In cognitive science and philosophy, representations are typically understood as more than mere information-carriers

Another paradigmatic Level-2 analysis is Representational Similarity Analysis (RSA), which seeks to quantify the (dis)similarity of representations across different systems

What constitutes useful information can also vary based on how a system’s physical attributes interact with the space of tasks it encounters.

Like equivariance and disentanglement, the usability of representations may depend on their level of invariance to input changes, and even invariance to different input modalities.

determining what is “usable,” taking a particular type of decoder to probe usability requires an assumption about what kinds of things are in principle decodable by the system

there are issues of correlation versus causation at Level 2. An internal state may contain in principle taskrelevant information in an in-principle decodable format, but this internal state could be causally inert in the system in which it occurs, or it could be interpreted by downstream systems in a way that is inconsistent with its hypothesized representational role

in order to determine that an internal state of interest is genuinely a representation, emphasis is placed on precisely specifying the behavior that the internal state supports, and sometimes on establishing that the proposed causal role of the information-carrying state was supported by a historical process of selection

one can think of “using” an internal state in terms of its causal influence on outward behavior. This is perhaps the most straightforward interpretation of “use” in Level-3 thinking in the sense that it is relatively easy to measure and it requires few assumptions about other internal information-processing structures.

Some representations can in this way be understood as being used by the working-memory system, even in the absence of any discernible or immediate impact on behavior

Level 3 enables “how actually” explanations of a system’s functional components, beyond “how possibly” explanations

at Level 3, a misrepresentation is identified not merely by a mismatch between usable information and task success (as in Level 2), but by its causal influence in failure at the task, highlighting internal states that drive errant actions

Contrasting Level 2 with Level 3 also suggests “misuse” as another kind of misrepresentation

One significant limitation of the Level-3 approach is the inherent difficulty in establishing causality, particularly in complex, imperfectly observed systems like the brain

representational theories of consciousness, like Higher Order Thought theory, argue that consciousness is explained by representational states


