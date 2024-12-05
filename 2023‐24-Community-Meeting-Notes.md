Housekeeping:
- Previous year [Kanister Community Meeting Notes](https://docs.google.com/document/d/17LiqwVkeK0MVyfvGwsHPKhaz-nvoaafyAsd7I1R6K3Y/edit#heading=h.c87q82wh5g).
- Copy previous meeting notes to carry forward agenda, topics, and update status; remove previously resolved topics. Start recording!

# 2024-12-05

## Recording
[Recording](https://veeam.zoom.us/rec/share/Jfenl0T7QVYV66erUzv4GJd_HyPLPVoRFyFSeTTCOa9Wy3aigJ4mjfa0sxr1kgSx.pR02-E1BnMO9kLly?startTime=1733418507000)
Passcode: 8$cwjy2k

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Pavan [@pavannd1](https://www.github.com/pavannd1)
- Ansh

## Agenda

- PG backup start/stop for pgdump in blueprints [Daniil] - take a look in the blueprints rework

## Community

- Working on timezones for community meeting [Mark]
- Snyk integration [Pavan, Daniil]
  - License scanning is up ([Daniil] verify that)
  - Code scanning is up
  - [Pavan] add badge(s) to readme

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation
  - DCO enabled - all commits need `-s` now

- Old helm chart versions lifecycle 
  - Remove helm_index from release artifacts PR: https://github.com/kanisterio/kanister/pull/3260 [Pavan, Mark]: review required
  - Preserve 18 months of archives in the github pages repo: PR https://github.com/kanisterio/kanister-charts/pull/2 [Mark] - notify when it's ok to merge
  - Announce cleanup [Mark]

- Tag kanister code with golang semver format
  - Pre-release tags break semver in go packages, we shouldn't do that
  - We can still tag releases

- Update maintainers in source files to point to centralized maintainers files: [Vivek]
  - kanister.maintainers@veeam.com - distribution list
  - In Helm charts: there are emails in helm charts

- Kanister.io talk accepted to SCaLEx22 (march 2025)

## Engineering

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
  - Potentially unsafe quoting: fixed
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - Pavan commented in https://github.com/kanisterio/kanister/issues/3036 to add more context on cause of high memory usage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] [Pavan] - add link to scanner


# 2024-11-21

## Recording

[Recording](https://veeam.zoom.us/rec/share/Jsnf26kMfZHTBDcr-VR-Ptq3ppNyTWdRWiXHFHCDWVIHH3M_gfaUBoQ5Ygqeo-jk.cI5Ztww15N6b_S85?startTime=1732208662000)
Passcode: RsUc!N35

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)

## Agenda

- PG backup start/stop for pgdump in blueprints [Daniil] - take a look in the blueprints rework
- KubeCon project pavillion - lots of traffic, not much follow-up so far.
  - We could do a blog post about orchestrating actions with cron
  - Extend the talk into blog and webinars [Pavan, Mark]
  - Look into https://milvus.io

## Community

- Working on timezones for community meeting [Mark]
- Snyk integration [Pavan, Daniil]
  - Import projects into snyk [Pavan]
  - Remove unnecessary projects [Pavan]
  - Switch license scanning [Daniil]

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Fossa license scanning [Daniil] - scrap that and move to snyk
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation
  - Enable DCO [Daniil]

- Old helm chart versions lifecycle 
  - Remove helm_index from release artifacts [Daniil]
  - Preserve 18 months of archives in the github pages repo [Daniil]
  - Announce cleanup [Mark]

- Tag kanister code with golang semver format (as pre-release) [Daniil]

- Update maintainers in source files to point to centralized maintainers files: [Vivek]
  - kanister.maintainers@veeam.com - distribution list
  - In Helm charts: there are emails in helm charts

## Engineering

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
  - Potentially unsafe quoting [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - [Pavan] comment in https://github.com/kanisterio/kanister/issues/3036 to add more context on cause of high memory usage
- [Discussions](https://github.com/kanisterio/kanister/discussions)


# 2024-10-24
## Recording
[Recording](https://veeam.zoom.us/rec/share/wh5rnt5CB6MIgh3CsYRXFhLYB70DH4CUju1__tBAuXxZvQMc_E6MqRrCKCYlXUNv.UYsORjHlpuivIdrZ?startTime=1729785813000)
Passcode: Bf%!1*wq

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)

## Agenda

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Fossa license scanning [Daniil]
  - Communicate emails/contacts to CNCF [Mark]
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - [Mark] [Daniil] request a DNS change for docs and charts

- Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - kanister.maintainers@veeam.com - distribution list
  - In Helm charts: there are emails in helm charts.

- KubeCon NA 2024 - there will be a Kanister booth in the project pavillion (Wednesday 15:15 - 20:00) 

## Engineering

- Release notes issue was resolved in the last release

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

- [Daniil] - move roadmap to wiki

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
  - [Daniil] - re-run and check vuln scanner in main images
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - New issues found by CodeQL [Vivek]
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - [Pavan] comment in https://github.com/kanisterio/kanister/issues/3036 to add more context on cause of high memory usage
- [Discussions](https://github.com/kanisterio/kanister/discussions)


# 2024-10-10
---
## Recording
[Video](https://veeam.zoom.us/rec/share/u0ctjnggV5zgLgOIOm1ixlXoCswp-u4hyX-tJJ9BoF-nDh1wAWdR_I8J_fgRVJXX.3z0kQhtEgMTH0CRD?startTime=1728576242000)
Passcode: =+LTLpP2

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Aaron [@aaron-kasten](https://github.com/aaron-kasten)

## Agenda
- Kanx discussion: https://github.com/kanisterio/kanister/pull/2832
  - Running commands
  - Storing logs

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow:
       - release new version of kanister to refresh docs-new and charts-new

- Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - [Daniil] request kanister.maintainers@veeam.com - to set up group accounts and give to CNCF

## Engineering

- Consolidating the release note doesn't work well. Features are not just under one feature heading but separate features headings were created. 
  - Check if it happens again on the next release (will need to add an extra note for that)
  - [Pavan] after releasing kanister mark https://github.com/kanisterio/kanister/security/advisories/GHSA-h27c-6xm3-mcqp as resolverd
- Clarify that only committed release notes are built. [Daniil] document that

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

- Contributors Feedback: PR should be encouraged to be broken down into smaller PRs to make review easier.

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
  - [Daniil] - update pinned kopia version in goreleaser
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)

# 2024-09-26
---
## Recording
[Video](https://veeam.zoom.us/rec/share/Qh4IKxc9nR-aYDHx_n3e7pOSUWGIYwsFUuGa1cDKBNqTk_2Xp7oFF6KvzBwK4EEA.20uDx1iFUiFtgdop?startTime=1727366533000)
Passcode: jE5g@U1&

## Attendees
- Anish [@anishbista60](https://github.com/anishbista60)
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugene [@e-sumin](https://www.github.com/e-sumin)
- Mark [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)

## Agenda
- Discussed Hacktoberfest participation: previous attempt had a light response, the submitters were not responsive in review, so it was not productive for the project. We will decline this year.
- Discussed moving the Roadmap to a GitHub wiki page in order to facilitate updates without the burden of a pull request.

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - [Mark, Daniil] - go through the checklist to see if we have everything in progress/addressed
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow:
       - docs-new.kanister.io: some docs are not properly formatted (see examples in functions and tutorial page) - [Daniil, Mark]
       - charts-new.kanister.io and docs-new.kanister.io DNS records created
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924
       - https://github.com/kanisterio/kanister/pull/3142 is the last PR that's pending to make sure chart is published to new repo.
       - Next step: point charts-new to https://docs-new.kanister.io/helm_charts/

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io
      - Ask CNCF what do they recommend and if they can provide an email

## Engineering

- Consolidating the release note doesn't work well. Features are not just under one feature heading but separate features headings were created.
- Clarify that only committed release notes are built.

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

- Contributors Feedback: PR should be encouraged to be broken down into smaller PRs to make review easier.

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)


# 2024-08-29
---
## Recording


## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Pavan [@pavannd1](https://www.github.com/pavannd1)

## Agenda

- Kando memory usage - [Vivek] to investigate
- https://github.com/kanisterio/kanister/discussions/3001 - [Daniil] - add to the roadmap

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - [Mark, Daniil] - go through the checklist to see if we have everything in progress/addressed
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow:
       - docs-new.kanister.io: some docs are not properly formatted (see examples in functions and tutorial page) - [Daniil, Mark]
       - charts-new.kanister.io and docs-new.kanister.io DNS records created
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924 
       - charts-new is created
       - Next step: point charts-new to https://docs-new.kanister.io/helm_charts/
         - [Daniil] Create a new repo for charts index page

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io
      - Ask CNCF what do they recommend and if they can provide an email

## Engineering

- Release:
  Release 0.110.0 was done using new flow

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)


# 2024-08-15
---
## Recording
https://veeam.zoom.us/rec/share/7q7cq_-9bw6VJQsJe4czibGsPlNmbmf1WzjEn8KhSd05O8Xds0pKQlcJMyNPjJnH.sLxVkIDZ47BdRWLj?startTime=1723737989000
Passcode: TCh9?RjN


## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)

## Agenda

Log deduplication: https://github.com/kanisterio/kanister/pull/2972 - [Eugen] - to take over testing

Security issue: https://github.com/kanisterio/kanister/security/advisories/GHSA-h27c-6xm3-mcqp#advisory-comment-107410 - [Daniil] - to look into

Helm chart options: https://github.com/kanisterio/kanister/issues/2999 - [Eugen] - to share context and more info provided by the reporter

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow: 
       - charts-new.kanister.io and docs-new.kanister.io DNS records created
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924 
       - charts-new is created
       - Next step: point charts-new to https://docs-new.kanister.io/helm_charts/

  - OpenSSF+build tasks
    - Some vulnerability tracking requirements are not met (in strict sense)

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- Release:
  Release 0.110.0 was done using new flow
  - [Daniil] to update release.md to include regenerating changelog

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Pavan: Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+):
  - [Daniil] fix/address existing security issues
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)


# 2024-08-01
---
## Recording

https://veeam.zoom.us/rec/share/SFEzorT--aKqm8Q5njQcdyHEJ1nxIUxsDxEMPJtTeMG9Vt-T6V4SyJAd-hGRvOFV.7goALIg1_-TC0T0x?startTime=1722528002000
Passcode: kD#b&$s4

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Eugen [@e-sumin](https://www.github.com/e-sumin)

## Agenda

Security:
  - Vulnerability reporting process
  - Vulnerability scanners options (unfixed vulns, gcr.io scanning reports)
    - Investigate if we can filter specific vulnerabilities which we consider irrelevant [Daniil]
      - It's quite time consuming to analyze all upstream unpatched vulnerabilities, although possible. I suggest we don't do that and don't meet the badge requirement for now.
    - Some "example" images are used in productions, move them into "released images" [Daniil]

Labels and annotations override [Vivek]

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow: 
       - charts-new.kanister.io and docs-new.kanister.io DNS records created
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924 
       - charts-new is created
       - Next step: point charts-new to https://docs-new.kanister.io/helm_charts/

  - No progress yet: OpenSSF+build tasks:
    - See security in agenda

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- Release:
  Pre-release in progress: https://github.com/kanisterio/kanister/pull/3008
  - Release notes to be added
  - Release merge planned on Friday

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.
  - Post release update to kanisterio google group

- Pavan: Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+):
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/154 [Daniil]
  - https://github.com/kanisterio/kanister/security/code-scanning/9 [Eugen]
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)

# 2024-06-20
---
## Recording
https://veeam.zoom.us/rec/share/uvHUCwGrm9TszS5zO6ywzgiJrTfcwRs5JJFfLN8MYxU9RqHu9MnUGqdom4E4Y0Hb.GjKkivL0RDdvy8Ah
- Passcode: DV*djnc2

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Philip [@psilva-veeam](https://www.github.com/psilva-veeam)

## Agenda

Security:
  - Vulnerability reporting process
  - Vulnerability scanners options (unfixed vulns, gcr.io scanning reports)
    - Investigate if we can filter specific vulnerabilities which we consider irrelevant [Daniil]
  - Github Code Scanning Alerts https://github.com/kanisterio/kanister/security/code-scanning
  - Restic release cycle is behind
    - Create a vuln report issue to address that [Daniil]

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow: 
       - charts-new and docs-new DNS records created
       - Need to re-publish charts and docs [Daniil]
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924 
       - charts-new is created

  - No progress yet: OpenSSF+build tasks:
    - See security in agenda
    - Separate image scanning to critical and non-critical, unsupported images [Daniil] - in review

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- https://github.com/kanisterio/kanister/pull/2903
  - [Eugen] to create issue describing our proposed solution

- Changelog and Release Notes with Daniil: in review

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.
  - Post release update to kanisterio google group

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR
  - This solution is expanding scope to be more generic for data movers - current focus [Daniil]

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+):
  - [Daniil]: separate release, e2e test, and example images. In review
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions): 
  - [Vivek]: Add https://github.com/kanisterio/kanister/discussions/2922 to the roadmap


# 2024-06-06
---
## Recording

Recording: https://veeam.zoom.us/rec/share/OWezD91BW_bQtZw2oG_NeBYd8CD7ePT7-YCzecrO1PCLy6EFu_g7PekZpQb455ST.G97sU0_6k1dLpi5F
Passcode: Y=8#@@Hk

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Prasad Ghangal [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Deprecation of `VolumeSnapshot` functions in favour of `CSISnapshot` - [Daniil] to communicate via docs and add to roadmap

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow: still in review, but it is publishing. @mlavi to coordinate with @hairyhum and DNS cutover https://github.com/kanisterio/kanister/issues/1436
     - Helm charts and helm index hosting https://github.com/kanisterio/kanister/issues/2924 - Mark to create charts-new.kanister.io and point to the same docs repo, test if helm works this way

  - No progress yet: OpenSSF+build tasks:
    - Security issues created, [Daniil] to look into them
    - Separate image scanning to critical and non-critical, unsupported images [Daniil] - in review

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts.
    - Google groups alias is not publicly available: google groups is a no go
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- https://github.com/kanisterio/kanister/pull/2903 - [Eugen] to post comment with our proposal on how to address time and log deduplication

- Changelog and Release Notes with Daniil: in review

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.
  - Post release update to kanisterio google group

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR
  - This solution is expanding scope to be more generic for data movers - current focus

- Pavan+Daniil: `kanister-tools` development images with `kando` can break testing due to dependencies (released vs. dev)
  - tag dev images with a SHA, reference them in testing
    - Proposal was accepted, Daniil to add a (short) commit sha tag to dev images

- Pavan: Automerge? depend-a-bot commit title problem, e.g.: https://github.com/kanisterio/kanister/commit/1cf390716ffd20c39ba4716cc224a714463eec7d
  - Was a dependabot bug, resolved

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+):
  - [Pavan]: retrigger scans now that we've updated dependencies with the recent Kanister release this week
  - [Daniil]: separate release, e2e test, and example images. In review
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - [Daniil]: to look into https://github.com/kanisterio/kanister/issues/2921 (add to the roadmap)
- [Discussions](https://github.com/kanisterio/kanister/discussions): 
  - [Vivek]: Add https://github.com/kanisterio/kanister/discussions/2922 to the roadmap

# 2024-05-23
---
## Recording

[Recording: TBD]

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages docs publishing is a part of release workflow: still in review, but it is publishing. @mlavi to coordinate with @hairyhum and DNS cutover

  - No progress yet: OpenSSF+build tasks: [Mark]: https://github.com/kanisterio/kanister/issues/2783 catch up with new security team member Philip Silva to get some help.
    - Security: discussion on policies, resources, tasks, assignments: invited Julio and Philip
      - How to privately disclose issues: github advisories and google groups are current channels
      - Separate image scanning to critical and non-critical, unsupported images [Daniil]

- May 22 2024, KCD NY, Kanister intro talk given @hairyhum

- No progress: Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - Files in the sources updated
  - In Helm charts: there are emails in helm charts. Google groups alias is not publicly available. 
    - kanisterio+managers@googlegroups.com can only be used from within the google group.
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- Changelog and Release Notes with Daniil: in review

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.
  - Post release update to kanisterio google group

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR
  - This solution is expanding scope to be more generic for data movers
- Pavan+Daniil: `kanister-tools` development images with `kando` can break testing due to dependencies (released vs. dev)
  - tag dev images with a SHA, reference them in testing?
- Pavan: Automerge? depend-a-bot commit title problem, e.g.: https://github.com/kanisterio/kanister/commit/1cf390716ffd20c39ba4716cc224a714463eec7d

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+):
  - [Pavan]: retrigger scans now that we've updated dependencies with the recent Kanister release this week
  - [Daniil]: separate release, e2e test, and example images.
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - Reviewed https://github.com/kanisterio/kanister/issues/1622
- [Discussions](https://github.com/kanisterio/kanister/discussions): moved.


# 2024-05-09

## Agenda items:

- Update Kanister homepage, docs with first time tutorial
- Old triage issues: WIP


# 2024-04-25

## Agenda items:

- Update Kanister homepage, docs with first time tutorial
- Old triage issues: WIP

## Recording

[Recording](https://veeam.zoom.us/rec/share/lTyjNVDaUZsK2JgaDZG_o4kvOFsFWfHC2XB1xsVybm4BeY0duoIm0exX5yWEZl8P.O_aAisMg7pZ6pWHR)
Passcode: +Fk@!x39

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Prasad Ghangal [@PrasadG193](https://github.com/PrasadG193)

## Community

- Update zoom meeting hosts and links [Pavan] Vivek is a host, but Daniil and Eugen are not

- Community Meeting Notes: 
  - Current: GitHub wiki

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs:
     - GH pages website publishing is working
     - GH pages docs publishing is a part of release workflow
  - OpenSSF+build tasks: [Mark]: https://github.com/kanisterio/kanister/issues/2783 catch up with new security team member Philip Silva to get some help.
    - Security: discussion on policies, resources, tasks, assignments: invited Julio and Philip
      - How to privately disclose issues: github advisories and google groups are current channels
      - Separate image scanning to critical and non-critical images [Daniil]

- May 22 2024, KCD NY, Kanister intro talk.
- [CloudNativeSecurityCon North America 2024](https://events.linuxfoundation.org/cloudnativesecuritycon-north-america/): kanister intro talk

- Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - Files in the sources updated
  - In Helm charts: there are emails in helm charts. Google groups alias is not publicly available. 
    - kanisterio+managers@googlegroups.com can only be used from within the google group.
    - [Mark] see if we can get a group email outside of google groups for something like maintainers@kanister.io

## Engineering

- Changelog and Release Notes with Daniil:
  - Reno PR: https://github.com/kanisterio/kanister/pull/2604
  - Pre-release PR: https://github.com/kanisterio/kanister/pull/2774 example pre-release https://github.com/kanisterio/kanister/pull/2814
  - Code review guide PR: https://github.com/kanisterio/kanister/pull/2772
  - Release process moving to github workflows: https://github.com/kanisterio/kanister/pull/2829

- Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.
  - Post release update to kanisterio google group

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): [Daniil]: separate release, e2e test, and example images.
- [Bugs](https://github.com/kanisterio/kanister/issues):
  [Vivek]: answer https://github.com/kanisterio/kanister/issues/2834
  [Pavan] [Julio]: continue discussion about https://github.com/kanisterio/kanister/issues/2822
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change.


# 2024-04-11

## [Recording](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2FPxeGPPJ-k-uYizEoJhlgIOqn-pipnIZW2GTdigROoJwBzbf39CwahOU6VUK4z-v4.GUQpJStJh9OU_q0K&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7Cf9069af2478b4321717d08dc5a502e6b%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638484547621515958%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=Qp368oFyD9vs2hZu8v0ObKmIe%2BJ861YYkZBnVdrtW%2Fg%3D&reserved=0)
Passcode: P8!1O^4= 

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)
- Pavan [@pavannd1](https://www.github.com/pavannd1)
- Prasad Ghangal [@PrasadG193](https://github.com/PrasadG193)
- Abhijit Mukherjee [@mabhi](https://github.com/mabhi)

## Agenda items:
- Michael Courcy: customer use case and challenges
  - https://www.postgresql.org/docs/current/continuous-archiving.html#BACKUP-LOWLEVEL-BASE-BACKUP
  - KubeOps patch?

## Community

- Update zoom meeting hosts and links [Pavan]

- Community Meeting Notes: 
  - Current: GitHub wiki
  - [Mark] to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members).

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs: GH pages website publishing is working
  - OpenSSF+build tasks: [Mark]: https://github.com/kanisterio/kanister/issues/2783 catch up with new security team member Philip Silva to get some help.
    - Security: discussion on policies, resources, tasks, assignments: invited Julio and Philip
      - How to privately disclose issues: https://github.com/kanisterio/kanister/security/advisories 
        - Mention google group private reporting in security policy [Daniil]
      - Mark.S points out reporting security issues without requiring a GitHub account would be better for the future.
      - Separate image scanning to critical and non-critical images [Daniil]
      - Julio asks to be a reviewer on our security.md policy updates

- May 22 2024, KCD NY, Kanister intro talk.
- [CloudNativeSecurityCon North America 2024](https://events.linuxfoundation.org/cloudnativesecuritycon-north-america/): kanister intro talk

- Update maintainers in source files to point to centralized maintainers files: [Eugen].
  - In Helm charts: there are emails in helm charts. [Pavan] and [Mark] to check if we can use a group email kanisterio+managers@googlegroups.com instead?
    - kanisterio+managers@googlegroups.com can only be used from within the google group.

## Engineering

- Changelog and Release Notes with Daniil:
  - Reno PR: https://github.com/kanisterio/kanister/pull/2604
  - Pre-release PR: https://github.com/kanisterio/kanister/pull/2774 example pre-release https://github.com/kanisterio/kanister/pull/2814
  - Code review guide PR: https://github.com/kanisterio/kanister/pull/2772

- Release should push a notice to Kanister Slack instance, X/Twitter.
  	- [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  	- [Vivek] notify on Slack when the release is created.
  	- [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
          - FOSS mastodon: closed community.
          - Main mastodon: [Mark] to sign up.
        - Post release update to kanisterio google group [Daniil]: update release.md to include that

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): [Daniil]: separate release, e2e test, and example images.
- [Bugs](https://github.com/kanisterio/kanister/issues):
  [Vivek]: answer to https://github.com/kanisterio/kanister/issues/2798 with a workaround and create an issue to describe the workarind in docs
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change.

# 2024-03-28

## [Recording](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2FpRoGv-ZRn3qCdDrVdWfjwiaqniK30-uaAPE8h59DR4KEhB00jSLAblhr09SrjdSW.FpSp0B1hNxrMraWV&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7Cf4bb2bfae55c4d946a5f08dc4f4e8ed7%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638472446050491355%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=qk3%2F4LDXjZXgzDdrkvWssY7Tepm8ZjUWRncXeKv7oM0%3D&reserved=0)
Passcode: a99zR0?y

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark Lavi [@mlavi](https://www.github.com/mlavi)
- Philip [@psilva-veeam](https://www.github.com/psilva-veeam)
- Pavan [@pavannd1](https://www.github.com/pavannd1)
- Mark Severson [@miquella](https://www.github.com/miquella)
- Julio [@julio-lopez](https://www.github.com/julio-lopez)

## Community
- Community Meeting Notes: 
  - Current: GitHub wiki
  - [Mark](https://www.github.com/mlavi) to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members).

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing.
  - Progress on GH pages and docs: GH pages website publishing is working
  - OpenSSF+build tasks: [Mark](https://www.github.com/mlavi): https://github.com/kanisterio/kanister/issues/2783 catch up with new security team member Philip Silva to get some help.
    - Security: discussion on policies, resources, tasks, assignments: invited Julio and Philip
      - How to privately disclose issues: https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability - enabled, [Mark](https://www.github.com/mlavi): modify the policy doc to mention that
      - Mark.S points out reporting security issues without requiring a GitHub account would be better for the future.
      - Separate image scanning to critical and non-critical images [Daniil](https://www.github.com/hairyhum)
      - Julio asks to be a reviewer on our security.md policy updates

- May 22 2024, KCD NY, Kanister intro talk.
- [CloudNativeSecurityCon North America 2024](https://events.linuxfoundation.org/cloudnativesecuritycon-north-america/): kanister intro talk

- Update maintainers in source files to point to centralized maintainers files: [Eugen](https://www.github.com/e-sumin).
  - In Helm charts: there are emails in helm charts. [Pavan](https://www.github.com/pavannd1) and [Mark](https://www.github.com/mlavi) to check if we can use a group email instead?

## Engineering

- Changelog and Release Notes with Daniil:
  	- [RENO Changelog Generation](https://github.com/kanisterio/kanister/discussions/2605) discussion.
  	- [Daniil](https://www.github.com/hairyhum) add pre-release step to have a check for PRs without release notes.
  	- [Daniil](https://www.github.com/hairyhum) to add reviewers.md file to the repo.
        - Release: RENO changelog requires augmenting release process, move documentation to Wiki?

- Release should push a notice to Kanister Slack instance, X/Twitter.
  	- [Team] tweet about release when created: kanisterio account is out of reach, [Mark](https://www.github.com/mlavi) we need to create a new one.
  	- [Vivek](https://www.github.com/viveksinghggits) notify on Slack when the release is created.
  	- [Mark](https://www.github.com/mlavi) check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
          - FOSS mastodon: closed community.
          - Main mastodon: [Mark](https://www.github.com/mlavi) to sign up.

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - https://github.com/kanisterio/kanister/pull/1968 - we need to find a different owner for this PR

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): [Daniil](https://www.github.com/hairyhum): separate release, e2e test, and example images.
- [Bugs](https://github.com/kanisterio/kanister/issues):
  [Vivek](https://www.github.com/viveksinghggits): to create an issue to add `--dry-run` support for helm tests  
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change.

- Reconfigure stale bot to not close accepted issues (e.g. add tags indicating acceptance, assign to someone)

# 2024-03-14

## Recording
[Recording](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fkasten-io.zoom.us%2Frec%2Fshare%2F2w3e8JrrHEzAaSGxyEh4tjhuEbA12Sp6ioM2c3BDx8yJoQWfN415FfTy4tkkgzup.HlgmAnHiy0y1MoNu&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7C7aee093be3cc4cd35aea08dc44465a7e%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638460316159930304%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=5FFmlMeUtvXdAZTvzzhDt1AV%2BIxsFJcb2y8nvia44Rc%3D&reserved=0)

Passcode: Cgyd=be2

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Community
- Community Meeting Notes: 
  - Current: GitHub wiki
  - [Mark](https://www.github.com/mlavi) to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members).

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team, there is still some process in accepting it on CNCF.
  - Progress on GH pages and docs: no progress so far.
  - OpenSSF+build tasks: [Mark](https://www.github.com/mlavi): catch up with new security team member Philip Silva to get some help.

- Next week, there will be multiple KubeCon opportunities around Kanister!
  - Veeam is a Silver member of the CNCF, a Gold Sponsor of [KubeCon + CloudNativeCon Europe in Paris from March 19 – 22](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/), and the original [Kanister.io](http://kanister.io/) contributor.
  - The [Kanister.io](http://kanister.io/) booth in the CNCF Project Pavilion is open on Wednesday all day.
  - Stop by Veeam’s booth (E11) for in-person Kanister demonstrations.
  - The [Data on Kubernetes Community Day](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/data-on-kubernetes-day/) co-located event on Tuesday to discuss persistent workload challenges and developments.

- May 22 2024, KCD NY, Kanister intro talk.

- Update maintainers in source files to point to centralized maintainers files: [Eugen](https://www.github.com/e-sumin).
  - In Helm charts: copy the list?

## Engineering

- Changelog and Release Notes with Daniil:
  	- [Conventional Commits](https://github.com/kanisterio/kanister/discussions/2582) discussion, WIP on documenting convention: https://github.com/kanisterio/kanister/pull/2645 - merged.
  	- [RENO Changelog Generation](https://github.com/kanisterio/kanister/discussions/2605) discussion.
  	- [Daniil](https://www.github.com/hairyhum) add pre-release step to have a check for PRs without release notes.
  	- [Daniil](https://www.github.com/hairyhum) to add reviewers.md file to the repo.

- Release should push a notice to Kanister Slack instance, X/Twitter.
  	- [Team] tweet about release when created: kanisterio account is out of reach, [Mark](https://www.github.com/mlavi) we need to create a new one.
  	- [Vivek](https://www.github.com/viveksinghggits) notify on Slack when the release is created.
  	- [Mark](https://www.github.com/mlavi) check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
          - FOSS mastodon: closed community.
          - Main mastodon: [Mark](https://www.github.com/mlavi) to sign up.

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597.
  - No updates so far.

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): [Daniil](https://www.github.com/hairyhum): to check vulnerability scanner results.
 - https://github.com/kanisterio/kanister/issues/2725 - add Philip as a reviewer/assignee to this issue.
- [Bugs](https://github.com/kanisterio/kanister/issues): [Vivek](https://www.github.com/viveksinghggits): to update https://github.com/kanisterio/kanister/issues/2707.
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change.


# 2024-02-29

## Recording
[Recording](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fkasten-io.zoom.us%2Frec%2Fshare%2Fgbdd9CqbcLCcUX4JYJwlrfWFgKy4E4RgovvcOR7MhFmd57I707k17kdbE5LwNjC4.wAq_7LCImUDCt65F&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7C9617ed9b7b13454ec58908dc3950549f%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638448264388591682%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0%7C%7C%7C&sdata=0zh7guvbeQJZZTbJIeZ5%2FRukOSeyJe0jZs3rwGmXEfk%3D&reserved=0)

Passcode: yz24=4&+

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)
- Pavel [@plar](https://www.github.com/plar)
- Pavan [@pavannd1](https://www.github.com/pavannd1)

## Community
- Community Meeting Notes: 
  - Current: GitHub wiki
  - [Mark](https://www.github.com/mlavi) to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members)

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Progress on GH pages and docs: 
    - New docs build
    - No progress on publishing
  - Legal: still in process 
  - OpenSSF+build tasks ([Mark](https://www.github.com/mlavi) has Veeam cybersecurity team in sync)

- Next month, there will be multiple KubeCon opportunities around Kanister!
  - Veeam is a Silver member of the CNCF, a Gold Sponsor of [KubeCon + CloudNativeCon Europe in Paris from March 19 – 22](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/), and the original [Kanister.io](http://kanister.io/) contributor.
  - The [Kanister.io](http://kanister.io/) booth in the CNCF Project Pavilion is open on Wednesday all day
  - Stop by Veeam’s booth (E11) for in-person Kanister demonstrations
  - The [Data on Kubernetes Community Day](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/data-on-kubernetes-day/) co-located event on Tuesday to discuss persistent workload challenges and developments

- Update maintainers in source files to point to centralized maintainers files: [Eugen](https://www.github.com/e-sumin)
  - In Helm charts: copy the list?

- [Mark](https://www.github.com/mlavi) had an article published for KubeCon and Kanister: [Making databases agile on Kubernetes: Kanister.io with GitOps](https://tfir.io/making-databases-agile-on-kubernetes-kanister-io-with-gitops/)

## Engineering

- Changelog and Release Notes with Daniil:
  	- [Conventional Commits](https://github.com/kanisterio/kanister/discussions/2582) discussion, WIP on documenting convention: https://github.com/kanisterio/kanister/pull/2645
  	- [RENO Changelog Generation](https://github.com/kanisterio/kanister/discussions/2605) discussion
  	- [Daniil](https://www.github.com/hairyhum) add pre-release step to have a check for PRs without release notes
  	- [Daniil](https://www.github.com/hairyhum) to add reviewers.md file to the repo

- Release should push a notice to Kanister Slack instance, X/Twitter
  	- [Team] tweet about release when created: [Pavan](https://www.github.com/pavannd1) to get access to kanisterio account
  	- [Vivek](https://www.github.com/viveksinghggits) notify on Slack when release is created
  	- [Mark](https://www.github.com/mlavi) check other OSS channels to ping (e.g. bluesky, mastodon, linkedin?)

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597
  	- In progress, performance to be figured out

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): [Daniil](https://www.github.com/hairyhum): to check vulnerability scanner results
- [Bugs](https://github.com/kanisterio/kanister/issues): [Vivek](https://www.github.com/viveksinghggits): to update https://github.com/kanisterio/kanister/issues/2707
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change


# 2024-02-15

## Recording
TBD

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Eugen [@e-sumin](https://www.github.com/e-sumin)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Community
- Google Doc access for Community Meeting Notes: how to remedy?
  	- [Mark](https://www.github.com/mlavi) to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members)
  	- Fallback: Moved to GitHub wiki

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  	- Progress on GH pages and docs, will check with Veeam Legal on status of agreement
  	- OpenSSF+build tasks ([Mark](https://www.github.com/mlavi) has Veeam cybersecurity team in sync)
- Next month, there will be multiple KubeCon opportunities around Kanister!
  - Veeam is a Silver member of the CNCF, a Gold Sponsor of [KubeCon + CloudNativeCon Europe in Paris from March 19 – 22](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/), and the original [Kanister.io](http://kanister.io/) contributor.
  - The [Kanister.io](http://kanister.io/) booth in the CNCF Project Pavilion is open on Wednesday from 10:45 am to 3:00 pm
  - Stop by Veeam’s booth (E11) for in-person Kanister demonstrations
  - The [Data on Kubernetes Community Day](https://events.linuxfoundation.org/kubecon-cloudnativecon-europe/co-located-events/data-on-kubernetes-day/) co-located event on Tuesday to discuss persistent workload challenges and developments

## Engineering

- Changelog and Release Notes with Daniil:
  	- [Conventional Commits](https://github.com/kanisterio/kanister/discussions/2582) discussion, WIP on documenting convention: https://github.com/kanisterio/kanister/pull/2645
  	- [RENO Changelog Generation](https://github.com/kanisterio/kanister/discussions/2605) discussion
  	- [Daniil](https://www.github.com/hairyhum) add pre-release step to have a check for PRs without release notes
  	- [Daniil](https://www.github.com/hairyhum) to add reviewers.md file to the repo

- Release should push a notice to Kanister Slack instance, X/Twitter
  	- [Team] tweet about release when created
  	- [Vivek](https://www.github.com/viveksinghggits) notify on Slack when release is created
  	- [Mark](https://www.github.com/mlavi) check other OSS channels to ping

- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597
  	- In progress, performance to be figured out

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): No change
- [Bugs](https://github.com/kanisterio/kanister/issues): No change
- [Discussions](https://github.com/kanisterio/kanister/discussions): No change

# 2024-02-01
## Recording
TBD

## Attendees
- Daniil @hairyhum
- Eugen @e-sumin
- Mark @mlavi
- Pavan @pavannd1
- Vivek @viveksinghggits

## Community
- Google Doc access for Community Meeting Notes: how to remedy?
  - Veeam Corporate IT policies: no public read only document, all must be authenticated and then given permissions 
  - [Mark Lavi](mailto:mark.lavi@veeam.com) to experiment with: [kanisterio Google Group](https://groups.google.com/u/1/g/kanisterio/members)
  - Fallback: Move to GitHub wiki, discussions, markdown in repo?
- Kanister CNCF Sandbox Project[ Onboarding Tasks](https://github.com/cncf/toc/issues/1172)
  - Lots in progress, lots of requests for help on OpenSSF+build tasks
  - Marketing: asked for white paper publishing on kanister.io
    - [Mark Lavi](mailto:mark.lavi@veeam.com) to add gated link

## Engineering
- Changelog and Release Notes with Daniil:
  - [RENO Changelog Generation](https://github.com/kanisterio/kanister/discussions/2605) discussion
  - [Conventional Commits](https://github.com/kanisterio/kanister/discussions/2582) discussion
  - Will lead to updated [contributor](https://github.com/kanisterio/kanister/blob/master/CONTRIBUTING.md) documentation
- CI workflow improvements
  - Daniil: Rework is done, caching didn’t add much.
- Restic depreciation:
    - Done: Official notice in community meeting: deprecating Restic backup functions (restore remains to allow artifact use), next steps: backlog assignment
- Vivek: Release should push a notice to Kanister Slack instance, X/Twitter Go Bot Vivek bot details: Feb 16, 2023 last activity, account now inactive?
- Pavan: Kopia Server in Kanister = https://github.com/kanisterio/kanister/pull/2597
  - Phase 2 Design in progress: gRPC API with Go invocation to replace Go wrapper around CLI commands

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+): Reviewed all 5
- [Bug](https://github.com/kanisterio/kanister/issues)s: Reviewed
- Idea: discussion triage
- No progress:
  - Upgrade GH Projects from v1 to 2 and amend release process to use
  - [Examples](https://github.com/kanisterio/kanister/tree/master/examples) blueprints directory:[ https://github.com/kanisterio/kanister/issues/2212](https://github.com/kanisterio/kanister/issues/2212) = Blueprint reorganization and support
    - Added to CNCF Onboarding project

# 2024-01-04

## Recording
- TBD

## Attendees
- Pavan @pavannd1
- Prasad @PrasadG193
- Mark @mlavi
- Eugen
- Vivek @viveksinghggits

## Community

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

## Engineering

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
- No progress:
  - Upgrade GH Projects from v1 to 2 and amend release process to use
    - Release should push a notice to Kanister Slack instance, X/Twitter Go Bot (Vivek to check the bot details)?
  - [Examples](https://github.com/kanisterio/kanister/tree/master/examples) blueprints directory: https://github.com/kanisterio/kanister/issues/2212 = Blueprint reorganization and support
    - [Mark Lavi](mailto:mark.lavi@veeam.com) No progress
    - Decision to move to own blueprint repo
  - Kopia Server in Kanister:
    - Phase 2 Design in progress: gRPC API with Go invocation to replace Go wrapper around CLI commands
## [Bug triage/review](https://github.com/kanisterio/kanister/issues)
  - Feature request: application mobility for Kanister
      - https://github.com/kanisterio/kanister/discussions/2519 = discussion for the design proposal and community engagement

# 2023-12-21

## Recording
- TBD

## Attendees
- Daniil @hairyhum
- Pavan @pavannd1
- Prasad @PrasadG193
- Mark @mlavi
- Vivek @viveksinghggits

## Community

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

## Engineering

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

## [Bug triage/review](https://github.com/kanisterio/kanister/issues)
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

## Recording
- TBD

## Attendees
- Daniil @hairyhum
- Eugene @e-sumin
- Pavan @pavannd1
- Mark @mlavi

## Community

- Google Doc access: how to remedy? Mark captures these notes until we resolve. 
- CNCF Webinar 2023-12-05: [Protect Your Stateful Kubernetes Workloads with Kanister](https://community.cncf.io/events/details/cncf-cncf-online-programs-presents-cncf-live-webinar-protect-your-stateful-kubernetes-workloads-with-kanister/)
  - https://github.com/kanisterio/demo/blob/main/webinar/cncf.io/CNCF.ioWebinar-Kanister.io-Visualizer.pptx
- KubeCon: [Veeam Press Release on Sandbox Project acceptance](https://www.veeam.com/news/kasten-by-veeams-kanister-accepted-by-cloud-native-computing-foundation-cncf-as-sandbox-project.html)
- No progress:
  - Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/cncf/toc/issues/1172): @mlavi to create GitHub issues
    - Kanister governance: @mlavi PR from private branch
  - Marketing: @mlavi asked for white paper publishing on kanister.io: no update

## Engineering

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