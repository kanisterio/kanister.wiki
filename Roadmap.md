# Kanister Roadmap

Please join the Kanister community to give feedback on the roadmap
 and open issues with your suggestions.

## Project and [Governance](Governance.md) Work

1. Lifecycle for contributors: Roles, Privs, and lifecycle
   1. project admin?
   2. maintainer (core)
   3. reviewer+approval: PR + branch protections?
   4. contributor
2. Blueprints Maintenance and Support Policy
   1. project test matrix: Kopia vs Restic vs Stow, downstream adopters vs Kanister standalone
   2. community maintained examples: move to a new public repo

## Development Work

### Prioritized (Doing):
1. Datamover abstraction layer and primitives to replace Kopia-specific repository server and functions: https://github.com/kanisterio/kanister/issues/3484
1. [ARM support](https://github.com/kanisterio/kanister/issues/2254) it's possible manually, @daniil add missing documentation

### Backlog: (Ideas and maintenance, unprioritized)
1. Support for creation of blueprints/actionsets in application namespaces https://github.com/kanisterio/kanister/discussions/2922
1. [Progress on OpenSSF Best Practices Badge](https://github.com/kanisterio/kanister/issues/2783)
1. Remove deprecated blockstorage functions after some time https://github.com/kanisterio/kanister/pull/2929
1. Track parallel running phases https://github.com/kanisterio/kanister/issues/2270
1. Support for DB operators using S3 as a destination https://github.com/kanisterio/kanister/discussions/2902

#### Discussion and Issues to be created/qualified:
1. Track and log events triggered by Blueprint Actions: @vivek to sync with @PrasadG193 to create
1. Deprecate Restic, blocked on Kopia work: https://github.com/kanisterio/kanister/issues/3485
1. Replace http://gopkg.in/check.v1 with a better test framework
1. App mobility: [discussion](https://github.com/kanisterio/kanister/discussions/2519) 
1. Hashicorp Vault integration for Repository Server secrets: @mlavi to create
1. Kubectl plugin for kanctl: discuss pros and cons
1. Improved output parsing for long running operations
1. Research PodRunner in context of 2025 Kubernetes batch/job runner facilities

#### Existing Requests
1. Generate Kanister controller using KubeBuilder - currently based on Rook operator
  resurrect https://github.com/kanisterio/kanister/issues/193
1. Make sure Repository Server controller can run from Kanister controller image.
1. Support iterating over multiple resources with the same function https://github.com/kanisterio/kanister/discussions/3001
1. Harden RBAC for worker pods https://github.com/kanisterio/kanister/issues/1550
1. Update S3 library to address kando memory usage https://github.com/kanisterio/kanister/issues/3036