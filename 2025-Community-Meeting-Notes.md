Housekeeping:
- Previous year [Kanister Community Meeting Notes](https://github.com/kanisterio/kanister/wiki/2023%E2%80%9024-Community-Meeting-Notes).
- Copy previous meeting notes to carry forward agenda, topics, and update status; remove previously resolved topics. Start recording!

Meeting call:

https://teams.microsoft.com/meet/27661616185368?p=4ugDrFJ7xcBuAwT1a0

## Next meeting agenda
- There is a discussion in slack regarding missing docs such as RBAC settings for tutorial and a list of existing blueprints https://cloud-native.slack.com/archives/C08J4RJC9HA/p1758809232061589


# 2025-01-15

## Attendees
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Data mover abstraction work is paused till we find new owner.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Vlad can help with the next move to find alternatives to bitnamilegacy.

- Support for operator based app backup:
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Shikhar will add operators research in his transition doc. [Shikhar to follow-up on the list of operators]
  - Example PGO operator supports volumes or s3 etc. https://github.com/kanisterio/kanister/pull/2448
  - Prev. KubeOps function was added for similar use case to develop BP for PGO - https://docs.kanister.io/functions.html#kubeops

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal [Shikhar to check with Gaurav]
  - Domain transfer [Shikhar] - in progress 
    - Gaurav is aware, can help with the next move. [Shikhar to follow-up with Gaurav about the domain transfer]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)
  - Next steps: First announce in github and then drop the S3 links from https://github.com/kanisterio/kanister-charts/blob/main/index.yaml. The announcement can refer to the newer index.yaml using https://github.com/kanisterio/kanister/releases/download/0.116.0/kanister-operator-<version>.tgz format for the link.
  - [Pending] Prasad and Shikhar will coordinate to make an announcement and we'll cleanup soon. Prasad can help with initial draft with the use of AI.
    - Prasad waiting for review on announcement draft. Need to decide the time window till when we will be supporting older helm chart.

- [Shikhar] in progress (Shikhar wil pick this u after the domain discussion):
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this off to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments
  - Shikhar to follow-u with Gaurav on the blog and mark done.

- Respond to the backupData method expiration in CNCF slack [Shikhar]
  - We confirmed that the function won't be deprecated. We should remove the note
  - [Prasad] To file an issue to remove the deprecation note

## Engineering

- Kanister Release Discussion
  - The release frequency is ad-hoc right now. ~ Once a month.
  - We can cut release this week

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - We have automation to post msg in CNCF Slack
  - We have @kanisterio handle on twitter, maybe we should find the owner and make some activity [Shikhar]
  - [Team] post release notes in mailing lists - see if we can automate that [Prasad to check on mailing list]

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (on-hold until we find new owner)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/3583 [Prasad to check if Saqib can pick this up]

## Triage and Review

- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - - take https://github.com/kanisterio/kanister/issues/3603 [high priority, PR in review https://github.com/kanisterio/kanister/pull/3711]
  - - https://github.com/kanisterio/kanister/issues/3725 - Probably we need to fix reconcile logic for ActionSet CR to update the state after controller restart.
      - Need to find owner
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - PR has been raised to fix the issue: https://github.com/kanisterio/kanister/pull/3630
  - - Rohit reviewed the PR and it looks good. Need to follow up with author to fix the CI and some tests.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.
      - Prasad can file the issue since Daniil is on PTO 
- New Security Advisories
  - https://github.com/kanisterio/kanister/security/advisories



# 2025-11-20

## Attendees
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Consider Kanister release current week considering the GLIBC issue is fixed.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Vlad can help with the next move to find alternatives to bitnamilegacy.

- Mark's alternatives research:
  - Before we move CI/CD / Operator testing over we'd need to cleanup internal blueprints.
  - - The blueprints have been moved, the related PR to update the tests (which had to be reverted due to CI breakage), we'll merge it again after fixes.
  - - https://github.com/kanisterio/kanister/pull/3693
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Shikhar will add operators research in his transition doc. [Shikhar to follow-up on the list of operators]
  - Example PGO operator supports volumes or s3 etc. https://github.com/kanisterio/kanister/pull/2448

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal [Shikhar to check with Gaurav]
  - Domain transfer [Mark] - in progress
  - Gaurav is aware, can help with the next move. [Shikhar to follow-up with Gaurav about the domain transfer]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)
  - Next steps: First announce in github and then drop the S3 links from https://github.com/kanisterio/kanister-charts/blob/main/index.yaml. The announcement can refer to the newer index.yaml using https://github.com/kanisterio/kanister/releases/download/0.116.0/kanister-operator-<version>.tgz format for the link.
  - [Pending] Prasad and Shikhar will coordinate to make an announcement and we'll cleanup soon. Prasad can help with initial draft with the use of AI.
    - Prasad waiting for review on announcement draft. Need to decide the time window till when we will be supporting older helm chart.

