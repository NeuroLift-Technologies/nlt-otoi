## Agent Contribution Checklist

**Agent:** [Name / platform]<br>
**Session:** [Branch / session ID]<br>
**Governed by:** [Repository contract (ORG-DEV-OTOI-1.0.4)](https://github.com/NeuroLift-Technologies/nlt-otoi/blob/main/NLT-DEV-OTOI.md) and [organization public governance minimum](https://github.com/NeuroLift-Technologies/.github/blob/main/governance.yaml)<br>
**Working repo:** [Repository name]

---

### Before Merging

- [ ] Governance validation script passed (`bash .nltotoi/scripts/validate-governance.sh`)
- [ ] `docs/active-threads.md` updated with current state
- [ ] Handoff record written to `docs/agent-log/handoffs/` using `templates/handoff-record.json`
- [ ] Escalations resolved or documented in `docs/escalations/`
- [ ] No LLM provider locked in without Joshua's approval
- [ ] No architecture decisions made without Joshua's approval
- [ ] No production credentials or secrets committed
- [ ] No external service integrations added without Joshua's approval

---

### Scope Declaration

<!-- REQUIRED if this PR adds any new top-level directory or 15+ new files.
     The `pr-scope-check` CI workflow will fail if a new top-level directory
     is not mentioned somewhere in this PR description. -->

- [ ] **No new top-level directories added** — OR each new directory is explicitly documented below
- [ ] **Fewer than 15 new files added** — OR the large batch of additions is explained below

**New top-level directories (if any):**

<!--
List every new top-level directory added and explain:
  - What it contains
  - Why it is being added in this PR
  - How it relates to the stated goal of the PR

Example:
  - `agents-templates/` — copied in from JDUB1216/awesome-copilot as reference scaffolding
    for the SOP automation workflows; provides the skill and instruction templates that the
    new GitHub Actions workflows reference.

If no new directories are added, write "None."
-->

None.

---

### Commit Format Used

All commits in this PR follow: `[AGENT_NAME] type(scope): description`

---

### Changes Summary

<!-- Full description of what this PR changes and why. Include:
     - Files and directories added, modified, or deleted
     - Key changes with brief explanations
     - Any architectural or design decisions made
     Be specific — reviewers should be able to understand the complete scope
     of changes from this section alone. -->

---

### Tests

- [ ] Existing tests pass (or N/A — document why)
- [ ] New tests added for new functionality (or N/A — document why)

---

### Escalations

<!-- List any escalations raised during this session and their resolution status -->

None / [Description]

---

### Handoff Notes

<!-- What does the next agent or reviewer need to know about this PR? -->

---

# Pull Request

## Description
<!-- Provide a clear and concise description of what this PR does -->

## Type of Change
<!-- Mark the relevant option with an "x" -->
- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Accessibility improvement
- [ ] Performance improvement
- [ ] Code refactoring
- [ ] Other (please describe):

## Related Issues
<!-- Link to any related issues using "Fixes #123" or "Closes #123" -->
- Fixes #
- Closes #
- Related to #

## Accessibility Impact
<!-- How does this change affect accessibility for neurodivergent users? -->
- [ ] No impact
- [ ] Minor improvement
- [ ] Significant improvement
- [ ] Critical accessibility need addressed

## Testing
<!-- Describe the tests you ran to verify your changes -->
- [ ] Unit tests pass
- [ ] Integration tests pass
- [ ] Accessibility tests pass
- [ ] Manual testing completed
- [ ] Tested with neurodivergent users (if applicable)

## Checklist
<!-- Mark completed items with an "x" -->
- [ ] My code follows the project's coding standards
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] I have made corresponding changes to the documentation
- [ ] My changes generate no new warnings or errors
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] Any dependent changes have been merged and published
- [ ] If this PR changes license text, copyright notices, or license metadata,
      I followed `docs/development-process.md#license-maintenance-runbook`

## Screenshots/Videos
<!-- If applicable, add screenshots or videos to help explain your changes -->

## Additional Notes
<!-- Any additional information that reviewers should know -->

## Code of Conduct
- [ ] I agree to follow this project's Code of Conduct
- [ ] I have read and understand the contributing guidelines
- [ ] I have considered the impact on neurodivergent users
