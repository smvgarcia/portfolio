# Access control in Gen3

---

*Conceptual guide • 2026 • [Guide](https://docs.gen3.org/blog/2026/05/04/access-control-in-gen3/)*

---

## **Problem.** 

Gen3's access control spans several microservices and is configured through YAML and JSON. There was no end-to-end explanation of how those pieces fit together, so the user support team fielded the same questions again and again, reconstructing the connections between services for each answer.  

## **Audience.** 

Gen3 platform users (data stewards and platform operators) who configure access to data and platform features, and Gen3 team members who are less familiar with how the services connect.

## **What I did.** 

I wrote Gen3's first end-to-end access control guide. It traces how permissions and data-access rules work across the core microservices and translates the configuration patterns into setup instructions. I'd researched access control several times before, to update a `user.yaml` or to answer a support question, and I built on that. I also read the relevant repo docs, searched Slack for explanations from SMEs, and asked the SMEs whatever I couldn't find. When the draft was done, I asked SMEs to review it for accuracy, and their reviews caught a few minor minor errors, which are being corrected.

## **Keeping it accurate.** 

Two follow-up PRs improved the reference material the guide depends on:

- [metadata-service #166](https://github.com/uc-cdis/metadata-service/pull/166) (July 2026) added the `user.yaml` resources, roles, and policies needed to manage the metadata service to the service's README.
- [Fence #1387](https://github.com/uc-cdis/fence/pull/1387) (October 2026) fixed the example `user.yaml`, where the `indexd_admin` policy still pointed to a deprecated resource. I found the correct resource in indexd's authorization code and linked it in the PR so reviewers could check my reasoning. The fix appears in the Fence 14.0.0 release notes.

## **Outcome.** 

The guide saves the user support team real time. For basic access questions, we now share the link. For more complex ones, it gives us a head start on the research.

It has also become the model for where Gen3 docs are headed: a single resource that explains how the services work together for a specific goal, covers the basic configuration, the gotchas, and the prerequisites, and points to the service repos for depth (see the [docs strategy](docs-strategy-audit.md)).  