- [Mark] in progress (Shikhar wil pick this u after the domain discussion):
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this offf to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments
  - Shikhar to follow-u with Gaurav on the blog and mark done.

- Respond to the backupData method expiration in CNCF slack [Shikhar]
  - Daniil/Mark have been owning the discussion but Daniil is out, so Shikhar to catch up with the group.
  - Scale down the pods accessing pod with copyVolData to make sure noon is acting the volume and then run backup, but this is disruptive to guarantee consistency.

## Engineering

- Kanister Release Discussion
  - The release frequency is ad-hoc right now. ~ Once a month.
  - We can cut release this week

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil doing it instantaneously]

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (in-progress)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254 (blueprint refactor + E2E tests + running tests with new arch / not new test just env) - Varuni
  - https://github.com/kanisterio/kanister/issues/3583 [Prasad to check if Saqib can pick this up]

## Triage and Review

- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Need to debug and resolve the issue. Alka to triage the issues
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - - take https://github.com/kanisterio/kanister/issues/3603 [high priority, PR in review https://github.com/kanisterio/kanister/pull/3711]
  - - Quick investigation reveals that this would require a large refactor. Not starting it until bandwidth clear up / we find a new assignee. ETA ~3-4 months from August 2025.
  - - https://github.com/kanisterio/kanister/issues/3725 - Probably we need to fix reconcile logic for ActionSet CR to update the state after controller restart.
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - PR has been raised to fix the issue: https://github.com/kanisterio/kanister/pull/3630
  - - Rohit reviewed the PR and it looks good. Need to follow up with author to fix the CI and some tests.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.
      - Prasad can file the issue since Daniil is on PTO 
- New Security Advisories
  - https://github.com/kanisterio/kanister/security/advisories



# 2025-11-6

## Attendees
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Consider Kanister release current week.
- - @k.grah is working on a go1.25 GLIBC issues with three kanister tools images, once he has a fix then we'll release after that.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Vlad can help with the next move to find alternatives to bitnamilegacy.

- Mark's alternatives research:
  - Before we move CI/CD / Operator testing over we'd need to cleanup internal blueprints.
  - - The blueprints have been moved, the related PR to update the tests (which had to be reverted due to CI breakage), we'll merge it again after fixes.
  - - https://github.com/kanisterio/kanister/pull/3693
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Shikhar will add operators research in his transition doc. [Shikhar to follow-up on the list of operators]
  - Example PGO operator supports volumes or s3 etc. https://github.com/kanisterio/kanister/pull/2448

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal [Shikhar to check with Gaurav]
  - Domain transfer [Mark] - in progress
  - Gaurav is aware, can help with the next move. [Shikhar to follow-up with Gaurav about the domain transfer]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)
  - Next steps: First announce in github and then drop the S3 links from https://github.com/kanisterio/kanister-charts/blob/main/index.yaml. The announcement can refer to the newer index.yaml using https://github.com/kanisterio/kanister/releases/download/0.116.0/kanister-operator-<version>.tgz format for the link.
  - [Pending] Prasad and Shikhar will coordinate to make an announcement and we'll cleanup soon. Prasad can help with initial draft with the use of AI.

- [Mark] in progress (Shikhar wil pick this u after the domain discussion):
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this offf to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments
  - Shikhar to follow-u with Gaurav on the blog and mark done.

- Respond to the backupData method expiration in CNCF slack [Shikhar]
  - Daniil/Mark have been owning the discussion but Daniil is out, so Shikhar to catch up with the group.
  - Scale down the pods accessing pod with copyVolData to make sure noon is acting the volume and then run backup, but this is disruptive to guarantee consistency.

## Engineering

- Kanister Release Discussion
  - The release frequency is ad-hoc right now. ~ Once a month.
  - - @k.grah is working on a go1.25 GLIBC issues with three kanister tools images, once he has a fix then we'll release after that.

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil doing it instantaneously]
  - Prasad mentioned that there was an exiting bot to do these updates

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (in-progress)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254 (blueprint refactor + E2E tests + running tests with new arch / not new test just env) - Varuni
  - https://github.com/kanisterio/kanister/issues/2270 [Shikhar to find a new owner for this]
  - https://github.com/kanisterio/kanister/issues/3583 [Amey can pick this up, Shikhar to coordinate with Denis/Yuri]

## Triage and Review

- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning) - Alka can check with Julio.
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - - take https://github.com/kanisterio/kanister/issues/3603 [high priority, PR in review https://github.com/kanisterio/kanister/pull/3711]
  - - Quick investigation reveals that this would require a large refactor. Not starting it until bandwidth clear up / we find a new assignee. ETA ~3-4 months from August 2025.
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - PR has been raised to fix the issue: https://github.com/kanisterio/kanister/pull/3630
  - - Was able to repro. Tried using copilot to edit, not useful yet. We'll wait for bandwidth to open up as this deserves more time.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.
      - Prasad can file the issue since Daniil is on PTO 
