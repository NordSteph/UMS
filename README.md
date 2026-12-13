# Universal Method: a structured workflow for any agent task

Inspired by the approach of Superpowers (obra/superpowers, MIT): spec first, plan, tests first, review, verification. This set is written from scratch and generalized from code to documents, images, presentations, spreadsheets, research and whole business projects.

| Superpowers (coding) | Universal Method | What changes |
|---|---|---|
| using-superpowers | using-the-method | Adds task sizing (Tiny / Standard / Large) so small requests are not buried in process; adds domain playbooks |
| brainstorming | discovery | Goal, audience, constraints instead of requirements; approved brief |
| test-driven-development | acceptance-criteria | "Tests" become objective checks, rubrics with anchors, negative checks |
| writing-plans | planning | Walking skeleton and riskiest-assumption-first for any domain |
| subagent-driven-development, executing-plans, dispatching-parallel-agents | execution-with-review | Two-stage review per step; works with or without subagents |
| requesting / receiving-code-review | review-protocol | Severity levels; rules for evaluating user feedback |
| systematic-debugging | diagnose | Root-cause process for wrong numbers, bad renders, failed exports |
| verification-before-completion | verify-before-delivery | Open / render / recompute the real artifact |
| finishing-a-development-branch | delivery-handoff | Package, summary, next-step options, project state |
| using-git-worktrees | (folded into execution) | Work on copies, versioned files, originals untouched |
| writing-skills | use skill-creator | |

Playbooks in `using-the-method/references/`: document, visual-image, presentation, data-spreadsheet, research, business-project.

## Install
Each folder is a standalone skill (SKILL.md with name and description). Add the folders to your agent's skills directory (for Claude Code: `~/.claude/skills/` or a plugin), or upload them as skills in claude.ai settings.
