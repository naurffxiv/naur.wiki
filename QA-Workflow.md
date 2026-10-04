# Gated QA Workflow

This document defines our "Quality-Gated" flow. The goal is to make sure QA time is spent only on changes that the developer has already verified and documented.

---

## Technical Implementation

| Component           | File                                                            | Notes                                                                                                           |
| ----------------- | --------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| Primary Workflow  | `.github/workflows/qa-checklist.yml`                            | Orchestrates all QA automation jobs                                                                             |
| Shared Logic      | `.github/actions/shared.js`                                     | Utility functions and constants shared across all actions                                                       |
| Checklist Poster  | `.github/actions/post-qa-checklist/index.js`                    | Posts and manages the QA checklist comment on PRs                                                               |
| Validator         | `.github/actions/validate-qa-checklist/validate.js`             | Validates checklist completion when PR is marked ready                                                          |
| QA Reviewer Request | `.github/actions/request-qa-review/index.js`                  | Requests QA team review after code reviewer approves                                                            |
| Board Sync Workflow | `.github/workflows/sync-pr-ticket-status.yml`                 | Syncs PR status to the project board                                                                            |
| Board Sync Logic  | `.github/actions/move-project-card/scripts/determine-status.sh` | Determines which board column to move the card to                                                               |
| Checklist Template | This page, between the marker comments (see below)              | Must be published to `vars.QA_WIKI_URL`; the bot fetches it from that URL at runtime                             |
| Trigger           | `.github/pull_request_template.md`                              | The **Needs QA** checkbox                                                                                      |
| Branch Protection  | `QA Approval Gate` status check                                 | Should be configured as a required status check if you want enforcement of the 2-approval QA gate               |

---

## The Flow

1. **Development**: Developer completes the feature code.
2. **PR Opened**: Developer opens a PR, usually in **Draft** mode.
3. **Branching Point** based on the **Needs QA** checkbox in the PR description:
   - **Needs QA Checked**: Automation posts the QA checklist comment. The developer fills it out.
   - **Needs QA Unchecked**: QA checklist automation is skipped, and the PR follows the normal review path.
4. **Dev Verification**: If QA is enabled, the PR author must fill out the checklist and self-test their changes before requesting review.
5. **Ready for Review**: Developer marks the PR as **Ready for Review**.
6. **Code Review**: Peers review the code. If changes are requested, the developer addresses them and resubmits.
7. **QA Verification** if `Needs QA` was checked:
   - When a code reviewer approves, the bot automatically requests the QA team as reviewers.
   - QA performs final testing and provides a second approval.
8. **Merge**: Once all required approvals are met, the PR may be merged according to branch protection rules and repository settings.

### Workflow Diagram