- New Security Advisories
  - https://github.com/kanisterio/kanister/security/advisories

# 2025-10-23

Temporary Meeting link for today: https://veeam.zoom.us/j/97256186230
Passcode: TBD

## Attendees
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Shikhar to setup a new meeting series for the Kanister committee meeting as the original host (Mark) is now inactive.
- Consider Kanister release current week.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Current short-term focus: switch to bitnamilegacy https://github.com/kanisterio/kanister/issues/3582#issuecomment-3184809124
  - - Vlad picked up internal work, PRs already merged switching from "bitnamilegacy" repo.
  - Prasad highlighted that the temporary switch has been done for a while, no E2E failures since then.
  - Vlad can help with the next move to find alternatives to bitnamilegacy.

- Mark's alternatives research:
  - Before we move CI/CD / Operator testing over we'd need to cleanup internal blueprints.
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Mark will add operators research in his transition doc. [Shikhar to follow-up on the list of operators]
  - Example PGO operator supports volumes or s3 etc. https://github.com/kanisterio/kanister/pull/2448

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal
  - Domain transfer [Mark] - in progress
  - Gaurav is aware, can help with the next move. [Shikhar to follow-up with Gaurav about the domain transfer]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)
  - Next steps: First announce in github and then drop the S3 links from https://github.com/kanisterio/kanister-charts/blob/main/index.yaml. The announcement can refer to the newer index.yaml using https://github.com/kanisterio/kanister/releases/download/0.116.0/kanister-operator-<version>.tgz format for the link.
  - [Pending] Prasad and Shikhar will coordinate to make an announcement and we'll cleanup soon.

- [Mark] in progress:
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this offf to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments
  - Shikhar to follow-u with Gaurav on the blog and mark done.

## Engineering

- Kanister Release Discussion
  - The release frequency is ad-hoc right now. ~ Once a month.
  - We should do release this week.

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil doing it instantaneously]

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (in-progress)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254 (blueprint refactor + E2E tests + running tests with new arch / not new test just env)
  - https://github.com/kanisterio/kanister/issues/2270
  - https://github.com/kanisterio/kanister/issues/3583
  - Check with Amey if he can pick up anything

## Triage and Review

- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning) - Alka can check with Julio.
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Shikhar will help find bandwidth] - take https://github.com/kanisterio/kanister/issues/3603 [high priority]
  - - Quick investigation reveals that this would require a large refactor. Not starting it until bandwidth clear up / we find a new assignee. ETA ~3-4 months from August 2025.
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - PR has been raised to fix the issue: https://github.com/kanisterio/kanister/pull/3630
  - - Was able to repro. Tried using copilot to edit, not useful yet. We'll wait for bandwidth to open up as this deserves more time.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.
      - Prasad can file the issue since Daniil is on PTO 


# 2025-09-25

Temporary Meeting link for today: https://veeam.zoom.us/j/97256186230
Passcode: TBD

## Attendees
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Shikhar to setup a new meeting series for the Kanister committee meeting as the original host (Mark) is now inactive.
- Consider Kanister release current week.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Current short-term focus: switch to bitnamilegacy https://github.com/kanisterio/kanister/issues/3582#issuecomment-3184809124
  - - Vlad picked up internal work, PRs already merged switching from "bitnamilegacy" repo.
  - Prasad highlighted that the temporary switch has been done for a while, no E2E failures since then.
  - Vlad can help with the next move to find alternatives to bitnamilegacy.

- Mark's alternatives research:
  - Before we move CI/CD / Operator testing over we'd need to cleanup internal blueprints.
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Mark will add operators research in his transition doc. [Shikhar to follow-up on the list of operators]
  - Example PGO operator supports volumes or s3 etc.

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal
  - Domain transfer [Mark] - in progress
  - Gaurav is aware, can help with the next move. [Shikhar to follow-up with Gaurav about the domain transfer]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)
  - Next steps: First announce in github and then drop the S3 links from https://github.com/kanisterio/kanister-charts/blob/main/index.yaml. The announcement can refer to the newer index.yaml using https://github.com/kanisterio/kanister/releases/download/0.116.0/kanister-operator-<version>.tgz format for the link.
  - Prasad and Shikhar will coordinate to make an announcement and we'll cleanup soon.

- [Mark] in progress:
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this offf to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments
  - Shikhar to follow-u with Gaurav on the blog and mark done.

## Engineering

- Kanister Release Discussion
  - The release frequency is ad-hoc right now. ~ Once a month.
  - Skip the release in the current week.

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil doing it instantaneously]
  - Daniil is going to be on leave, Prasad is taking over. (QA + Release)

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (in-progress)

