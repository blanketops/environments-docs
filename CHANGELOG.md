## [0.1.8] - 2026-12-20

### 🐛 Bug Fixes

- Move redirect rules to static/_redirects, drop SPA catch-all
- Force apex root redirect to /docs/

### ⚙️ Miscellaneous Tasks

- *(ci)* Bump anchore/sbom-action from 0.24.3 to 0.24.4
- Sync develop with main after release/v0.1.7
- Move docs site to blanketops.dev/docs

### 💼 Other

- Merge release/v0.1.8 into main
## [0.1.7] - 2026-11-29

### 🐛 Bug Fixes

- Rewrite Developing docs with valid links
- *(package)* Update version

### ⚙️ Miscellaneous Tasks

- *(ci)* Bump blanketops/environments-bots from 0.1.0 to 0.1.1
- *(ci)* Bump anchore/sbom-action from 0.18.0 to 0.24.3
- *(ci)* Bump actions/attest-build-provenance from 2 to 4
- Switch self-hosted runners to GitHub-hosted ubuntu-latest
- Install cosign/ko/crane/syft/buf on hosted runners
- *(release)* Update changelog for v0.1.7 (#123)

### ◀️ Revert

- Restore self-hosted runners (billing blocks hosted runners)

### 💼 Other

- Merge release/v0.1.7 into main
## [0.1.6] - 2026-11-07

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.5
- *(release)* Update changelog for v0.1.6 (#115)

### 💼 Other

- Merge release/v0.1.6 into main
## [0.1.5] - 2026-11-07

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.4
- *(release)* Update changelog for v0.1.5 (#112)

### 💼 Other

- Merge release/v0.1.5 into main
## [0.1.4] - 2026-11-07

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.3
- *(release)* Update changelog for v0.1.4 (#109)

### 💼 Other

- Merge release/v0.1.4 into main
## [0.1.3] - 2026-11-07

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.2
- *(release)* Update changelog for v0.1.3 (#106)
## [0.1.2] - 2026-11-07

### 🐛 Bug Fixes

- Resolve broken links in Developing documentation

### 📚 Documentation

- Add architecting and developing sections

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.1.1
- *(release)* Update changelog for v0.1.2 (#102)

### 💼 Other

- Merge release/v0.1.2 into main
## [0.1.1] - 2026-11-07

### ⚙️ Miscellaneous Tasks

- *(ci)* Update actions
- Sync develop with main after release/v0.1.0
- *(ci)* Update actions
- Update CI workflow with typecheck/build summary block header
- Fix summary block header in CI workflow
- Fix heredoc EOF delimiter in Summary step
- *(release)* Update changelog for v0.1.1 (#93)

### 💼 Other

- Merge release/v0.1.1 into main
## [0.1.0] - 2026-11-07

### 📚 Documentation

- Make Roadmap.md the source of truth
- Add bots page to documentation site
- Standardize open-pr.yml header comments
- Update create-github-app-token to use client-id

### ⚙️ Miscellaneous Tasks

- *(finalize)* Continue when the release pull request is already merged
- Run the releaser in the release workflows
- *(ci)* Bump blanketops/environments-bots from 0.0.2 to 0.0.3
- Sync develop with main after release/v0.0.9
- Sync develop with main
- *(developer)* Run the developer bot at v0.0.8
- *(release)* Update changelog for v0.1.0 (#84)

### 💼 Other

- *(deps)* Bump environments-bots releaser to v0.0.7
- *(deps)* Bump environments-bots releaser to v0.0.7
- *(deps)* Bump developer binary to v0.1.0
- Cmd/server directory (kodata symlink + main.go)
- Merge release/v0.1.0 into main
## [0.0.9] - 2026-10-21

### 🐛 Bug Fixes

- *(deps)* Make the docs site install and build again after the Docusaurus bumps
- *(deps)* Regenerate the lock file after the react and react-dom bumps
- *(deps)* Make the docs site install and build again after the Docusaurus bumps
- *(deps)* Rebuild the lock from main's with react 19.3.1
- Use the verbatim Apache-2.0 license text

### 📚 Documentation

- *(build)* Use policy.allowedTriggers in the Build examples
- *(package)* Document repository.ref and repository.path
- *(package)* Drop the enabled flag and mark stateRepository optional
- *(site)* Use the BlanketOps logo for the favicon, social card and homepage
- Add a Community section and fill in the roadmap
- Bring develop to main

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.8
- *(ci)* Bump actions/create-github-app-token from 2 to 3
- *(ci)* Bump actions/setup-go from 6 to 7
- *(release)* Make the workflows' commits verified
- Run every job on the self-hosted runners
- *(release)* Update changelog for v0.0.8
- Do not fail a job when the artifact upload is refused
- Use the runner image's baked tools instead of per-job installs
- Stop setup-node's Actions cache; npm uses the runners' cache volume
- Turn off setup-go's cache on the self-hosted runners
- *(dependabot)* Open dependency PRs against main
- Sync develop with main
- Land bot writes to main through pull requests
- Sync develop with main
- *(release)* Update changelog for v0.0.9 (#57)

### 💼 Other

- Merge release/v0.0.9 into main
## [0.0.8] - 2026-08-20

### 🚀 Features

- Use the real BlanketOps logo instead of the Docusaurus placeholder

### 🐛 Bug Fixes

- *(templates)* Move issue templates to the path GitHub actually reads
- Use full "BlanketOps Environments" name in footer/logo text
- Crop navbar logo to icon only, drop wordmark
- Say "BlanketOps Environments," not bare "BlanketOps," throughout

### 📚 Documentation

- Link each repo's generated code docs from the footer
- Add generated code docs and code-docs CI job

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.0.7
- *(ci)* Bump ko-build/setup-ko from 0.7 to 0.10
- *(ci)* Bump actions/checkout from 4 to 7
- *(ci)* Bump softprops/action-gh-release from 2 to 3
- *(ci)* Bump actions/setup-go from 5 to 7
- *(ci)* Bump actions/setup-node from 4 to 7
## [0.0.7] - 2026-08-20

### 📚 Documentation

- Replace generic Docusaurus README with actual project content

### ⚙️ Miscellaneous Tasks

- *(release)* Update changelog for v0.0.6
## [0.0.6] - 2026-08-19

### 📚 Documentation

- Getting Started housekeeping pass
- Reconcile API reference and Concepts pages against real proto contracts

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.5
- Re-commit ci.yml to force GitHub to register the workflow
- Add dependabot.yml (npm, gomod, github-actions)
## [0.0.5] - 2026-07-20

### ⚙️ Miscellaneous Tasks

- Sync develop with main after release/v0.0.4
## [0.0.1] - 2026-02-26
