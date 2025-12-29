# Task Management

This directory contains task definitions, breakdowns, and implementation plans following the project's development workflow.

## 📝 Task File Naming Convention

Format: `task-[id]-[description].md`

Examples:
- `task-001-setup-environment.md`
- `task-002-implement-trading-strategy.md`
- `task-003-add-risk-management.md`

## 📋 Task Template

```markdown
# Task [ID]: [Title]

**Created**: YYYY-MM-DD
**Status**: [Not Started/In Progress/Completed/Blocked]
**Assignee**: [Name]
**Related Issue**: #[issue_number] (if applicable)

## Requirement

Clear description of what needs to be built or solved.

### User Story (if applicable)
As a [user type], I want to [action] so that [benefit].

## Analysis & Research

### Context
Background information and current state.

### Research Findings
- Key findings from documentation, libraries, or existing implementations
- Links to relevant resources

### Edge Cases
- Potential edge cases to consider
- Error scenarios

## Design

### Architecture
- Component hierarchy
- Data flow
- Integration points

### UI/UX (if applicable)
- Layout plans
- User interactions
- Visual design notes

## Breakdown

### Sub-tasks
- [ ] Sub-task 1
- [ ] Sub-task 2
- [ ] Sub-task 3

### Dependencies
- Dependencies on other tasks or external factors

### Estimation
- Complexity: [Low/Medium/High]
- Estimated effort: [time estimate]

## Acceptance Criteria

### Functional Requirements
- [ ] Criterion 1
- [ ] Criterion 2

### Non-Functional Requirements
- [ ] Performance requirements
- [ ] Security requirements
- [ ] Code quality standards

## Implementation Plan

### Steps
1. Step 1 - Description
2. Step 2 - Description
3. Step 3 - Description

### Safety Checks
- [ ] Is it reversible?
- [ ] Are there backups?
- [ ] Is it tested in a safe environment?

## Testing & Verification

### Unit Tests
- Test cases to implement

### Integration Tests
- Integration scenarios to verify

### Manual Verification
- Manual testing steps

## Notes

Additional notes, decisions, or considerations.

## References

- Links to related documents
- External resources
```

## 🔄 Workflow Integration

Tasks in this directory are part of the development workflow:

1. **Create Task** - Use `/dev-req` workflow
2. **Plan Implementation** - Use `/dev-plan` workflow  
3. **Execute** - Use `/dev-go` workflow

See [Development Workflow](../../.agent/rules/development-workflow.md) for details.

---

**Last Updated**: 2025-12-29