- Blueprints
  - Move examples to blueprints repo - https://github.com/kanisterio/kanister/issues/2212 - in progress
  - Varuni is updating E2E (post this we can clean the kanister repo)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254 (blueprint refactor + E2E tests + running tests with new arch / not new test just env)
  - https://github.com/kanisterio/kanister/issues/2270
  - https://github.com/kanisterio/kanister/issues/3583

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning) - Alka can check with Julio.
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Shikhar will help find bandwidth] - take https://github.com/kanisterio/kanister/issues/3603 [high priority]
  - - Quick investigation reveals that this would require a large refactor. Not starting it until bandwidth clear up / we find a new assignee. ETA ~3-4 months from August 2025.
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - Was able to repro. Tried using copilot to edit, not useful yet. We'll wait for bandwidth to open up as this deserves more time.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.


# 2025-08-28

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Prasad [@PrasadG193](https://github.com/PrasadG193)

## Agenda

- Mark to help with documenting internal Veeam/Kasten stuff for transition.

## Community

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Current short-term focus: switch to bitnamilegacy https://github.com/kanisterio/kanister/issues/3582#issuecomment-3184809124
  - - Vlad picked up internal work, PRs already merged switching from "bitnamilegacy" repo.
  - Make sure e2e tests work after switching

- Mark's alternatives research:
  - Before we move CI/CD / Operator testing over we'd need to cleanup internal blueprints.
  - We want to be able to discover the resources of an operator.
  - Using a CRD to trigger a backup may not be sufficient as most operators do not work that way (do not capture all config/volumes etc) for export.
  - Leading towards a per operator functions set that Kanister will need to maintain for these operators.
  - This could extend to generic examples we supply and customers can customize.
  - Mark will add operators research in his transition doc.

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - CNCF did not want to use DocuSign / Wait for legal
  - Domain transfer [Mark] - in progress
  - Gaurav is aware, can help with the next move.

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - decommission the old slack [Mark] - in progress
  - Vaibhav's old Slack is in-active / he is the only admin.
  - Made the old one read-only / archive.
  - Slack has 90 day history enforcement for public orgs, so better if we cleanup some day.

- [Mark] in progress:
  - Blog on cloudpack for data on veeam.kasten.dev - done / handed this offf to Gaurav, pending publish.
  - Blog on enterpriseDB - in progress / pending comments

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil doing it instantaneously]
  - Daniil is going to be on leave, Prasad is taking over. (QA + Release)

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389 (design PR)
  - Implementation is prototyped in https://github.com/kanisterio/datamover (in-progress)

- Blueprints
  - Move examples to blueprints repo - https://github.com/kanisterio/kanister/issues/2212 - in progress
  - Varuni is updating E2E (post this we can clean the kanister repo)

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254 (blueprint refactor + E2E tests + running tests with new arch / not new test just env)
  - https://github.com/kanisterio/kanister/issues/2270
  - https://github.com/kanisterio/kanister/issues/3583

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Daniil] - take https://github.com/kanisterio/kanister/issues/3603
  - - Quick investigation reveals that this would require a large refactor. Not starting it until bandwidth clear up / we find a new assignee. ETA ~3-4 months from August 2025.
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
  - - Was able to repro. Tried using copilot to edit, not useful yet. We'll wait for bandwidth to open up as this deserves more time.
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - Shikhar will need to fix his access to snyk.
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that
      - Daniil pending filing a ticket. This is a warning, we do not use freetype, so low priority.

# 2025-08-14

## Recording
- https://veeam.zoom.us/rec/share/KIeoAfK4kXcqfqeEedFqB3i5HjlzPzst9p9FfH7IV8wnrOazd3tGfRMVYStvJAS4.5pwMFAeAdmBCBgXQ (Duration: 00:27:13)
- Passcode: &G^4UN4D

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Abhishek [@abhishekm2610](https://github.com/abhishekm2610)
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Sarvani [@sarvaniswapnapriya](https://github.com/sarvaniswapnapriya)

## Agenda

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Current short-term focus: switch to bitnamilegacy https://github.com/kanisterio/kanister/issues/3582#issuecomment-3184809124
  - Make sure e2e tests work after switching
  - [Mark] - try to find alternatives

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Domain transfer [Mark] - in progress

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - decomission the old slack [Mark] - in progress

- Refresh community meeting event (zoom meeting) [Mark, Daniil] DONE
  - Make sure community meeting link is updated [Mark]

- [Mark] in progress:
  - Blog on cloudpack for data on veeam.kasten.dev - in review
  - Blog on enterpriseDB - in progress

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - validate during release
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil]

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in https://github.com/kanisterio/datamover

- Blueprints
  - Move examples to blueprints repo - https://github.com/kanisterio/kanister/issues/2212 - in progress

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254
  - https://github.com/kanisterio/kanister/issues/2270
  - https://github.com/kanisterio/kanister/issues/3583

- denisdemo/kanister-to-k10 template CI in public
  - this might be a recent change, Prasad will ping the author to request cleanup

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Daniil] - take https://github.com/kanisterio/kanister/issues/3603
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - License scanning found `github.com/golang/freetype` with GPL license
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib. not an issue [Daniil] - create issue to address that


