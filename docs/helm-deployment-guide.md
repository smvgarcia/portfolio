# Minimal local deployment of Gen3 with Helm

---

*Operator quickstart • Fall 2024 • [Live page](https://docs.gen3.org/gen3-resources/operator-guide/helm/helm-deploy-example/) • [Original PR](https://github.com/uc-cdis/gen3.org/pull/276)*

---

## **Problem.** 

When Gen3 moved from its older cloud-automation tooling to Helm charts, the new Helm docs created by our Platform Engineering team gave engineers a strong foundation, but there wasn't yet a simple path for someone deploying Gen3 for the first time. That path mattered because of Helm's biggest advantage: cloud-automation made you choose every value yourself, but Gen3's Helm charts come with sensible defaults. So, a minimal configuration should be enough to reach a working deployment -- but no one had demonstrated that yet.

## **Audience.** 

Operators new to Gen3 and/or Helm.

## **What I did.** 

I started from a one-page example deployment written by PE, with the core commands for a local Kind cluster. Then I deployed Gen3 on my own computer by following it, with engineers available on a Zoom call when I had questions. I noted every step where I needed more information, took screenshots throughout, and turned the working path into a guide. It covers:

- two paths throughout: deploying to localhost without SSL, or to a host domain with SSL
- a local Kubernetes cluster in Docker, using Kind, with prerequisites
- an ingress controller and a TLS certificate obtained through a DNS challenge, including how to confirm the DNS record is live
- a minimal `values.yaml` with only a hostname and the certificate, showcasing how the chart's defaults handle the rest
- deploying with Helm and monitoring with K9s, including fixing pods stuck in Pending
- customizing the deployment afterward, such as mock authentication for development

## **Verification.** 

Every step in the guide is one I ran myself (except steps I didn't have access to run, such as deploying the DNS TXT record).

## **Outcome.** 

The platform engineering team made tutorial videos to accompany the guide: a [walkthrough of the Kind deployment](https://www.youtube.com/watch?v=CFxdmFt-nIw), a [Minikube version](https://www.youtube.com/watch?v=nDL1DrtJqBk), and a [deeper look at configuring the deployment](https://www.youtube.com/watch?v=MnBxqE9gm6I), covering certificates, permissions, test data, persistence, workspaces, and the Exploration page. When all of CTDS's project teams later moved from cloud-automation to Helm, my guide replaced the guide the platform team had developed for our Gen3 team. Because I'd worked through the deployment myself, I could also help developers who were learning Helm.
