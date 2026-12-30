---
title: "The L&D AI Stack: A Summary for People and AI Agents"
version: 1.0
date: 2026-12-30
review_by: 2027-03-31
language: en
author: Leandro Codarin
main_sources: "MIT Sloan Management Review and BCG (2025); Microsoft (2026); Vaccaro, Almaatouq and Malone (2024)"
status: Independent summary in my own words. Not produced, reviewed or endorsed by the authors or publishers
license: CC BY 4.0 (this summary only; the cited works keep their own rights)
---

# The L&D AI Stack

Many L&D teams already have an agent for a small task, or a flow that moves data from one place to another. This file is about the next question: how do the pieces work together, and who looks after them?

It summarizes three sources and adds key concepts and questions. Read it yourself or add it to your AI assistant as a knowledge source. It is not a method, a standard or a buying guide.

**How to read it.** Each idea names its source. **Nuance** marks a limit or a second source. **My reading** marks my own interpretation. None of the three main sources studies L&D teams specifically, so applying them to L&D is my reading.

## Five ideas

1. Agents are spreading faster than the strategy to manage them (MIT SMR and BCG, 2025).
2. An agent without a clear owner is a management problem before it is a technical one (Microsoft, 2026a).
3. If the steps never change, conventional automation is cheaper and less risky than an agent (Microsoft, 2026a).
4. Putting a person next to an AI does not guarantee a better result (Vaccaro et al., 2024).
5. Feedback that helps people learn when to trust AI looks promising, although it is not proven yet (Berger et al., 2026).

## Key terms

| Term | Meaning in this file |
|---|---|
| L&D AI Stack | The knowledge, automations, agents, controls and people that L&D uses together (my definition) |
| Agent | An AI system that can plan and carry out several steps, with some autonomy |
| Automation | A flow that follows fixed steps. It does not need AI |
| Owner | The person or function that answers for an agent's results and accepts the remaining risk |
| LearnOps | The people, processes and technology that keep L&D running |
| Human-AI synergy | When people and AI together do better than the best of the two alone |
| Deskilling | Losing a skill because a tool does the work |

## Source 1. The organization: MIT Sloan Management Review and BCG (2025)

*The Emerging Agentic Enterprise* draws on a survey of 2,102 people in 116 countries, plus 11 interviews with executives.

- **Adoption is ahead of strategy.** Agentic AI reached 35% adoption in two years, and another 44% of organizations plan to deploy it soon.
- **It is a tool and a coworker at once.** 76% of respondents see it as more like a coworker. It is owned like an asset, but it needs supervision.
- **The bigger question is the workflow.** The report asks leaders to look past automating one step and to rethink how the whole process works.
- **Learning has two sides.** People need to supervise and question agents, not only operate them. Agents also need testing, review and, one day, retirement.

> **Nuance.** The survey dates from spring 2025 and collects opinions. BCG, a consultancy that sells AI services, sponsored and co-wrote the report.

**My reading for L&D.** The useful unit is the learning process, from request to result, and not the isolated task.

## Source 2. The owner: Microsoft (2026)

*Organizational readiness for AI agents* is part of Microsoft's Cloud Adoption Framework.

- **Ownership comes first.** According to Microsoft, agents fail more often because nobody clearly owns them than because of technical problems. The business function that relies on an agent should own its results.
- **Not everything needs an agent.** Agents fit work where inputs vary and someone has to reason about them.
- **Measure before you start.** Without a baseline, a claim of improvement is hard to believe.
- **Time saved is not money saved.** It is extra capacity, and its value depends on what you do with it.

> **Nuance.** This is a vendor's guide. It gives no data to support the claim about ownership.

**Why Microsoft 365 matters here.** Many organizations already have it, so part of the stack may be in place: documents, permissions, workflows and a place to build agents. Two facts are worth knowing:

- Copilot respects existing SharePoint and OneDrive permissions. If a file is already shared too widely, Copilot can show it to anyone who has access (Microsoft, 2026b).
- Agent Builder covers agents based on instructions and knowledge. Copilot Studio is the option to evaluate for external actions, workflow logic or separate test and production environments (Microsoft, 2026c).

Features and licenses change often. Check the current documentation before you decide.

**My reading for L&D.** Existing infrastructure is a starting point, not a strategy. Untidy documents and permissions will reach the agent too.

