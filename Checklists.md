The convox team relies on checklists to safely release software.

## Quick CLI Release Playbook
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

## CLI Release Playbook
- [ ] Rebase against master
- [ ] Release branch ()
- [ ] Pass CI ()
- [ ] Code review
- [ ] Merge into master
- [ ] Release CLI

## Release Playbook
- [ ] Rebase against master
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
- [ ] Create a pre-release branch
- [ ] Merge other PRs to include in the release
- [ ] Release branch
- [ ] Pass CI
- [ ] Code review
- [ ] Create release notes and docs PRs
- [ ] Merge into master
- [ ] Release master
- [ ] Pass CI
- [ ] Update dev and testing racks
- [ ] If rack or app formation changes, test upgrade → re-deploy existing app → downgrade cycle
- [ ] Create [Rack release record](https://github.com/convox/rack/releases) and/or update [docs](https://github.com/convox/convox.github.io)
- [ ] Publish release
- [ ] Release CLI

