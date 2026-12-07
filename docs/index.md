# Sara M. Volk de Garcia, PhD: Documentation Portfolio

I'm a technical writer and PhD scientist. For the past four years, I've documented Gen3, an open-source platform for data commons, for the people who deploy it, build on it, and use it for research. These case studies show how I work:

- I **run what I document** whenever I can, and get SME review when I can't.
- I **check AI-assisted work** before it reaches readers.
- I treat **docs as code** that should stay in sync with the product.
- I **write for what readers** actually get stuck on.

## <p style="text-align: center;">[GitHub](https://github.com/smvgarcia) • [LinkedIn](https://www.linkedin.com/in/saravolkdegarcia)</p>

## Case studies

**[Frontend Framework local development guide and workshop](frontend-framework-workshop.md)**  
When the planned demo recordings fell through two weeks before an international workshop, I built the guide and slides from the code, audited the lead's script against the codebase with AI, and redesigned the format around short live demos.

**[Minimal local deployment of Gen3 with Helm](helm-deployment-guide.md)**  
I deployed Gen3 on my own machine from a one-page example and turned the working path into the guide the platform team built tutorial videos around.

**[Helm image-tag and YAML float audit](helm-image-tag-audit.md)**  
A Python CLI tool I specified and built with AI, which I used to produce a 48-file fix to Gen3's Helm charts, plus the agent skill I wrote to build tools like it.

**[Workspace onboarding: welcome pages and a welcome notebook](workspace-onboarding.md)**  
I turned a welcome page in one restricted workspace into a standard practice, then helped separate the example notebooks from the image so updates no longer need an image build.

**[Access control in Gen3](access-control-guide.md)**  
Gen3's first end-to-end guide to how access control works across its microservices, now a possible model for where Gen3's docs are headed.

**[Gen3 docs strategy and audit](docs-strategy-audit.md)**  
A proposed role for Gen3's docs site, and an AI-assisted audit of the site against it: 101 findings, with all 25 top-priority ones checked against the source.

**[Nextflow workflows and Direct Pay billing launch docs](nextflow-direct-pay.md)**  
User docs, internal runbooks, and customer communications for two launches in a FedRAMP Moderate environment, including documentation work that recognized product gaps before users hit them.  

---

## Docs ownership across five sites

I maintain documentation as code across five Gen3-based documentation sites: Gen3, the HEAL Data Platform, HEAL CEDAR forms, BRH, and VADC. Since 2022, I've merged **140+ documentation PRs** across them, plus **40+ GitOps configuration PRs** across QA, staging, preprod, and production environments.

The work includes accessibility fixes (alt text, ARIA labels), redirects so old links keep working after reorganizations, docs build fixes, and clearer, more inclusive wording.

**Featured page:** [Data file downloads](https://heal.github.io/platform-documentation/downloading_files/) on the HEAL Data Platform, which I overhauled in 2026. It helps readers choose between the Discovery page, workspaces, the Gen3-Client CLI, and the Python SDK, gives OS-specific CLI commands, and explains the most common error a user is likely to hit.

**A note on API reference:** at CTDS, API reference is generated automatically from each service's OpenAPI spec. My work covers the guides and CLI and SDK usage built on top of it.

## Working with users and contributors

I'm the main contributor from the User Services team in the community Slack channel, and one of the monitors of our help desks. Those conversations aren't public, but here are some public examples that show the same work:

- **An external user's bug report:** in [heal-platform-sdk #38](https://github.com/uc-cdis/heal-platform-sdk/issues/38), I acknowledged the report and later explained the design behind it, with a link to the standard it follows.
- **Community meetings:** I took [minutes](https://github.com/uc-cdis/gen3-community/tree/master/CSOC_Working_Group_items) for the monthly CSOC working group from December 2024 to October 2026, where Gen3 operators from several institutions shared updates and gave feedback on tools such as the `gen3-admin` portal.
- **Reviews:** my team discusses most PRs in Slack, so few of my reviews live on GitHub. However, [this comment on gen3-helm #698](https://github.com/uc-cdis/gen3-helm/pull/698) is a representative example.