# 2025-07-31

## Recording

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Abhishek [@abhishekm2610](https://github.com/abhishekm2610)
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)

## Agenda

- Broadcom and bitnami - https://github.com/kanisterio/kanister/issues/3582
  - Make sure e2e tests work after switching
  - [Mark] - try to find alternatives

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Domain transfer, website analytics [Mark]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - decomission the old slack [Mark] - in progress

- Refresh community meeting event (zoom meeting) [Mark, Daniil] BLOCKED

- [Mark] in progress:
  - Blog on cloudpack for data on veeam.kasten.dev
  - Blog on enterpriseDB

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - validate during release
  - [Team] post release notes in mailing lists - see if we can automate that [Daniil]

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo [Daniil] - publish datamover prototype repo

- Blueprints
  - Move examples to blueprints repo - ON PAUSE, help needed https://github.com/kanisterio/kanister/issues/2212 [Daniil] - assign Varuni to the issue

- Roadmap items - up for grabs
  - https://github.com/kanisterio/kanister/issues/2254
  - https://github.com/kanisterio/kanister/issues/2270
  - https://github.com/kanisterio/kanister/issues/3583

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - [Daniil] - revert branch protection changes
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Daniil] - check https://github.com/kanisterio/kanister/issues/3580
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - License scanning found `github.com/golang/freetype` with GPL license [Daniil] - check where does dependency come from
    - Dependency comes from `gonum.org/v1/gonum` which is used in the `metrics` package, we don't use the `freetype` functions in any way. We might replace gonum with some other lib.

# 2025-07-17

## Recording

Link: https://veeam.zoom.us/rec/share/4ttCEBMLZI-R-4VQddE397zzvpCz3sOcQK8z_B-zVfl4Zw3R_9GrFRhyf9ieDR9o.AFzl6v4__3Sn9O9y
Passcode: 9YXZ^V$T


## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Abhishek [@abhishekm2610](https://github.com/abhishekm2610)
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)
- Shikhar [@Shrekster](https://github.com/Shrekster)

## Agenda

- Release notes improvements:
  - Documentation changes
  - Dependency version bumps
  - Separate helm and code changes
  - Reference merged PR/issue
  - Release notes validation (copilot?)

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Domain transfer, website analytics [Mark]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - decomission the old slack [Mark] - in progress

- Refresh community meeting event (zoom meeting) [Mark, Daniil]

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - [Daniil] - make sure github actions changes land
  - [Team] post release notes in mailing lists
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo [Daniil] - publish datamover prototype repo

- Blueprints
  - Move examples to blueprints repo - ON PAUSE, help needed https://github.com/kanisterio/kanister/issues/2212

- Roadmap items - up for grabs

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Daniil] - answer https://github.com/kanisterio/kanister/issues/3516
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - License scanning found `github.com/golang/freetype` with GPL license

# 2025-07-03

## Recording

[Video](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2F3KHGdMG0g9iLOaGKZlKRrlbW8Uj4O02LF-3L5-CeicmPJaDPLWX_5knKPPhEToEz.omGuDPxewdgnQbET&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7Cc10675d5a4fb4fb908ac08ddba51928c%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638871581727396069%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=7sgwKIP3jwIoomc8Fy8JDJaZl0zW2mepxGJ0GMGsG0Q%3D&reserved=0)
Passcode: PZ88t9*!


## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Mark [@mlavi](https://www.github.com/mlavi)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Abhishek [@abhishekm2610](https://github.com/abhishekm2610)

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Domain transfer, website analytics [Mark]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - decomission the old slack [Mark] - in progress

- Refresh community meeting event (zoom meeting) [Mark, Daniil]

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - GOING TO HAPPEN ON RELEASE
  - [Team] post release notes in mailing lists
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo [Daniil] - publish datamover prototype repo

- Blueprints
  - Move examples to blueprints repo - IN PROGRESS [Daniil] - create issue/discussion to discuss blueprints

- Radmap items
  - [Mark, Daniil] - look through the roadmap

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
  - [Alka] - https://github.com/kanisterio/kanister/issues/1550 in progress
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 - ignore for now
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Daniil] - https://github.com/kanisterio/kanister/issues/3516
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - [Daniil] - disable security scanning in Snyk and leave only license scanning (see if that could be done)
    - Not possible with current UI
- [Issues in Roadmap review]

# 2025-06-05

## Recording

