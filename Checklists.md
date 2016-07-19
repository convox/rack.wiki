The convox team relies on checklists to safely manage and release software.

* Project Management
* Release Management
* Code Maintenance
* System Operations

# Release Checklists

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

# Management Checklists

## GitHub Triage

- [ ] Review [all bugs](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+label%3Abug+). Are they still bugs?
- [ ] Review [all issues with no label](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+no%3Alabel). Are they bugs or enhancements or wontfix?
- [ ] Stretch: Review [all enhancements](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+label%3Aenhancement+). Are they still enhancements or wontfix?
- [ ] Stretch: Review [all issues with no milestone](https://github.com/pulls?utf8=%E2%9C%93&q=is%3Aopen+org%3Aconvox+sort%3Aupdated-asc+no%3Amilestone+). Sort them into subsystems (dev tools, API, builds) and/or versions (0.9, 1.0, 1.1).