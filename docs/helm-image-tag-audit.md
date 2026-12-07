# Helm image-tag and YAML float audit

---

*Python CLI tool, CLI reference, agent skill • 2026 • [Repo](https://github.com/smvgarcia/gen3-helm-tools) • [PR #767](https://github.com/uc-cdis/gen3-helm/pull/767)*

---

## **Problem.** 

Default image tags in Gen3's Helm sub-charts drift away from main/master. Emergency fixes tend to stay in place after the emergency, and new services often start on development tags. There is a second risk in the `values.yaml`: when Helm parses it, an unquoted version number becomes a float, so `2026.10` becomes `2026.1`.

## **Audience.** 

The CTDS team, and Gen3 community members who audit their own Helm charts.

## **What I did.** 

I wrote the functional specs for a Python CLI audit suite and built it with Claude. It scans every service chart's `values.yaml`, flags unquoted tags that Helm could misread, and checks each image's registry, such as Quay, for when its default tag was last pushed. The README also serves as the CLI reference doc, covering options and exit codes. Because a report only helps if people see it, I also had Claude add options to run the audit weekly, through cron or a Kubernetes CronJob, and post the results to Slack. The message logic is covered by the test suite, but the scheduling and Slack posting haven't been tested live yet.  

The team expected the tags to stay fixed once they were moved to main/master and were reluctant to add to the burden of code maintenance, so the tool wasn't merged into `gen3-helm`. Because emergency fixes and new services tend to reintroduce non-standard tags, I moved it to a standalone repo for use in future audits by CTDS and the wider Gen3 community. Outside `gen3-helm`, the tool no longer falls under the Gen3 team's security review, so I had Claude review and harden it: download size limits to guard against resource exhaustion, a lock file that pins exact package versions and verifies each download for the scheduled report, Dependabot, CI, and a `SECURITY.md` that explains how to report problems privately. (However, the tool has not had an independent security review.)  

I plan to extend the same approach to other Gen3 Helm chart audits, such as reports on which services a chart deploys and at what versions.

## **AI use and verification.** 

Claude wrote the code and its test suite to my functional specs, and drafted the documentation, which I reviewed and edited as needed. I validated the tool's output against the live Gen3 Helm charts and used it to produce a 48-file fix to `gen3-helm` (PR #767). SME review confirmed each main/master image was ready to use now before merging. For one service, ohdsi-webapi, main was behind its working branch, so we deferred that update until the branch is merged into main.

## **Outcome.** 

PR #767 was merged on December 2, 2026, and will be included in the next Gen3 release. Together with a few earlier commits for the same findings, the fixes corrected tags for 9 services, added explicit `master` tags for 12 more, fixed the cedar image repository name ([PR #765](https://github.com/uc-cdis/gen3-helm/pull/765)), and quoted tags in 4 more charts so they can't be misread if they change to a version number.

## **How I build tools like this.** 

I wrote the workflow I used as an agent skill, [`efficient-tool-builder`](https://github.com/smvgarcia/agent-skills/tree/main/efficient-tool-builder), to keep AI-assisted building fast and inexpensive. It settles requirements in one round, builds every feature before any review, and sets the depth of verification up front, from a lint and one run against real data up to reinjecting known bugs to prove the tests catch them. 
