# Workspace onboarding: welcome pages and a welcome notebook

---

*In-product onboarding, container images, GitOps • 2024–2026 • [Welcome notebook](https://github.com/uc-cdis/containers/blob/master/HEAL-notebooks/generic_rkernel/heal-welcome.ipynb) • [Example notebooks repo](https://github.com/uc-cdis/heal-notebooks)*

---

### **Audience.** 

Researchers using Gen3 workspaces for the first time, and the teams who maintain workspace images and example notebooks.

## Phase 1: From one restricted image to a standard practice (2024–2025)

### **Problem.** 

New users in Gen3's most widely-used workspaces were confused about what persists between sessions, where downloaded data goes, and where to get help. The documentation covered all of this, but users rarely look for documentation that lives somewhere else. We needed to put the key information in front of them inside the workspace.

### **What I did.** 

A teammate had built a welcome page for the Nextflow workspace image that opened as soon as the workspace launched, so it was the first thing users saw. But, the Nextflow workspace was restricted to a small group of users, so few people knew the feature existed. While editing that page, I learned how it worked and saw that it could address the same confusion in far more widely-used workspaces. I brought the idea to workspace teams and project managers, collaborated on the welcome page content, and added welcome pages to the BRH generic and tutorial images. I also wrote internal guidance so other teams could add their own.

## Phase 2: Separating the example notebooks from the image (2026)

### **Problem.** 

The HEAL example analysis notebooks were built into the workspace image. Every update, even a typo fix, meant a reviewed PR to `containers`, babysitting CI and an image build, and a second reviewed PR in `gen3-gitops` to update the image tag. Because updates were slow, the notebooks were updated less often than they should have been.

### **What I did.** 

A teammate designed the approach: use the welcome page to open a Jupyter notebook that pulls the latest example notebooks from a separate repo. I was given an early draft whose code didn't work yet. I got the code working, added a backup step to preserve any previously-cloned notebooks a user had changed, and co-wrote the notebook's content. Now, the notebook opens when a user launches a workspace. With **Run All Cells** and one button click, it pulls the example notebooks, and it reinforces the persistent-drive guidance from Phase 1. I rebuilt the workspace image and rolled it out from QA through preprod to production using GitOps.

### **Verification.** 

I tested each revision in a live workspace during development, then confirmed the notebook worked in each environment (QA, preprod, and production) after each rollout.

### **Outcome.** 

A notebook update now takes one PR in a docs-like repo, with no image build or rollout, and adding new notebooks is just as easy. The welcome notebook also became a model: a teammate has since added welcome notebooks to the HEAL and BRH workspace software library images, and the HEAL example reuses my notebook's design, including the backup step.  
