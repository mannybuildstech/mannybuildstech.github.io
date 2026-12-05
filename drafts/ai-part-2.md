# AI Part 2

## Mantaining Control of The Ship



- When the goal is sufficiently clear and validated, acceleration can be useful. Balance speed against maintainability, understanding, auditability, bloat, technical debt, token use, and provider dependence.
- Consider using productivity gains to improve quality rather than only increase the number of deliverables.
- Counterargument: 
    - tokens may become cheap enough that exploring or brute-forcing more possibilities, even with more code churn and less readable code, could produce a better result.
    - Another counterargument: automated tests and specialized agents examining security, performance, and other concerns might verify or audit the result even when humans don't deeply understand every part. Explore where this could work and what tests and automated reviews might miss.
        - Your response: the cost also includes human attention, coordination, rework, burnout, and the disappointment of effort that never reaches users. Feature cancellation and overtime were problems before AI; AI can change their scale.


## 2. Agents should write code people can understand

- Agent-written implementation and architecture choices still need human scrutiny. Treating the result as a black box creates auditability and security concerns.
- An LLM's reported reasoning is not necessarily a complete or faithful account of why an output was produced; review the resulting code and recorded changes rather than assuming an explanation establishes intent.
- Use familiar PRs and merge requests as an audit trail: investigate what changed, review security, and identify agent involvement when recorded. A PR alone does not establish an agent's intent or make code correct.
- Prefer small incremental changes over giant PRs, elegant fixes with as little code as reasonably needed, and clear comments explaining intent; explore your preference for more comments and where they help rather than merely restating code.
- Reuse existing helpers and available tools; avoid unnecessary reinvention, abstractions, bloat, overengineering, and excessive token use.
- Use AI to improve quality, not just throughput.
- Visual idea: compare a large, tangled PR with small, reviewable changes.

## 3. Human and team understanding is an asset

- Maintain the ability to understand and investigate the organization's own code without having to purchase model calls; consider provider outages and dependency as potential points of failure.
- Developers must maintain their own skills: employers are adopting agents at different rates, and someone who stops exercising their understanding may be rusty when moving to a more hands-on role.
- Thorough review and learning are an insurance policy for skills and institutional knowledge.
- Before agents, discussing two or three implementation options with colleagues could surface expertise and system context. Agents can help brainstorm, but may lack that context.
- Involving teammates preserves a shared mental model and technical decision-making; stronger system understanding can improve both engineering judgment and agent instructions.
- Example to verify or present as hypothetical: a field bug after a deployment; a person familiar with a Friday change recognizes a likely cause quickly, while an agent lacking that context searches documentation and repositories and may suggest another cause. Neither is always right; context can also guide the agent.
- Visual idea: a system map showing knowledge shared among teammates, agents, code, and recent releases.

## 4. Start with the problem; choose the right tool

- AI is one tool. Choose based on the problem, not an assumption that every step requires a model.
- Your scheduled-download example: an agent found the latest successful Azure DevOps run, downloaded an application, and notified you; a Windows Task Scheduler script made this deterministic task faster and more reliable without recurring model-token cost.
- Agent behavior may be affected by distraction from available skills or provider/model responsiveness.
- Routine dependency/version updates can be scriptable; assessing API differences, release notes, building/testing and creating PRs may benefit from agent reasoning and tools.
- Compare scripts, agents, and combinations in terms of reliability, maintenance, tokens, latency, and provider dependence.
- Visual idea: select a task and compare potential tools without suggesting there is a universally correct choice.

## 5. Agents multiply work, not human attention

- Personal observation: roughly two or three independently active ticket agents are manageable before it becomes hard to remember their tasks and respond to requests.
- Divide and conquer: imagine a team helping with the work, break down your responsibilities, and distribute bounded tasks across those helpers.
- Snapshot skill: what did I ask for, what is happening, and what needs me?
- Scheduled tasks or pipeline-integrated work can permit more concurrent agents: dependency/security checks, notification aggregation, and other bounded work.
- Teams, Copilot, and other interruptions compete for limited attention.
- Orchestration and divide-and-conquer can let a coordinating agent handle subtasks and surface fewer decisions; it does not remove responsibility for reviewing outcomes.
- Parallel release tracks: current-version bugs, an imminent hotfix, and future features. Missing a feature flag or misreading a release boundary can expose functionality early. Retain the user's multiple-moving-trains metaphor.
- Visual idea: add agents to a dashboard and watch review requests and context-switching accumulate.

## 6. Match oversight to consequences

mention how we should think of agents as loops and tools, not anthropomorphize them because then who is accountable?

- Results and suitable oversight depend on the industry, system, and how easily behavior can be verified.
- Understanding is a spectrum: tailor depth to the part of the application, the potential consequences, and the strength of the available verification.
- Remain skeptical of changes that look small: a dependency upgrade can break behavior even when its size tempts reviewers to approve without testing.
- Sensitive data calls for particular attention to security and expected performance.
- UI changes may be assessed with conventions, tests, and screenshots; visible success alone is not proof of correctness.
- Test-driven UI work can provide evidence of matching specific expectations; tests check their stated assertions rather than prove all behavior correct.
- Data that cannot be lost, streaming, medical software, and security-sensitive behavior may require deeper understanding and investigation of failure modes.
- Avoid making the distinction absolute: UI changes can be critical too, and all categories need proportionate verification.

## 7. Productivity gains can also become rest

- User's position: productivity gains do not all need to be converted into more output or profit; some can go to rest and a more sustainable life.
- AI could reduce overtime and potentially the need for a forty-hour week for some salaried workers.
- If an employee meets their responsibilities using agents in fewer hours and the employer is satisfied with outcomes, consider whether the employee should be able to take the extra time off.
- Acknowledge potential tension with conventional corporate incentives, accountability, availability, team coordination, and workplace policies; frame as the author's viewpoint rather than a universal rule.
- Connect to the human cost of canceled work and to preserving family life and sustainable work.

## Questions before publication

- What level of understanding is necessary for different kinds of change?
- When does rapid release generate meaningful evidence, and when does it accelerate commitment to an untested hypothesis?
- How much confidence can specialized review agents and automated tests provide, and what remains difficult to verify without human understanding?
- Which examples are personal, hypothetical, independently constructed, or derived from work? Check employer guidelines and obtain any required review before sharing work-related details.
- Is this one essay or multiple posts? Direction and human costs, readable agent-written code, and rest could each stand alone.
- Which interactive visuals actually clarify the argument? Label their assumptions; do not imply illustrative outcomes are measured evidence.
