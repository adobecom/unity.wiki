## Approvals
1. PR needs at least two approvals.
2. Approvals & changes can come from anyone.
3. Unity Contributors can send PRs from forks.
4. Unity Committers can merge approved PRs into any branch besides stage or main.
5. Unity Admins can merge approved PRs into stage and main.
6. We recommend the following title format for PR:

`MWPW-xxxx - Summarize changes in 50 characters or less`

## Labels
When opening a PR, ensure it has the appropriate labels.
* Add a product label: `acrobat`, `photoshop`, etc.
* Add the label `bug` if PR includes bug fixes

## PR Review and Testing Guidelines
### Feature branch verification
1. Assign the PR to QE and add the `needs-verification` label
2. QE verifies the changes and then adds `verified` label
3. Developer merges PR to `stage` branch if there are 2 approvals
### Stage branch verification
1. Developer adds `verify in stage` label and assigns PR to QE
2. Developer merges PR if there are 2 approvals
> No issues on `stage`
3. QE updates merged PR to add `verified` label and a comment to confirm
> Issues found on `stage`
3. QE adds the `needs-rework` label and a comment about the issue in the associated JIRA ticket
4. Developer creates a new PR and adds the labels: `bug` & `verify in stage`
5. Developer updates description of new PR to reference the old PR to maintain traceability

## Releases
PR titles should be written as following:
`[Release] Stage to Main`

In cases where we cannot merge `stage` changes directly into `main` branch:
1. Create a new branch from `main`
2. Name of the branch should in this format: `release-vX.Y.Z`
3. Cherry-pick specific commits from `stage` branch that should be included in the release
4. Push the new branch and open a PR. PR title should be written as following:
`[Release] Stage Updates for vX.Y.Z`
5. Add a label to the PR with the release version: `vX.Y.Z`
5. Merge the PR into `main` when there are at least 2 approvals

