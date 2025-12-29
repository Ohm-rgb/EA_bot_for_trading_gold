# Retrospectives

This directory stores retrospective documents created after major milestones, sprints, or project phases to capture lessons learned and drive continuous improvement.

## 📝 Naming Convention

Format: `YYYY-MM-DD_[PhaseName].md`

Examples:
- `2025-12-29_initial-setup.md`
- `2026-01-15_mvp-release.md`
- `2026-02-01_first-sprint.md`

## 🎯 Purpose

Retrospectives help the team:
- Reflect on what went well and what didn't
- Identify actionable improvements
- Document decisions and their outcomes
- Build organizational knowledge

## 📋 Retrospective Template

```markdown
# Retrospective: [Phase/Sprint Name]

**Date**: YYYY-MM-DD
**Duration**: [Start Date] to [End Date]
**Participants**: [Names or roles]

## Overview

Brief summary of the phase/sprint and its goals.

## What Went Well ✅

- Achievement 1
- Achievement 2
- Achievement 3

### Why It Worked
Analysis of success factors.

## What Didn't Go Well ❌

- Challenge 1
- Challenge 2
- Challenge 3

### Root Causes
Analysis of why these issues occurred.

## Key Learnings 💡

1. **Learning 1**
   - Context
   - Impact
   - Future application

2. **Learning 2**
   - Context
   - Impact
   - Future application

## Action Items 🎯

### Process Improvements
- [ ] Action 1 - [Owner] - [Due Date]
- [ ] Action 2 - [Owner] - [Due Date]

### Rule Updates
- [ ] Update rule X in `.agent/rules/` - [Specific change]
- [ ] Create new workflow Y - [Description]

### Technical Improvements
- [ ] Refactor component A
- [ ] Update documentation B

## Metrics & Data 📊

### Performance Metrics
- Metric 1: [Value]
- Metric 2: [Value]

### Quality Metrics
- Code quality: [Assessment]
- Test coverage: [Percentage]
- Bug count: [Number]

## Decisions Made 🎲

1. **Decision 1**
   - **Context**: Why this decision was needed
   - **Choice**: What was decided
   - **Rationale**: Why this choice was made
   - **Impact**: Expected outcomes

## Future Considerations 🔮

- Consideration 1
- Consideration 2
- Ideas for next phase

## References 🔗

- Links to related tasks
- Links to design documents
- External resources

---

**Next Review**: YYYY-MM-DD
```

## 🔄 How to Use Retrospectives

1. **Schedule Regular Retrospectives**
   - After each major milestone
   - At the end of each sprint
   - When significant issues occur

2. **Create Retrospective**
   - Use `/retro` workflow
   - Fill out the template honestly
   - Include all team members

3. **Act on Findings**
   - Convert action items to tasks
   - Update rules and workflows
   - Track improvement metrics

4. **Learn from Past Retros**
   - Use `/learn` workflow to review
   - Reference when making decisions
   - Track long-term trends

## 📚 Related Resources

- [Retrospective Guidelines](../../.agent/rules/retrospective.md)
- [Development Workflow](../../.agent/rules/development-workflow.md)

---

**Last Updated**: 2025-12-29
