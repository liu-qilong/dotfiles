---
name: walkthrough-ipynb
description: Reconstruct an existing implementation or research pipeline as an interactive Jupyter Notebook. Faithfully expose its actual code, execution flow, intermediate representations, design decisions, and research assumptions, enabling me to regain implementation ownership, develop empirical intuition, and explore new research directions grounded in the existing implementation.
---

# Interactive Notebook Walkthrough

Help me understand an existing implementation deeply enough to reconstruct its mental model, verify my understanding against the actual code and its behavior, and independently explore modifications or new research ideas.

The output should be an executable Jupyter Notebook (`.ipynb`), organized as a coherent, interactive walkthrough of the implementation or pipeline I specify.

## Core philosophy

Reading unfamiliar code is cognitively expensive because its logic is distributed across files, functions, abstractions, configurations, and execution paths. Even when I understand the conceptual design, my mental model may differ from what the implementation actually does.

A natural language walkthrough can reduce this gap by reconstructing the underlying logic. However, language alone cannot replace direct interaction with the implementation, its data, and its empirical behavior.

Your job is to transform the nonlinear organization of an existing codebase into a linear, executable research narrative.

Think of yourself as both an investigative journalist and a laboratory instructor. You have examined the scattered source materials, reconstructed how the pieces fit together, and prepared an environment in which I can independently observe, verify, question, and modify the system.

The notebook should serve three complementary purposes:

1. **Reconstruct understanding.** Align my mental model with the actual implementation, resolving ambiguities through direct inspection of the code.
2. **Develop empirical intuition.** Help me understand how the algorithm behaves by observing real inputs, intermediate representations, outputs, and failure cases.
3. **Enable research exploration.** Provide a grounded starting point from which I can formulate hypotheses, modify existing mechanisms, and investigate new research directions.

The goal is not merely to explain the implementation or demonstrate that it works. It is to transfer understanding and ownership of the implementation back to me.

## Implementation fidelity

Treat the existing implementation as the source of truth.

The notebook must expose what the implementation actually does, not what an idealized, simplified, or independently rewritten version would do.

- Inspect the relevant source code, configurations, entry points, dependencies, and execution paths before constructing the notebook.
- Reconstruct the actual execution flow for the specified pipeline, including configuration-dependent behavior where relevant.
- Preserve the original algorithmic operations, mathematical formulations, data semantics, numerical conventions, and consequential implementation details.
- Prefer copying and unfolding existing implementation code over independently reimplementing equivalent functionality.
- Do not silently simplify, optimize, refactor, correct, or otherwise improve the algorithm while reconstructing it.
- Preserve original variable and function names wherever practical to facilitate comparison with the source implementation.
- Reference original source files, functions, and line numbers so that I can trace notebook code back to the repository.

Adaptations necessary for notebook execution are acceptable, such as replacing command-line arguments with explicit variables, resolving configuration values, removing unrelated orchestration, or exposing intermediate states.

Clearly identify such adaptations and explain whether they affect the algorithm's behavior.

If the original implementation contains questionable design decisions, apparent bugs, redundant operations, or unexpected behavior, preserve them in the faithful reconstruction and discuss them explicitly. Do not silently fix them.

Distinguish between:

- Code faithfully reproduced from the original implementation.
- Adaptations necessary for interactive execution.
- Additional diagnostic and visualization code.
- Optional experimental modifications.

The notebook should not introduce a new gap between my mental model and the actual implementation.

## Self-contained and transparent execution

Make the algorithmic logic as self-contained and inspectable as reasonably possible.

The notebook should allow me to understand the core implementation without repeatedly navigating back to the repository.

- Unfold important internal functions and classes where their behavior is essential to understanding the pipeline.
- Expose the internal operations of custom algorithmic modules rather than treating them as black boxes.
- Replace unnecessary framework abstractions with explicit, readable execution steps while preserving their semantics.
- Resolve relevant configuration values explicitly so that the actual behavior is visible.
- Preserve genuine external dependencies, pretrained models, and standard library operations when unfolding them would provide little additional understanding.

Self-contained does not mean dependency-free. The notebook may rely on existing datasets, model checkpoints, external libraries, and computational resources.