```mermaid
flowchart TD
    Start([Developer Opens PR]) --> CheckNeedsQA{Needs QA<br/>checked?}

    CheckNeedsQA -->|Yes| BotPost[Bot Posts<br/>QA Checklist]
    CheckNeedsQA -->|No| CodeReview

    BotPost --> DevFills["Dev Fills Out Checklist<br/>& Self-Tests"]

    DevFills --> MarkReady[Developer Marks<br/>PR as Ready]

    MarkReady --> ValidateStart[Validation Bot<br/>Activates]

    ValidateStart --> CheckExists{Checklist<br/>exists?}

    CheckExists -->|No| WarnMissing[Post Warning:<br/>Checklist Missing]
    CheckExists -->|Yes| CheckCustom{Template<br/>customized?}

    WarnMissing --> ValidationFail["QA Validation Failed"]

    CheckCustom -->|No, still generic| WarnGeneric[Post Warning:<br/>Generic Checklist]
    CheckCustom -->|Yes| CheckComplete{All boxes<br/>checked?}

    WarnGeneric --> ValidationFail

    CheckComplete -->|No| WarnIncomplete["Post Warning:<br/>Incomplete Checklist"]
    CheckComplete -->|Yes| ValidationPass[Validation Passed]

    WarnIncomplete --> ValidationFail

    ValidationFail --> HasApprovals{Has existing<br/>approvals?}
    HasApprovals -->|No| BackToDraft[Back to Draft<br/>Auto-converted by bot]
    HasApprovals -->|Yes| CIBlock["Validation Fails<br/>No draft conversion"]

    BackToDraft --> DevFills
    CIBlock --> FixAndPush["Fix Checklist<br/>& Push Commit"]
    FixAndPush --> ValidateStart

    ValidationPass --> CodeReview["Code Review"]

    CodeReview -->|Changes Requested| FixAndResubmit["Fix & Re-submit"]
    CodeReview -->|Approved| NeedsQACheck{"Was Needs QA<br/>checked?"}

    FixAndResubmit --> MarkReady

    NeedsQACheck -->|Yes| QAReview{"QA Team<br/>Verification"}
    NeedsQACheck -->|No| ReadyMerge["Eligible to Merge"]

    QAReview -->|Issues Found| FixAndResubmit
    QAReview -->|Approved| ReadyMerge2["Eligible to Merge"]

    ReadyMerge --> Merge(["Merged"])
    ReadyMerge2 --> Merge

    style BotPost fill:#E8F4F8,stroke:#2E5C8A,stroke-width:2px,color:#000
    style ValidateStart fill:#E8F4F8,stroke:#2E5C8A,stroke-width:2px,color:#000
    style ValidationPass fill:#D4EDDA,stroke:#28A745,stroke-width:3px,color:#000
    style ValidationFail fill:#F8D7DA,stroke:#DC3545,stroke-width:2px,color:#000
    style CodeReview fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style QAReview fill:#4A90E2,stroke:#2E5C8A,stroke-width:3px,color:#fff
    style WarnMissing fill:#F8D7DA,stroke:#DC3545,stroke-width:2px,color:#000
    style WarnGeneric fill:#F8D7DA,stroke:#DC3545,stroke-width:2px,color:#000
    style WarnIncomplete fill:#F8D7DA,stroke:#DC3545,stroke-width:2px,color:#000
    style CIBlock fill:#F8D7DA,stroke:#DC3545,stroke-width:2px,color:#000
    style BackToDraft fill:#FFF3CD,stroke:#856404,stroke-width:2px,color:#000
    style FixAndResubmit fill:#FFF3CD,stroke:#856404,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style FixAndPush fill:#FFF3CD,stroke:#856404,stroke-width:2px,stroke-dasharray: 5 5,color:#000
    style ReadyMerge fill:#28A745,stroke:#1E7E34,stroke-width:3px,color:#fff
    style ReadyMerge2 fill:#28A745,stroke:#1E7E34,stroke-width:3px,color:#fff
    style Merge fill:#28A745,stroke:#1E7E34,stroke-width:4px,color:#fff
```

**Legend:**

- **Blue** = Approval Gates / Manual Review
- **Green** = Success States
- **Red** = Validation Failures / CI Blocks
- **Yellow** = Bot auto-converts to Draft
- **Yellow/Dashed** = Manual step; developer addresses feedback and resubmits
- **Light Blue** = Automated Bot Actions
- **Gray** = Decision Points

> **Note:** Validation also re-runs automatically when new commits are pushed or the PR description is edited while the PR is not in Draft. Editing the checklist comment alone is not enough to trigger re-validation.

---

## Anti-Risk Rules

- **Be Specific**: Replace the template examples with 1–3 steps unique to your feature. Generic checklists will be rejected.
- **Trivial Changes**: For docs, typos, or simple refactors, do not check the box.
- **Skip QA entirely**: For PRs that should bypass all QA automation (for example, infrastructure-only or CI-only changes), add the `skip-qa-ci` label. This disables checklist posting, validation, and the QA review gate.
- **No Checklist = No Testing**: Empty or generic checklists fail validation. The bot will post a "QA Validation Failed" comment and convert the PR back to Draft unless it would demote an already-approved PR.
- **Fail Fast**: If you find a bug while testing, convert the PR back to Draft, fix it, and add a comment explaining what broke.
- **Reviewers Enforce Quality**: Code reviewers should send back vague checklists before approving.
- **Use QA Carefully**: If `Needs QA` is checked, the PR is expected to go through the QA verification step before merge.

---

## For Code Reviewers