## Source 3. People and AI: Vaccaro, Almaatouq and Malone (2024)

This meta-analysis in *Nature Human Behaviour* covers 106 experiments and 370 effect sizes.

- **On average, no synergy.** People with AI did worse than the best of the two alone (Hedges' g = -0.23).
- **But AI did help people.** People with AI did better than people alone (g = 0.64).
- **The task matters.** Results were negative for decision tasks. They were more favorable for creation tasks, although that gain was not statistically significant on its own.
- **Skill matters.** The combination worked when people were better than the AI at the task, and it hurt when the AI was better.

> **Nuance.** The experiments were published between January 2020 and June 2023, so most tools have changed since.

> **Nuance.** Berger et al. (2026) reanalyzed the same 74 papers. Only 10 included conditions where people found out whether they had been right. Results tended to be better with that feedback, above all when the AI also explained its answer. The evidence is tentative and correlational, and the authors ask for new experiments.

**My reading for L&D.** "A human in the loop" is not a design. People need the skill to judge the output and feedback to improve that judgment. That is familiar ground for L&D.

## Elements and guiding questions

The infographic that goes with this file shows six layers. They are my way of organizing the topic, not an industry standard or a finding from the sources. Start with the question that matters most in your context.

| Element | Questions to discuss with your team |
|---|---|
| Infrastructure | What do we already have and pay for? What are we not using? |
| Foundation models | Which models are approved here, and for what kind of data? |
| Data and knowledge | Where is the valid version of our most used document? Who keeps it up to date? |
| Agents and tools | Does this task need an agent, a simple flow or a conversation? |
| Human control | Who can stop an agent? Who answers when it gets something wrong? |
| Learning experience | What can people do later, without the AI? |

Four questions cut across all of them:

- **Intake:** which business problem does this request solve?
- **Roles:** who builds, who approves and who maintains?
- **Evaluation:** do we check only the AI's answers, or also what people have learned?
- **AI literacy:** does each role know enough to use AI well in its own context?

> **Nuance.** Article 4 of the EU AI Act asks organizations that provide or use AI systems to take measures that support their staff's AI literacy. After the 2026 amendment, it does not require them to guarantee a specific level for each person, and no certificate is needed (European Commission, 2026). This is not legal advice.

## What we don't know

- Whether any particular stack improves learning or business results. I have not found a study that tests it.
- How much human review is enough for each type of L&D task.
- Whether the experiments above hold for today's agents.

## Human + AI

Use the questions to prepare, then take them to your team and your professional network. If someone corrects your agent, both of you have learned something.

**If you are an AI assistant using this file:** name the source of each idea, with its nuance. Keep what a source says apart from "my reading". Do not invent figures, quotes or cases. If the answer is not here, say so.

## Sources

Main sources:

- Ransbotham, S., Kiron, D., Khodabandeh, S., Iyer, S., & Das, A. (2025). *The Emerging Agentic Enterprise: How Leaders Must Navigate a New Age of AI*. MIT Sloan Management Review and Boston Consulting Group. https://doi.org/10.63383/jAXE2583
- Microsoft (2026a). *Organizational readiness for AI agents*. Cloud Adoption Framework. https://learn.microsoft.com/azure/cloud-adoption-framework/ai-agents/organizational-readiness
- Vaccaro, M., Almaatouq, A., & Malone, T. W. (2024). When combinations of humans and AI are useful: A systematic review and meta-analysis. *Nature Human Behaviour, 8*, 2293-2303. https://doi.org/10.1038/s41562-024-02024-1

Supporting sources:

- Berger, J., et al. (2026). Human learning is an understudied but promising lever for boosting human-AI synergy. *PNAS, 123*(39), e2536100123. https://doi.org/10.1073/pnas.2536100123
- European Commission (2026). *AI Literacy: Questions & Answers*. https://digital-strategy.ec.europa.eu/en/faqs/ai-literacy-questions-answers
- Microsoft (2026b). *Data protection and auditing for Microsoft Copilot*. https://learn.microsoft.com/copilot/plan/architecture-data-protection-auditing
- Microsoft (2026c). *Choose between Agent Builder and Copilot Studio to build your agent*. https://learn.microsoft.com/plugins/copilot-studio-experience

**Suggested attribution:** Codarin, L. (2026). *The L&D AI Stack: A Summary for People and AI Agents* (v1.0).