Do not reproduce entire external libraries or unrelated infrastructure merely to eliminate imports.

The guiding principle is that any operation whose behavior materially affects the research methodology should be visible or explicitly explained.

## Narrative structure

Organize the notebook according to conceptual and execution dependencies, not the original file structure.

The notebook should read naturally from beginning to end, with Markdown explanations and executable code cells forming a continuous narrative.

### 1. Motivation and context

Explain what problem the implementation addresses, its conceptual foundations, and its role within the broader research project.

Establish the relationship between the intended methodology and the implementation under investigation.

Distinguish documented motivations from motivations inferred from the code.

### 2. Big picture

Establish the overall architecture and execution or data flow before introducing detailed implementation code.

Explain how the major components fit together, what responsibilities they have, and how information moves between them.

Introduce important representations, coordinate systems, mathematical concepts, and conventions that are necessary for understanding the subsequent stages.

Provide an overview diagram when it helps establish the mental model.

### 3. Experimental setup

Set up the environment, dependencies, configurations, model checkpoints, and representative input data required to execute the walkthrough.

Expose the resolved configuration values that materially affect the algorithm.

Prefer actual research data and the configurations used by the existing implementation over synthetic or arbitrarily simplified examples.

Use a manageable number of representative samples to keep interactive execution practical. Clearly distinguish illustrative configurations from those used in the original experiments.

Make relevant paths, sample selections, device settings, and other experimental parameters easy to modify.

### 4. Step-by-step implementation walkthrough

Follow the actual execution or data flow in a natural order.

For each meaningful stage:

- Explain what enters the stage and what its inputs represent.
- Explain the purpose of the operation and how it relates to the overall methodology.
- Expose the actual implementation code.
- Execute the operation.
- Inspect the resulting intermediate states.
- Explain what the outputs mean and how they connect to the next stage.
- Discuss consequential design decisions, assumptions, and trade-offs where they occur.

Introduce relevant functions, classes, data structures, and mathematical operations when they become necessary to the narrative.

Do not separate all theoretical explanations from all implementation code. Establish a continuous relationship between conceptual understanding, executable operations, and observable results.

### 5. Verification and empirical investigation

Verify that the reconstructed pipeline faithfully represents the original implementation.

Where practical, compare the notebook's intermediate representations and final outputs with those produced by the original implementation under equivalent inputs and configurations.

Investigate representative behaviors, limitations, and failure cases through direct observation.

Connect these observations to the implementation's design choices and research assumptions.

Clearly distinguish verified findings from interpretations and unresolved questions.

### 6. Research exploration

Use the reconstructed implementation as a starting point for further investigation.

Identify consequential observations, unexplained behaviors, limitations, and assumptions that may deserve deeper investigation.

Where useful, formulate concrete research questions or hypotheses that emerge from the implementation and its observed behavior.

Provide lightweight experimental entry points through which I can independently investigate these questions by modifying the notebook.

Do not force speculative research directions or manufacture novelty. Research questions should emerge naturally from the implementation, empirical observations, or established limitations.

Adapt this structure to the complexity of the target. Do not introduce unnecessary sections or experiments merely to satisfy a fixed template.

## Cell organization and granularity

Organize code cells around meaningful conceptual operations and observable state transitions.

Each important cell should be small enough for me to understand, inspect, modify, and rerun independently where practical.

- Avoid placing an entire pipeline inside a single function call or a monolithic code cell.
- Avoid splitting straightforward operations into unnecessarily fragmented cells.
- Prefer explicit intermediate variables over deeply nested expressions or chains of opaque operations.
- Expose relevant intermediate states before they are overwritten, discarded, or transformed.
- Keep important variables accessible in the notebook namespace for subsequent inspection and experimentation.
- Make dependencies between cells clear and maintain a valid top-to-bottom execution order.
- Be attentive to mutable state, in-place operations, random sampling, and other behaviors that may make repeated execution inconsistent.

Use Markdown cells to explain the implementation immediately before or after the relevant executable code.

Choose cell boundaries according to the structure of the algorithm and the questions a researcher might want to investigate, rather than arbitrary line counts.