When reviewing a PR, please check that:

- [ ] The test notes are **specific** and not just "tested it, works".
- [ ] The edge cases make sense for this specific feature.
- [ ] If you spot a missing scenario, comment: "Also test: [X]".

If the checklist is too vague, do not approve the PR until it is clarified.

---

## For QA Team Members

### When Assigned to a PR

1. **Checkout the PR branch locally**:

   **Option A - GitHub CLI (recommended)**:

   ```bash
   gh pr checkout <PR_NUMBER>
   ```

   <!-- markdownlint-disable MD033 -->
   <details>
   <summary>Option B - Standard Git</summary>

   ```bash
   git fetch origin pull/<PR_NUMBER>/head:pr/<PR_NUMBER>
   git checkout pr/<PR_NUMBER>
   ```

   </details>
   <!-- markdownlint-enable MD033 -->

2. **Review the developer's test checklist** in the PR comments to understand:
   - What feature was implemented
   - How the developer tested it
   - What edge cases were considered

   > If the checklist is vague or missing steps, ping the developer before testing. Don't guess at intent.

3. **Perform your own testing** based on the checklist:
   - Follow the developer's test steps
   - Test additional scenarios relevant to the feature
   - Test on the platforms listed below

4. **Leave a detailed comment** on the PR with:
   - What specific actions you performed
   - What platforms/environments you tested on
   - Any issues found, or confirmation that everything works

### Testing Platforms

Specify which platforms to test based on service:

- **naurffxiv** (web): Chrome, Firefox, Safari
- **Discord bots** (`findingway`, `clearingway`): Test in Discord server
- **API services** (`moddingway`, `authingway`): Test via API calls

### Approval Process

- If everything works: Approve the PR
- If issues are found: Request changes with specific details about what failed

---

<!-- DO NOT EDIT ANYTHING IN BETWEEN QA CHECKLIST TEMPLATE MARKERS. -->
<!-- This template is used for the QA checklist posted in PRs when "Needs QA" is checked. -->

<!-- QA Checklist Template Start -->

## Test Checklist Template

**Feature**: [Name]
**Goal**: [One sentence: what user problem does this solve?]

### How to Test (Replace these examples with 1-3 specific steps)

1. [Example: "Run `/exile user:@Bad_User duration:1d reason:test` as a moderator"]
2. [Example: "Verify Bad_User now has the Exiled role"]
3. [Example: "Verify Bad_User received a DM from the bot"]

**Expected Result**: [What should happen?]

### Edge Cases to Verify (Pick 1-2 that matter for YOUR feature)

- [ ] [Example: "Non-moderator cannot run command (should show error)"]
- [ ] [Example: "Empty reason shows 'Please provide a reason' message"]
- [ ] [Delete examples above and add your own]

---

**Dev Self-Check**:

<!-- You NEED to check those for the checklist to pass -->

- [ ] I tested the happy path above
- [ ] I tested at least one edge case
- [ ] No console errors and/or warnings

<!-- QA Checklist Template End -->

---

## Troubleshooting

**Q: I checked "Needs QA" but the bot didn't post the template.**

A: The bot posts as soon as you check the box, but you should be in **Draft mode** so you can fill it out before requesting review. If the comment still doesn't appear after checking the box in Draft, check that `vars.QA_WIKI_URL` is configured in the repository variables and that the "Post QA Checklist" action run succeeded. If you're still stuck, ping `@@Luna` in Discord.

**Q: Can I remove "Needs QA" after checking it?**

A: Yes. When you uncheck it, the bot archives the checklist comment in place rather than deleting it. If you re-check it later, the bot restores the checklist. If you want a clean slate instead, use the "Request a fresh template" checkbox in the archived comment before re-checking `Needs QA`.

**Q: I want a fresh template instead of my old checklist when I re-activate QA.**

A: Before re-checking `Needs QA`, check the "Request a fresh template" checkbox in the archived comment. Then re-check `Needs QA` and the bot will post a clean template.

**Q: QA found a bug. What now?**

A: Fix the issue, re-test, and update your checklist if needed. Once the code reviewer re-approves, the bot will automatically re-request QA review.