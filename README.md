# Master Agentic Coding with Cole Medin

## Resources
[Cole Medin YouTube](https://www.youtube.com/@ColeMedin)<br/>
[Dynamous Agentic Coding Course](https://dynamous.ai/#/agentic-coding-course)<br/>
[Voice-to-text](https://wisprflow.ai/)

## GitHub repos
https://github.com/coleam00/habit-tracker?tab=readme-ov-file#claude-commands<br/>
https://github.com/affaan-m/everything-claude-code

## 1) PRD-First Development

Document before you code.<br/>
PRD is the source of truth for every AI conversation and each granular feature.

| Command | Description |
|---------|-------------|
| `/create-prd` | Generate Product Requirements Document from conversation |
| `/core_piv_loop:prime` | Load project context and codebase understanding (improtant for every new conversation) |

### Example Prompts

#### Initial Planning
"I want to build XYZ - can you help me plan out the requirements and features?"<br/>
"I'd like to build [project name] - could you help me define the core requirements and feature set?"<br/>
"Let's brainstorm requirements for [project name] - what key features should we include?"<br/>
"Can you help me create a PRD for [project name], focusing on the core functionality?"<br/>

#### Triggering Feature Development based on PRD
"Based on the PRD we created, what's the highest priority feature we should implement first?"<br/>
"Looking at our requirements doc, which component makes the most sense to build next?"<br/>
"Can you help break down the next feature from our PRD into implementable tasks?"<br/>

### Best Practices
1. Generate PRD with `/create-prd` after requirements discussions
2. Start each new conversation with `/core_piv_loop:prime` to load context
3. Reference PRD when starting each new feature implementation
4. Keep PRD updated as requirements evolve during development

![](./assests/prd-first-development.jpg)

## 2) Modular Rules Architecture

Stop dumping everything in one massive file for your rules.<br/>
Split by concern, load only what's relevant (on-demand context); this should be described in `CLAUDE.md`.

| File/Folder | Description |
|---------|-------------|
| `~/CLAUDE.md` | Global rules file |
| `~/.claude/reference` | All essential reference docs |

![](./assests/modular-rules-architecture.jpg)

## 3) Command-IFY Everything

If you do something more than twice, make it a command.<br/>
Your workflow become reusable, sharebale tools.

### Planning & Execution
| Command | Description |
|---------|-------------|
| `/core_piv_loop:prime` | Load project context and codebase understanding |
| `/core_piv_loop:plan-feature` | Create comprehensive implementation plan with codebase analysis |
| `/core_piv_loop:execute` | Execute an implementation plan step-by-step |

### Validation
| Command | Description |
|---------|-------------|
| `/validation:validate` | Run full validation: tests, linting, coverage, frontend build |
| `/validation:code-review` | Technical code review on changed files |
| `/validation:code-review-fix` | Fix issues found in code review |
| `/validation:execution-report` | Generate report after implementing a feature |
| `/validation:system-review` | Analyze implementation vs plan for process improvements |

### Bug Fixing
| Command | Description |
|---------|-------------|
| `/github_bug_fix:rca` | Create root cause analysis document for a GitHub issue |
| `/github_bug_fix:implement-fix` | Implement fix based on RCA document |

### Misc
| Command | Description |
|---------|-------------|
| `/commit` | Create atomic commit with appropriate tag (feat, fix, docs, etc.) |
| `/init-project` | Install dependencies, start backend and frontend servers |
| `/create-prd` | Generate Product Requirements Document from conversation |

![](./assests/command-ify-everything.jpg)

## 4) The Context Reset
Planning and execution are SEPARATE conversations.<br/>
Context window degradation is real - fresh starts are important.<br/>

- We always start our conversation with `/core_piv_loop:prime` command.
- *Based on the PRD what should we build next?*
- *`/core_piv_loop:plan-feature` let's build/improve [feature]*<br/>
  The output is the implementation plan document stored in `~/.agents/plans` folder.
- Start a NEW conversation and *`/core_piv_loop:execute` [path to plan]*

![](/assests/context-reset.jpg)

## System Evolution Mindset

Every bug is an opportunity to evolve your system for AI coding.

- Example prompt for initial analysis:<br/>
*Hey Claude, I noticed that XYZ is not working in the application, and so I had to make this fix. And so what I want you to do is go into the rules, read all of the commands that we used here, and I want you to figure out what we could improve in the process or the rules so this issue doesn't happen again.*

- When a bug is found, create a root cause analysis document with `/github_bug_fix:rca` command.

- Implement the fix with `/github_bug_fix:implement-fix` command.

![](/assests/system-evolution-mindset.png)