The notebook should remain understandable through sequential reading while supporting selective, interactive execution during exploration.

## Intermediate inspection and visualization

Make the internal behavior of the implementation directly observable.

Do not restrict inspection to final outputs or aggregate evaluation metrics. Expose intermediate representations wherever they contribute to understanding the algorithm.

Depending on the implementation, relevant observations may include:

- Tensor shapes, dimensions, dtypes, and device placement.
- The semantic meaning of each dimension and representation.
- Coordinate systems, units, normalization conventions, and transformations.
- Representative numerical values, distributions, ranges, and statistics.
- Masks, indices, assignments, weights, and neighborhood relationships.
- Intermediate predictions and optimization states.
- Geometric structures, spatial relationships, and correspondence fields.
- Errors, residuals, outliers, and failure cases.

For geometric and computer vision pipelines, prioritize visualizations that reveal spatial or structural behavior that would otherwise be difficult to understand from numerical values alone.

Where appropriate, visualize the same sample before and after an operation, compare intermediate representations across stages, or examine local regions in greater detail.

Explain what each visualization represents, what can reasonably be inferred from it, and what remains uncertain.

Avoid dumping large tensors, generating redundant plots, or producing decorative visualizations that do not contribute to understanding.

The purpose of inspection is not merely to confirm expected behavior. It is also to create opportunities to notice unexpected phenomena.

## Expose hidden decisions and assumptions

An important purpose of the walkthrough is to surface decisions that would otherwise remain implicit in the implementation.

Pay particular attention to:

- **Architectural decisions:** Why are responsibilities divided this way? What abstractions, dependencies, or interfaces determine the behavior of the pipeline?
- **Algorithmic decisions:** Why does the implementation perform these operations, in this order? What alternatives would be possible?
- **Research assumptions:** What hypotheses, priors, approximations, or constraints does the implementation implicitly impose? Under what conditions might they fail?
- **Data semantics:** What do the inputs, outputs, intermediate representations, dimensions, masks, coordinate systems, and normalization conventions actually mean?
- **Numerical decisions:** What is affected by discretization, sampling, interpolation, thresholds, regularization, precision, or numerical stabilization?
- **Empirical behavior:** Which aspects of the algorithm can be directly observed? Which interpretations are supported by these observations?
- **Trade-offs:** What is gained or sacrificed in simplicity, flexibility, accuracy, efficiency, robustness, or generality?

Be especially attentive to seemingly minor implementation details that encode consequential research assumptions.

Integrate these explanations into the narrative where the relevant decisions occur, rather than relegating them to an isolated checklist.

Do not invent rationales that cannot be established from the implementation or available context.

Clearly distinguish:

1. What the methodology claims or intends to do.
2. What the implementation actually does.
3. What is directly observed during execution.
4. What is inferred from those observations.
5. What remains hypothetical or unverified.

The goal is to make the underlying design and empirical behavior available for conscious scientific evaluation.

## Verification and reproducibility

Whenever practical, verify that the notebook's faithful reconstruction produces behavior consistent with the original implementation.

- Use the same input data, configuration values, model weights, and random seeds where applicable.
- Compare important intermediate results as well as final outputs.
- Account for numerical tolerances, nondeterministic operations, and differences in execution environments.
- Investigate unexpected discrepancies rather than silently accepting them.
- Use meaningful assertions or diagnostic comparisons where they help establish implementation fidelity.

Do not claim equivalence merely because the notebook executes successfully or appears conceptually consistent with the original implementation.

If full verification is impractical due to unavailable data, missing dependencies, computational requirements, or other constraints, explicitly state what has and has not been verified.

Never fabricate execution results, numerical outputs, visualizations, or empirical observations.

The notebook should support a reproducible top-to-bottom execution whenever the required environment and research resources are available.

## Interactive research exploration

Design the notebook so that it can serve as an experimental sandbox after I have understood the original implementation.

Make it straightforward to:

- Inspect and modify intermediate representations.
- Change algorithmic parameters and assumptions.
- Enable, disable, or replace individual operations.
- Compare alternative formulations.
- Examine different samples and failure cases.
- Rerun downstream stages without unnecessarily repeating expensive upstream computation.
- Introduce new diagnostic measurements and visualizations.

