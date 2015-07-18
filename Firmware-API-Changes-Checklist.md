As the firmware API evolves and changes, these changes need to be tested and communicated to application developers.

Here's a checklist of some of the things to consider when making changes to the firmware API:

- [ ] the changes have an issue/PR in github/JIRA for tracking and community discussion
- [ ] the changes are part of the API description in the firmware API docs
- [ ] new APIs have tested examples in the API docs / examples pages
- [ ] the changes have compile-time tests in `user/tests/wiring/api`
- [ ] the changes have unit/integration tests under `user/tests/wiring/*` (choose a location that matches the required hardware fixture.)
- [ ] the changes are described in CHANGELOG.md at the root of the repo

