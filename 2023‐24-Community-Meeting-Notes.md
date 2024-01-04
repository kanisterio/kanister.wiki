Previous [Kanister Community Meeting Notes](https://docs.google.com/document/d/17LiqwVkeK0MVyfvGwsHPKhaz-nvoaafyAsd7I1R6K3Y/edit#heading=h.c87q82wh5g)

# 2024-01-04

## Recording:

- TBD

## Attendees

- Pavan @pavannd1
- Prasad @PrasadG193
- Mark @mlavi
- Eugen
- Vivek @viveksinghggits

## Topics

### Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/cncf/toc/issues/1172): @mlavi to create GitHub issues
  - Pavan submitted: Project Pavilion form for KubeCon Paris
  - Mark engaged Veeam Legal
- Google Doc access: how to remedy? Mark captures these notes until we resolve shared access.
  - Discussed temporary/future/ location for these community notes
  - Experiment: Pavan will enable Wiki on main Kanister repo and Mark will start a GH discussion to point to it
    - Watch where we get engagement/traction after this 
    - Mark: will Link to wiki from Readme, update Slack pinned item for community notes.
    - Eventually move these notes to original google document
- No progress (Mark):
  - Kanister governance: private branch incoming
  - Marketing: asked for white paper publishing on kanister.io

### Engineering

  - Changelog and Release Notes:
    - We agreed that it’s different from changelog and needs to be worked on, Daniil will investigate.
    - Smart commits proposal?
  - CI workflow improvements to completes sooner (it takes almost an hour to complete); re-assigned to Daniil
      - 2 PRs (one in draft): cut CI from 36 minutes down to 8
        - [PR-2567](https://github.com/kanisterio/kanister/pull/2567): Vivek to review this
      - Removed 5 minute waits and enabled test parallelism
  - https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+
    - [PR2523](https://github.com/kanisterio/kanister/pull/2523): Vivek/Prasad to review this
    - Proposals:
      - a new label: upstream-security-dependency? for efforts that are out of scope for Kanister where we wait for security resolution: Pavan to work on this
      - Work to automate this process with releases
        - https://dev.to/oracle2025/how-to-keep-a-dockerfile-updated-with-dependabot-1mdn (Maybe Daniil?)
  - Restic depreciation: how to inform the community?
    - Official notice in community meeting: deprecating Restic backup functions (restore remains to allow artifact use)
    - We need to assign remaining work (alternate Kopia functionality), create an issue and assign to ?
- [Bug triage/review](https://github.com/kanisterio/kanister/issues)
  - Feature request: application mobility for Kanister
      - https://github.com/kanisterio/kanister/discussions/2519 = discussion for the design proposal and community engagement
- No progress:
  - Upgrade GH Projects from v1 to 2 and amend release process to use
    - Release should push a notice to Kanister Slack instance, X/Twitter Go Bot (Vivek to check the bot details)?
  - [Examples](https://github.com/kanisterio/kanister/tree/master/examples) blueprints directory: https://github.com/kanisterio/kanister/issues/2212 = Blueprint reorganization and support
    - [Mark Lavi](mailto:mark.lavi@veeam.com) No progress
    - Decision to move to own blueprint repo
  - Kopia Server in Kanister:
    - Phase 2 Design in progress: gRPC API with Go invocation to replace Go wrapper around CLI commands

# 2023-12-21

## Recording:

- TBD

## Attendees

- Daniil @hairyhum
- Pavan @pavannd1
- Prasad @PrasadG193
- Mark @mlavi
- Vivek @viveksinghggits

## Topics

### Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/cncf/toc/issues/1172): @mlavi to create GitHub issues
  - Pavan submitted: Project Pavilion form for KubeCon Paris
  - Mark engaged Veeam Legal
- Google Doc access: how to remedy? Mark captures these notes until we resolve shared access.
  - Discussed temporary/future/ location for these community notes
  - Experiment: Pavan will enable Wiki on main Kanister repo and Mark will start a GH discussion to point to it
    - Watch where we get engagement/traction after this 
    - Mark: will Link to wiki from Readme, update Slack pinned item for community notes.
- No progress (Mark):
  - Kanister governance: private branch incoming
  - Marketing: asked for white paper publishing on kanister.io

### Engineering

  - Changelog and Release Notes:
    - We agreed that it’s different from changelog and needs to be worked on, Daniil will investigate.
    - Smart commits proposal?
  - CI workflow improvements to completes sooner (it takes almost an hour to complete); re-assigned to Daniil
      - 2 PRs (one in draft): cut CI from 36 minutes down to 8
        - [PR-2534](https://github.com/kanisterio/kanister/pull/2534)
        - [PR-2567](https://github.com/kanisterio/kanister/pull/2567)
      - Removed 5 minute waits and enabled test parallelism
  - https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+
    - [PR2523](https://github.com/kanisterio/kanister/pull/2523)
    - Proposals:
      - a new label: upstream-security-dependency? for efforts that are out of scope for Kanister where we wait for security resolution
      - Work to automate this process with releases
        - https://dev.to/oracle2025/how-to-keep-a-dockerfile-updated-with-dependabot-1mdn
  - Restic depreciation: how to inform the community?
    - Official notice in community meeting: deprecating Restic backup functions (restore remains to allow artifact use)
    - We need to assign remaining work (alternate Kopia functionality), create an issue and assign to ?
    - is:pr author:e-sumin PRs
      - https://github.com/kanisterio/kanister/pull/2471
      - https://github.com/kanisterio/kanister/pull/2418
  - New Azure library version: [PR-2368 Merged](https://github.com/kanisterio/kanister/pull/2368)
- [Bug triage/review](https://github.com/kanisterio/kanister/issues)
  - Feature request: application mobility for Kanister
      - https://github.com/kanisterio/kanister/discussions/2519 = discussion for the design proposal and community engagement
- No progress:
  - Upgrade GH Projects from v1 to 2 and amend release process to use
    - Release should push a notice to Kanister Slack instance, X/Twitter Go Bot?
  - [Examples](https://github.com/kanisterio/kanister/tree/master/examples) blueprints directory: https://github.com/kanisterio/kanister/issues/2212 = Blueprint reorganization and support
    - [Mark Lavi](mailto:mark.lavi@veeam.com) No progress
    - Decision to move to own blueprint repo
  - Kopia Server in Kanister:
    - Phase 2 Design in progress: gRPC API with Go invocation to replace Go wrapper around CLI commands

# 2023-12-07

## Recording:

- TBD

## Attendees

- Daniil @hairyhum
- Eugene @e-sumin
- Pavan @pavannd1
- Mark @mlavi

## Topics

### Community

- Google Doc access: how to remedy? Mark captures these notes until we resolve. 
- CNCF Webinar 2023-12-05: [Protect Your Stateful Kubernetes Workloads with Kanister](https://community.cncf.io/events/details/cncf-cncf-online-programs-presents-cncf-live-webinar-protect-your-stateful-kubernetes-workloads-with-kanister/)
  - https://github.com/kanisterio/demo/blob/main/webinar/cncf.io/CNCF.ioWebinar-Kanister.io-Visualizer.pptx
- KubeCon: [Veeam Press Release on Sandbox Project acceptance](https://www.veeam.com/news/kasten-by-veeams-kanister-accepted-by-cloud-native-computing-foundation-cncf-as-sandbox-project.html)
- No progress:
  - Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/cncf/toc/issues/1172): @mlavi to create GitHub issues
    - Kanister governance: @mlavi PR from private branch
  - Marketing: @mlavi asked for white paper publishing on kanister.io: no update

### Engineering

  - Changelog and Release Notes:
    - We agreed that it’s different from changelog and needs to be worked on, but assign this to someone.
    - Kanister documentation could use [Reno](https://github.com/openstack/reno)
    - Move to GitHub pages?
  - Run the CI workflows in parallel to make sure it completes sooner right now it takes almost an hour to complete.
    - [Julio has a PR](https://github.com/kanisterio/kanister/pull/2352), delayed; re-assigned to Daniil
  - [Examples](https://github.com/kanisterio/kanister/tree/master/examples) blueprints directory: https://github.com/kanisterio/kanister/issues/2212 = Blueprint reorganization and support
    - Mark: No progress, but a decision was made to move to own blueprint repo
  - Found some vulnerabilities in some of the image, issues are raised by Nishant
    - https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+
    - Kanister-tools addressed, others in progress
    - Proposals:
      - a new label: upstream-security-dependency? for efforts that are out of scope for Kanister where we wait for security resolution
      - Work to automate this process with releases
        - https://dev.to/oracle2025/how-to-keep-a-dockerfile-updated-with-dependabot-1mdn
  - Restic depreciation: how to inform the community?
    - Official notice in community meeting: deprecating Restic backup functions (restore remains to allow artifact use)
    - We need to assign remaining work (alternate Kopia functionality), create an issue and assign to ?
  - Use different new version for azure library (https://github.com/kanisterio/kanister/issues/1568) and https://github.com/kanisterio/kanister/pull/2326
    - Abhijit: work in progress, reverted, and ready to merge again soon
  - Kopia Server in Kanister: 
    - Phase 2 Design in progress: gRPC API with Go invocation to replace Go wrapper around CLI commands
  - Feature request: application mobility for Kanister
    - Copy ActionSet to the secondary cluster seems to work, should we automate this scenario?
    - https://github.com/kanisterio/kanister/discussions/2519 = discussion for the design proposal and community engagement
  - Upgrade GH Projects from v1 to 2 and amend release process to use
    - Release should push a notice to Kanister Slack instance, X/Twitter Go Bot?
  - Bug triage/review