[Link](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2FKlsY7C2VhDcXdRIzXNu_kfc5mVlV_4BXwrc4ADKNdvpxVlYbFRgDtUdkRK63xKoi.oUh5jXKZhWAnBX1t&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7C504ea50bbdf74f9285c208dda457cbcb%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638847419199676876%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=vrf5%2Fx8zoF5S1cihzTiCVaEBkxabucdIHpyvUt0nMtg%3D&reserved=0)
Passcode: 6Qtxpp&y

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Mark [@mlavi](https://www.github.com/mlavi)
- Alka [@alka-infracloud](https://github.com/alka-infracloud)
- Sindri [@andrason](https://github.com/andrason)
- Abhishek [@abhishekm2610](https://github.com/abhishekm2610)
- Carl [@carlbraganza](https://github.com/carlbraganza)
- Rohit [@Rohit-BM18](https://github.com/Rohit-BM18)

## Agenda

- https://lists.cncf.io/g/cncf-kanister-maintainers - TODO: post community meeting notes
- Maintainers
  - Update maintainers.md [Mark, Daniil]
  - Ensure people are in CNCF sevice desk and mailing list [Mark, Daniil]
- Next release
  - Blocker: https://github.com/kanisterio/kanister/pull/3496

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation
  - Slack migration
  - Domain transfer, website analytics [Mark]

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - Keep kanisterio slack for 90 days since March 18th (next community meeting)
  - Redirect conversations to CNCF kanister channel

- Refresh community meeting event (zoom meeting) [Mark, Daniil]

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - GOING TO HAPPEN ON RELEASE
  - [Team] post release notes in mailing lists
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo [Daniil] - publish datamover prototype repo

- Radmap items

- Blueprints
  - Move examples to blueprints repo - IN PROGRESS [Daniil] - create issue/discussion to discuss blueprints

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
  - [Alka] - look into https://github.com/kanisterio/kanister/issues/1550
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 - look into fuzzing [Shikhar]
  - https://github.com/kanisterio/kanister/security/code-scanning/169 - [Daniil] mark as will not fix
- [Bugs](https://github.com/kanisterio/kanister/issues)
  - [Rohit] - look into https://github.com/kanisterio/kanister/issues/3036
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - [Daniil] - disable security scanning in Snyk and leave only license scanning (see if that could be done)
    - Not possible with current UI
- [Issues in Roadmap review]


# 2025-04-24

## Recording

https://veeam.zoom.us/rec/share/9AmA06zZjU4ZQdIWDpxe4zhCxPLAv2FEH9zCvlCj0pNrIdzgfXEZJjfcv0CS9dmj.niv7erP9nN6E5hOY
Passcode: lL&KrP65

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Agenda

- Kanister (pre-)backups to persistent volumes
  - Publish example working with persistent volume as an intermediate storage volume [Michael Courcy, Daniil]
  - Publish example using multiple actions for backup to volume and export to object store

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - Keep kanisterio slack for 90 days since March 18th
  - Leave a deprecation note on April 18th [Mark]
  - Redirect conversations to CNCF kanister channel

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - IN PROGRESS
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo

## Triage and Review

- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - https://github.com/kanisterio/kanister/security/code-scanning/9 - look into fuzzing [Vivek]
- [Bugs](https://github.com/kanisterio/kanister/issues): 
  - https://github.com/kanisterio/kanister/pull/2972 - [Daniil] pick up that
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting https://app.snyk.io/org/kanister/reports/licenses
  - [Daniil] - disable security scanning in Snyk and leave only license scanning (see if that could be done)
- [Issues in Roadmap review]:
  - [Daniil] - move roadmap items to issues (if they don't have issues), mark them as "accepted"

# 2025-04-10

## Recording
[Video](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2FEpTpsQuBiG1bqFkAIejPItSZsXaJt-iRjRG2mt0vVk1oIiemdzbxJxQwuSR-FgQM.sbzBYWj2sdqbeUFQ&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7Ccb2acc7755f64ac6bd2e08dd784e5423%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638799000017814524%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=flx3CYy3Xtnbbv0iN4vY7GogqUSWspiSybTFIcb4JvI%3D&reserved=0)

Passcode: GzdU9RH^

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Agenda

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - Keep kanisterio slack for 90 days since March 18th
  - Leave a deprecation note on April 18th
  - Redirect conversations to CNCF kanister channel

- Kanister lightning talk on KubeCon [Mark] - DONE

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review). - IN PROGRESS
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389
  - Implementation is prototyped in private repo [Daniil] - share link

- Look into improving RBAC docs to mention worker pod (kubetask) RBAC settings [Vivek] (relates to https://github.com/kanisterio/kanister/issues/1550 https://github.com/kanisterio/kanister/issues/3421)

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): 
  - https://github.com/kanisterio/kanister/issues/3417 - [Daniil] - investigate
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting
  - [Daniil, Vivek] - look through snyk reported issues, mark as "will not fix" or make a fix for "critical"
- [Issues in Roadmap review]:
  - https://github.com/kanisterio/kanister/issues/2921 [Daniil] - check if we still need that in short-term
  - [Daniil] - move roadmap items to issues (if they don't have issues), mark them as "accepted"

# 2025-03-27

## Recording

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Shikhar [@Shrekster](https://github.com/Shrekster)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)

## Agenda

- Roadmap review (in progress)
  - [Mark, Daniil] review the roadmap - in progress
  - Catalog blueprints, review support for cloud DBs blueprints
    - Community supported blueprints repo - CREATED

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister slack migration to CNCF [Mark] - DONE
  - Keep kanisterio slack for 90 days since March 18th
  - Leave a deprecation note on April 18th
  - Redirect conversations to CNCF kanister channel

- Kanister lightning talk on KubeCon [Mark]

## Engineering

- Release should push a notice to CNCF Slack instance, X/Twitter.
  - [Daniil] notify on Slack when the release is created (added to GitHub actions in review).
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389

- Look into improving RBAC docs to mention worker pod (kubetask) RBAC settings [Vivek] (relates to https://github.com/kanisterio/kanister/issues/1550 https://github.com/kanisterio/kanister/issues/3421)

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): 
  - https://github.com/kanisterio/kanister/issues/3421 [Vivek] - comment and close?
  - https://github.com/kanisterio/kanister/issues/3417 - [Daniil] - investigate
  - https://github.com/kanisterio/kanister/issues/2639 - [Daniil] - create follow-up issue
  - [Daniil] - check the `triage` label job if it's working correctly
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting
  - [Daniil, Vivek] - look through snyk reported issues, mark as "will not fix" or make a fix for "critical"
- [Issues in Roadmap review]:
  - https://github.com/kanisterio/kanister/issues/2921 [Daniil] - check if we still need that in short-term
  - [Daniil] - move roadmap items to issues (if they don't have issues), mark them as "accepted"


# 2025-03-13

## Recording
https://veeam.zoom.us/rec/share/HGuJtltWujiQxSCcRSYziOXqYnTRDk-VdLKq3ce74CilCSiwUxQm_5Sph0SUgqyv.uegyF9dD83PEtyoN?startTime=1741881896000
Passcode: mx*gT1L2

## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)

## Agenda

- Roadmap review (in progress)
  - [Mark, Daniil] review the roadmap
  - Catalog blueprints, review support for cloud DBs blueprints
    - Community supported blueprints repo [Mark]
  - Session concept as a first-class concept in Kanister (e.g. kopia server, psql_backup_start), https://github.com/kanisterio/kanister/discussions/3404

## Community

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister.io talk accepted to SCaLEx22 (march 2025)

- Kanister slack migration to CNCF [Mark]

- Kanister lightning talk on KubeCon [Mark]

## Engineering

- [Vivek] add docs section about which images do you need in airgap environments https://github.com/kanisterio/kanister/pull/3405

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress: https://github.com/kanisterio/kanister/pull/3389

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting
  - [Daniil, Vivek] - look through snyk reported issues, mark as "will not fix" or make a fix for "critical"
- [Issues in Roadmap review]:
  - https://github.com/kanisterio/kanister/issues/2921 [Daniil] - check if we still need that in short-term
  - [Daniil] - move roadmap items to issues (if they don't have issues), mark them as "accepted"

# 2025-02-27

## Recording


## Attendees
- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Mark [@mlavi](https://www.github.com/mlavi)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)

## Agenda

- Roadmap review (in progress)
  - [Mark, Daniil] review the roadmap
  - Catalog blueprints, review support for cloud DBs blueprints
    - Community supported blueprints repo
  - Session concept as a first-class concept in Kanister (e.g. kopia server, psql_backup_start), [Daniil] - to create discussion

## Community

- Snyk integration [Pavan, Daniil]
  - No official badge integration

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister.io talk accepted to SCaLEx22 (march 2025)
  - [Daniil, Mark] - do a work session

- Kanister slack migration to CNCF [Mark]

## Engineering

- [Vivek] add docs section about which images do you need in airgap environments

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil] - mark example images as "will not fix"
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting
  - [Daniil, Vivek] - look through snyk reported issues, mark as "will not fix" or make a fix

# 2025-02-13

## Recording
[https://veeam.zoom.us/rec/share/n9N8jB4eCdVab6hhIg_wt54TVA-CL-WpBV1lhlKOrjnQ9sTqD-hUCjqn3f4eai8h.uylRxMB5lfO-9Jdl](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2Fn9N8jB4eCdVab6hhIg_wt54TVA-CL-WpBV1lhlKOrjnQ9sTqD-hUCjqn3f4eai8h.uylRxMB5lfO-9Jdl&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7C50bd8f77ef0f49b1dbec08dd4c53f094%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638750645579756960%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=wsxBsAODVJe7RhtU%2BsC9JIWYxHuclASpMH8e4ztEq%2FA%3D&reserved=0)
Passcode: *y4f7JB?


## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Agenda

- Roadmap review (in progress)

## Community

- Snyk integration [Pavan, Daniil]
  - [Pavan] add badge(s) to readme

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Kanister.io talk accepted to SCaLEx22 (march 2025)

- Kanister slack migration to CNCF [Mark]

## Engineering

- [Vivek] add docs section about which images do you need in airgap environments

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress [Daniil]: more generic datamover integration design

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil] - mark example images as "will not fix"
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] https://app.snyk.io/org/kanister/reporting


# 2025-01-30

## Recording
[https://veeam.zoom.us/rec/share/hTOw76tsDyQepuybwKesuC7ZuehZps5yjFMKnEaJ6q-Wl0pavvbJL5XRLjOY9ywp.DtV55aRo5WIhGMsQ](https://nam10.safelinks.protection.outlook.com/?url=https%3A%2F%2Fveeam.zoom.us%2Frec%2Fshare%2FhTOw76tsDyQepuybwKesuC7ZuehZps5yjFMKnEaJ6q-Wl0pavvbJL5XRLjOY9ywp.DtV55aRo5WIhGMsQ&data=05%7C02%7Cpavan.n.devaraj%40veeam.com%7C7f58d08980c948ec702208dd415cca22%7Cba07baab431b49edadd7cbc3542f5140%7C1%7C0%7C638738589035664880%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=zvNKtKdQ2PUCdhftvw8LVwHeJJC8Mf05qRFdG6iMvEo%3D&reserved=0)

Passcode: e?eX%2v&

## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)
- Mark [@mlavi](https://www.github.com/mlavi)

## Agenda

- Roadmap review (in progress)

## Community

- Working on timezones for community meeting [Mark] - no feedback
- Snyk integration [Pavan, Daniil]
  - [Pavan] add badge(s) to readme

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Update maintainers in source files to point to centralized maintainers files:
  - All done

- Kanister.io talk accepted to SCaLEx22 (march 2025)

- Kanister slack migration to CNCF [Mark]

## Engineering

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Datamover Server (replace kopia) in Kanister
  - In progress [Daniil]: more generic datamover integration design

- PG backup start/stop for postgres in blueprints https://github.com/kanisterio/kanister/pull/3340 - waiting for review

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] [Pavan] - add link to scanner


# 2025-01-16

## Recording


## Attendees

- Daniil [@hairyhum](https://www.github.com/hairyhum)
- Vivek [@viveksinghggits](https://www.github.com/viveksinghggits)

## Agenda

- Copyrights [daniil] take over https://github.com/kanisterio/kanister/pull/3315/files
- Roadmap review
- deprecating VolumeSnapshot functions PR [vivek] review https://github.com/kanisterio/kanister/pull/2929

## Community

- Working on timezones for community meeting [Mark]
- Snyk integration [Pavan, Daniil]
  - [Pavan] add badge(s) to readme

- Kanister CNCF Sandbox Project [Onboarding Tasks](https://github.com/orgs/kanisterio/projects/2/views/2)
  - Signed agreement with Veeam Legal team; CNCF in process of counter-signing. [Mark] - get confirmation

- Old helm chart versions lifecycle 
  - Old charts are removed from the main index
  - Archive exists, but will be deleted in the future (we will need to make an announcement about that)

- Tag kanister code with golang semver format
  - Not pursuing that
  - Some scanners still detect issue, but there is no clear way to fix that

- Update maintainers in source files to point to centralized maintainers files: [Vivek]
  - kanister.maintainers@veeam.com - distribution list
  - In Helm charts: there are emails in helm charts
  - All done

- Kanister.io talk accepted to SCaLEx22 (march 2025)

- Kanister slack migration to CNCF [Daniil, Mark]

## Engineering

- No progress: Release should push a notice to Kanister Slack instance, X/Twitter.
  - [Team] tweet about release when created: kanisterio account is out of reach, [Mark] we need to create a new one.
  - [Vivek] notify on Slack when the release is created (added to GitHub actions in review).
  - [Mark] check other OSS channels to ping (e.g. bluesky, mastodon, LinkedIn?).
    - FOSS mastodon: closed community.
    - Main mastodon: [Mark] to sign up.

- Kopia Server in Kanister
  - In progress [Daniil]: more generic datamover integration design

- PG backup start/stop for pgdump in blueprints [Daniil] - take a look in the blueprints rework

## Triage and Review
- [Security](https://github.com/kanisterio/kanister/issues?q=is%3Aissue+is%3Aopen+label%3Asecurity+)
- [Github Code Scanning Alerts](https://github.com/kanisterio/kanister/security/code-scanning)
  - Pinned dependencies [Daniil]
  - https://github.com/kanisterio/kanister/security/code-scanning/224 - [Daniil] ask Aaron to take a look
- [Bugs](https://github.com/kanisterio/kanister/issues): reviewed all triage
  - Pavan commented in https://github.com/kanisterio/kanister/issues/3036 to add more context on cause of high memory usage
- [Discussions](https://github.com/kanisterio/kanister/discussions)
- [Snyk scanning] [Pavan] - add link to scanner
