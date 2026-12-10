# Helm image-tag and YAML float audit

---

*Python CLI tool, CLI reference, agent skill • 2026 • [Repo](https://github.com/smvgarcia/gen3-helm-tools) • [PR #767](https://github.com/uc-cdis/gen3-helm/pull/767)*

---

## **Problem.** 

A colleague found that the default image tag for ssjdispatcher was still `2022.08`, fixed it in [PR #761](https://github.com/uc-cdis/gen3-helm/pull/761), and flagged it to the repo's owners. That raised a question: was the same drift in Gen3's other Helm sub-charts? Default tags drift for predictable reasons. Emergency fixes tend to stay in place after the emergency, and new services often start on development tags. But checking each tag by hand would have been slow and error-prone.

There is a second risk in the `values.yaml`: when Helm parses it, an unquoted version number becomes a float, so `2026.10` becomes `2026.1`

## **Audience.** 

The CTDS team, and Gen3 community members who audit their own Helm charts.

## **What I did.** 

I knew the structure of the `values.yaml` files well enough to know the tags could be pulled out programmatically, but not how to write that code quickly, so I used Claude to work out an approach. In about two hours of interactive building, an early version of the tool pulled out every default tag. It also showed that many tags aren't dates. The metadata-service tag, for example, gave no sign that its image was three years old ([PR #763](https://github.com/uc-cdis/gen3-helm/pull/763)). To learn each image's real age, the tool would have to look it up.

From there, I wrote the functional specs for a Python CLI audit suite and built it with Claude. It scans every service chart's `values.yaml`, flags unquoted tags that Helm could misread, and checks each image's registry, such as Quay, for when its default tag was last pushed. The README also serves as the CLI reference doc, covering options and exit codes. Because a report only helps if people see it, I also had Claude add options to run the audit weekly, through cron or a Kubernetes CronJob, and post the results to Slack. The message logic is covered by the test suite, but the scheduling and Slack posting haven't been tested live yet.  

The team expected the tags to stay fixed once they were moved to main/master and were reluctant to add to the burden of code maintenance, so the tool wasn't merged into `gen3-helm`. Because emergency fixes and new services tend to reintroduce non-standard tags, I moved it to a standalone repo for use in future audits by CTDS and the wider Gen3 community. Outside `gen3-helm`, the tool no longer falls under the Gen3 team's security review, so I had Claude review and harden it: download size limits to guard against resource exhaustion, a lock file that pins exact package versions and verifies each download for the scheduled report, Dependabot, CI, and a `SECURITY.md` that explains how to report problems privately. (However, the tool has not had an independent security review.)  

I plan to extend the same approach to other Gen3 Helm chart audits, such as reports on which services a chart deploys and at what versions.

## **AI use and verification.** 

Claude wrote the code and its test suite to my functional specs, and drafted the documentation, which I reviewed and edited as needed. I validated the tool's output against the live Gen3 Helm charts and used it to produce a 48-file fix to `gen3-helm` (PR #767). SME review confirmed each main/master image was ready to use now before merging. For one service, ohdsi-webapi, main was behind its working branch, so we deferred that update until the branch is merged into main.

## **Outcome.** 

PR #767 was merged on December 2, 2026, and will be included in the next Gen3 release. Together with a few earlier commits for the same findings, the fixes corrected tags for 9 services, added explicit `master` tags for 12 more, fixed the cedar image repository name ([PR #765](https://github.com/uc-cdis/gen3-helm/pull/765)), and quoted tags in 4 more charts so they can't be misread if they change to a version number.

## **How I build tools like this.** 

I turned how I work into agent skills, published in my [agent-skills repo](). They share conventions documented in its [CONTRIBUTING.md](), adapted from three sources:  

* The open [Agent Skills format](https://agentskills.io/specification): the folder structure and frontmatter fields  
* Render's article [Your docs are now an API](https://render.com/articles/your-docs-are-now-an-api-writing-for-coding-agents-not-just-humans#agent-skills-files-task-level-contracts) and Render's [skills repo](https://github.com/render-oss/skills): each skill is a task-level contract, one task per skill, with its parameters, ordering, verification, and failure recovery in one self-contained file, plus the section names and trigger terms  
* Anthropic's [`skill-creator`](https://github.com/anthropics/skills/tree/main/skills/skill-creator): the formats for behavior and trigger tests

I added my own conventions on top: a Parameters table with a source and a fallback for every input, a Do / Check / If it fails structure for every step, rules for describing the AI's role honestly, and plain language for maintainers who aren't developers. Each skill includes behavior tests and trigger tests, including near-miss requests that share a skill's keywords but shouldn't load it.  

* [`efficient-tool-builder`](https://github.com/smvgarcia/agent-skills/tree/main/efficient-tool-builder) is the workflow I used to build this tool. It keeps AI-assisted building fast and inexpensive: it settles requirements in one round, builds every feature before any review, and sets the depth of verification up front, from a lint and one run against real data up to reinjecting known bugs to prove the tests catch them.  
* [`ai-tool-security-review`](https://github.com/smvgarcia/agent-skills/tree/main/ai-tool-security-review) came out of hardening this tool after I moved it to a standalone repo. It reviews the security of a small AI-built tool for a maintainer who isn't a developer, and helps describe the AI's role and the security work honestly.  
* [`skill-authoring-workflow`](https://github.com/smvgarcia/agent-skills/tree/main/skill-authoring-workflow) guides an author through creating or updating a skill, the way the skills in this repo were made.  


I wrote the workflow I used as an agent skill, [`efficient-tool-builder`](https://github.com/smvgarcia/agent-skills/tree/main/efficient-tool-builder), to keep AI-assisted building fast and inexpensive. It settles requirements in one round, builds every feature before any review, and sets the depth of verification up front, from a lint and one run against real data up to reinjecting known bugs to prove the tests catch them. 
