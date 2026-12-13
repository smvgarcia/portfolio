# Gen3 docs strategy and audit

---

*Docs strategy, AI-assisted audit • December 2026 • In progress*

---

## **Problem.** 

After Gen3's docs moved to a new deployment, much of [docs.gen3.org](docs.gen3.org) was still out-of-date or was missing topic coverage that had never been written, and the site had no clear role beyond repeating highlights from the repo docs. Repeating content is risky: the same information must be maintained in two places, and when something changes, one copy gets updated while the other inevitably is forgotten and goes stale.  

## **Audience.** 

The CTDS team that maintains Gen3's docs, and the operators and developers the docs serve.

## **What I did.** 

I defined what the site should be for: an organizing layer that explains how Gen3 works to meet a specific need. Each page should do one or more of these:   

* explain how the services work together to accomplish a goal, such as search or downloads  
* configure it at a basic level  
* flag the gotchas and prerequisites  
* link to the repo docs for depth.

Operators are the primary audience, then developers, then users. I set the priorities for technical progression: first, get operators to a working basic commons, then feature configuration in the commons, then a basic mesh. 

## **AI use.** 

I had Claude audit the site against that model, using my access control guide as the standard for a good capability page. It checked the docs against the Helm charts, the service repos, and production GitOps configurations. Every finding quotes the exact text it's based on, with a permalink, and is scored by path stage, audience, severity, effort, and how likely the content is to change soon. Because major processes such as data ingestion are about to change, I also asked Claude to recommend a structure that limits rewrites when they do.

## **Status.** 

The audit produced 101 findings, 25 of them top priority, nearly all on the basic commons path. I checked all 25 against the source, and they're accurate. The strategy and audit are still a proposal: I haven't yet reviewed them with my team or acted on them. One top-priority finding was a YAML error in my own Helm deployment guide, which will soon be fixed in [PR #163](https://github.com/uc-cdis/docs-gen3/pull/163) (Dec 2026)  