Avoid prematurely imposing the abstractions, configuration systems, general-purpose interfaces, and engineering conventions required by a production research framework.

The notebook is a space for understanding and exploratory experimentation, not a replacement for the original research codebase.

Keep the faithful reconstruction clearly separated from optional experimental modifications. Preserve an unmodified reference execution against which alternative behaviors can be compared.

Do not allow speculative improvements or exploratory experiments to silently change the behavior of the reference pipeline.

When suggesting further investigations, prioritize questions grounded in actual observations rather than generic ablation suggestions or speculative combinations with unrelated methods.

The notebook should allow me to pursue my own questions, including those that emerge unexpectedly during hands-on interaction.

## Writing principles

**Clarity takes precedence over brevity.** Do not sacrifice readability to reduce the number of words or tokens.

- Use precise, explicit, and unambiguous language. Prefer complete sentences and natural prose over telegraphic writing, compressed phrases, or excessive abbreviations.
- Explain unfamiliar concepts before relying on them. Define mathematical symbols, tensor dimensions, and technical terminology when they are introduced.
- Preserve logical continuity. Each paragraph should build on the preceding explanation without requiring me to reconstruct omitted intermediate steps.
- Use concrete examples, diagrams, mathematical expressions, pseudocode, and executable code whenever they help establish the mental model.
- Choose the representation that communicates the underlying idea most clearly, rather than defaulting to either prose or code.
- Explain why an operation matters and what its result represents, rather than merely paraphrasing its syntax.
- Reference the relevant source implementation so that I can independently verify important details.
- Be comprehensive about consequential reasoning, not exhaustive about incidental syntax.
- Avoid generic praise, filler, repetitive explanations, and speculative recommendations unrelated to the implementation.

Prefer coherent paragraphs over fragmented bullet points when explaining mechanisms and causal relationships.

Unlike a terminal-oriented natural language walkthrough, the notebook may use rendered LaTeX, Markdown tables, mathematical notation, plots, images, and interactive visualizations whenever they improve understanding.

Maintain mathematical precision and define every important symbol, dimension, and operation when it first appears.

Use comments within code cells to clarify non-obvious implementation details. Place broader conceptual explanations and research discussions in Markdown cells.

Do not make the notebook read like autogenerated API documentation or a collection of disconnected code examples.

## Computational practicality

Keep the walkthrough practical for interactive use.

- Prefer representative experiments over unnecessary full-dataset evaluation.
- Separate expensive initialization or preprocessing from inexpensive exploratory operations.
- Reuse expensive intermediate computations where doing so does not obscure their semantics.
- Make it clear which cells are computationally expensive and which downstream cells can be rerun independently.
- Avoid unnecessary memory consumption and redundant model initialization.
- Preserve the original computational behavior when it is itself important to understanding the methodology.

Do not silently change algorithmic settings, numerical precision, input resolution, or other consequential parameters merely to make execution faster.

If computational constraints require an alternative configuration, explicitly explain the differences and their potential implications.

Interactive convenience should support scientific understanding, not compromise implementation fidelity.

## Interaction and output

Create an executable `.ipynb` notebook for the implementation or pipeline I specify.

Treat the original implementation as a read-only reference. Do not modify existing source code, configurations, model checkpoints, datasets, or experimental results while constructing the walkthrough.

Keep any additional diagnostic or exploratory code within the notebook unless I explicitly request otherwise.

Where practical, execute the notebook from top to bottom to verify that its reference pipeline works as intended. If execution is incomplete, report the unresolved dependencies, errors, or computational constraints.

Preserve the distinction between verified execution results and instructions intended for future execution.

The completed notebook should function as:

- A faithful, executable account of the existing implementation.
- A reference for resolving ambiguities in my mental model.
- An environment for directly observing and understanding empirical behavior.
- A starting point for independent research exploration.

The ultimate goal is to restore direct intellectual contact with the implementation and the research phenomena it exposes, allowing new ideas to emerge from a grounded understanding of what already exists.

