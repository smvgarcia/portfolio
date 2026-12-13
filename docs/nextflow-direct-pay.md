# Nextflow workflows and Direct Pay billing launch docs

---

*User docs, internal runbooks, and customer communications for two launches • FedRAMP Moderate environment • 2023–2024 • [Nextflow user guide](https://uc-cdis.github.io/BRH-documentation/nextflow-getting-started/) • [Workspace accounts and Direct Pay](https://uc-cdis.github.io/BRH-documentation/13-workspace_accounts/)*

---

## Nextflow workflows  

I wrote the original user and internal engineering documentation for configuring and running Nextflow workflows. The six-page user guide takes researchers from workspace access through building a Docker image on Gen3's FedRAMP security-compliant base images, requesting credentials, uploading the image, and running tutorial workflows. I tested each step myself and helped the team troubleshoot the feature. I ran triage for beta testers and turned their feedback into doc updates before and after launch.

Because researchers could run their own containers, every image had to pass a security scan before use. I ran that vetting process and wrote the internal runbooks for it: verifying each user, issuing short-lived credentials to upload to a staging registry for scanning, and sending users either the approved image's location or the vulnerability report, using standard message templates. I also mapped which team owned each step, from onboarding through cost tracking.

Throughout, I pushed to balance usability with security and compliance. I asked how long approved images should persist, weighing the 30-day deadline for fixing high and medium vulnerabilities against how burdensome it was to get an image approved. I also pushed for upload credentials that lasted long enough for users to see the notification, act on it, and finish uploading large images, and got their lifetime extended from about 3 hours to 12.

The Nextflow feature is now being phased out. It became the foundation for Gen3's newer workflow service, built on Funnel and the GA4GH Task Execution Service (TES) standard.

---

## Direct Pay billing

Direct Pay let researchers fund workspaces with a credit card, through a flow that crossed two organizations: CTDS ran the platform, and the Open Commons Consortium (OCC) handled billing. I wrote the user documentation for it, and an internal map of the full flow, from the account request through billing, usage tracking, and shutdown, including where each step crossed between organizations and systems.  

Around the April 2023 launch, I tested the full flow end to end, across the BRH platform, the Workspace Account Manager, and OCC's Payment Portal. I logged about 30 issues in a shared review doc, each assigned to the organization responsible. They ranged from text confirming charges that was easy to miss, to inconsistent terms like "terminate" and "shut down" that would lead to user confusion, to an admin table whose layout made support mistakes more likely. The review produced 11 tickets, and several of the fixes were included in the launch. I also worked out that usage data could lag actual spending by up to about 32 hours.  

I wrote the customer communications templates. These are a six-email sequence the two organizations send to each other and to the user as an account moves from activation to the 90% soft limit and the 100% hard limit. My templates noted who sends each message and who should copied when it's sent. The messages explain plainly what happens to a user's workspace and data at each stage, and what the recipient can/should do about it. Those templates are still being used for Direct Pay emails 2 years later.  

Direct Pay is now being expanded to the HEAL Data Platform.  
