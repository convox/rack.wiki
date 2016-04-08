The convox team relies on checklists to safely release software.

## Quick CLI Release Playbook
- [ ] Pass checks
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

## CLI Release Playbook
- [ ] Rebase against master
- [ ] Pass checks
- [ ] Release branch ()
- [ ] Pass CI ()
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

## Release Playbook
- [ ] Rebase against master
- [ ] Pass checks
- [ ] Release branch
- [ ] Pass CI
- [ ] Code review
- [ ] Merge into master
- [ ] Release master
- [ ] Pass CI
- [ ] Update dev and testing racks
- [ ] Publish release
- [ ] Release CLI

## Multi-PR Release Playbook
- [ ] Create a multi-release branch
- [ ] Merge other PRs to include in the release
- [ ] Pass checks
- [ ] Release branch
- [ ] Pass CI
- [ ] Code review
- [ ] Merge into master
- [ ] Release master
- [ ] Pass CI
- [ ] Update dev and testing racks
- [ ] If rack or app formation changes, test upgrade → re-deploy existing app → downgrade cycle
- [ ] Publish release
- [ ] Release CLI

