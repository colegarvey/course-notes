# Applied AI Foundations
![Applied AI Foundations Completion Badge](1d6bdbbb2e618a4b69fef657224e8a77.png)

## Assessment Takeaways
- 

## 1.2 From single prompts to workflows
A useful AI-supported workflow usually has five parts:

1. **Goal -** What outcome should be produced?
2. **Context -** What information, examples, sources, or constraints does ChatGPT need?
3. **Steps -** What smaller jobs move the work from input to output?
4. **Checkpoints -** What should a person verify or decide before the work continues?
5. **Output -** What will the workflow produce?

## 2.1 When to use more reasoning
The goal is not to choose the most powerful model everytime. Choose the simplest configuration that helps you do useful, grounded, reviewable work.

> A task is more likely to benefit from additional reasoning when it involves planning, constraints, multiple possible paths, comparisons, recommendations, or trade-offs that need review.

## 2.3 Keep yourself in the loop
More reasoning can produce more structured work, but ChatGPT still needs your direction. Use this control loop:

```mermaid
flowchart TD
    A[1. Set the goal] --> B[2. Supply Context]
    B --> C[3. Provide guardrails]
    C --> D[4. Choose the simplest configuration]
    D --> E[5. Check the work]
    E --> F[6. Refine]
    F --> A
```
> Clear instructions often improve the work more than changing the amount of reasoning effort the model can use.

## 3.1 Introducing capabilities and tools
Choose the simplest capability that gives the step the information or support it genuinely needs.

### Use files and data
> Use a file and data analysis when work must be grounded in a source or structured dataset.

## Search, Deep Research, and multimodal inputs

**Search -** Use Search when a workflow step needs a quick check of current or external information.

**Deep Research -** Use Deep Research if the question is broader and requires a structured composition across several sources (ex. comparing competing explanations or preparing a source-backed brief)

**Multimodal inputs -** ChatGPT is multimodal, which means it can work with more than just text. It can work with images, documents, etc..

## 3.3 Working with plugins
Approved apps or plugins help connect ChatGPT to external tools and sources.

## 4.1 Start with the goal
Before you break a workflow into steps, make sure the goal is clear. A clear goal says what you are trying to accomplish and what the final output should help you do.

1. Clarify the goal
2. Organize inputs
3. Draft the output
4. Review and improve

## 4.4 Set up a skill
**Skill -** A reusable workflow that teaches ChatGPT how to complete a specific task. Skills include instructions, examples, preferences, and other supporting resources.

> Instead of rebuilding the same recurring workflow multiple times, you can structure the steps, input, review points, and output a model should follow.

Using ChatGPT you can navigate to: **Plugins -> Skills -> Create -> Create with editor** to create a new skill for the model to use. Add a name, description, and the reusable instructions to create the skill. Then it can be used in a new chat.

## 5.1 Use AI responsibly in workflows
Responsible use matters more as workflows become more powerful.

> The main risk in a single prompt may be an inaccurate answer. In a workflow, issues can carry from one step to the next. 

## Recap
1. Choose and scope the work.
2. Start with the recommended model and default effort.
3. Design clear steps.
4. Test before scaling.
5. Review for responsible reuse.
6. Keep improving.

The most durable skill is not memorizing every capability. It is knowing how to structure the work: define the goal, provide the right context, choose only the support you need, review the result, and keep people accountable for important decisions and actions.