# Frontend Framework local development guide and workshop

---

*Developer guide, workshop deck, demo configurations, live webinar • November 2026 • [Local dev guide (PDF)](https://gen3.org/community/events/FEF%20-%20local%20development.pdf) • [Workshop slides (PDF)](https://gen3.org/community/events/Gen3%20Forum%20November%202026%20-%20Frontend%20Framework%20Workshop.pdf) • [Workshop recording](https://www.youtube.com/watch?v=tJ2ERHbzw5U)*

---

## **Problem.** 

The November 4, 2026 Gen3 Community Forum was a 90-minute workshop on configuring Gen3's Next.js Frontend Framework for an international audience. I was on the planning team, and also responsible for the attendee documentation: a local development guide and a guide to configuring the Frontend Framework. The Frontend Framework tech lead was responsible for the technical content. For an audience new to the framework, I planned to use scripted, prerecorded demos: they would give attendees a steady pace, and I would write the configuration documentation from them. Two weeks before the forum, the recordings and script arrived as a working first pass. They were useful for understanding the features, but not ready to show an audience, and the lead had little time left for revisions or even questions. The demos would have to be live, and the configuration material and slides now had to come from the code.

## **Audience.**  

Developers and operators in the Gen3 community (including our internal devs learning the new frontend) who configure the Frontend Framework for their own commons.

## **What I did.**  

I wrote the local development guide first, before the forum crunch. I started from a short Slack message with six setup steps for running the Frontend Framework against the BRH backend. I worked through them on my own machine, fixing each step until the deployment ran, with another Frontend Framework developer answering my questions along the way. I then rewrote the guide around the Canine Data Commons as the example backend. It covers the problems developers actually hit:

- Turbopack's limits: the Query page loads but doesn't work, and page protection fails silently unless you also run `build:middlewarePaths`
- the four kinds of config change that don't hot-reload with Turbopack, and the command each one needs
- why normal login fails on localhost (Fence won't redirect back to it), and how to log in with an API key instead
- the boundary between config changes, which deploy through GitOps on the standard image, and code changes, which need a fork and your own image

For the configuration topics, I treated the lead's script as a draft and checked it, section by section, against the code in `gen3-frontend` and `commons-frontend-app`. For each discrepancy, I recorded what the code actually does and the fix. For example, the draft had the color build backwards: `colors.json` is the input, and `themeColors.json` is generated from it.

I designed the workshop so the clarity came from the slides, not the live demo. For each configuration topic (navigation, theme, footer, landing and login pages, page protection, and deploying with Helm), I first presented where to configure it and the gotchas that matter most, with annotated screenshots showing which config keys control which parts of the page. Then the lead ran a short live demo of just that topic. I gave him the configuration files ahead of time, which I'd tested locally, and a short list of points to hit for each demo, including pausing to show the page before and after each change. Short, focused demos kept every segment on track, and attendees got the same configuration files to work from afterward.

## **Scoping.** 

The workshop was initially planned to cover more Frontend Framework topics, including app integration and migrating from data-portal to the Frontend Framework. I spent a week working out those features from outdated docs, Slack history, and example configurations. A week before the forum, I saw two problems. That much content wouldn't fit in 90 minutes at a pace the audience could follow, and both the migration and the app-integration guides needed developer time we didn't have. My first proposal, postponing the workshop, was discussed and declined. I then proposed cutting app integration and migration, and framing the workshop as the first in a series. App integration and data-portal migration are both now listed as future workshop topics. That left me a week to finish the guide, slides, and configurations.

## **AI use and verification.** 

The local development guide came from my own testing, with help from a Frontend Framework developer. For the configuration topics, I used Claude to analyze the Frontend Framework repos. It helped me structure the documentation, find the gotchas, and audit the lead's script against the codebase. I wrote the guide and slides myself and tested every demo configuration locally. The lead reviewed all of it for accuracy before the forum.

<figure markdown="span">
  ![Table titled Theme Configuration with two columns, Draft and What the code shows / fix. Six rows: the draft says to edit the generated colors.json, but colors.json is the input and themeColors.json is generated; the draft gives the wrong path for themeFonts.json; the draft mixes two font-import syntaxes, but the app imports fonts in src/pages/_app.tsx; the draft says to install Montserrat, which is already installed; the draft shows only string values for themeFonts, but arrays are also accepted; the /admin/Colors preview is accurate.](img/example_AI_for_accuracy.png){ width="400" }
  <figcaption>Excerpt from my internal working document. Each row pairs a claim in the lead's draft script with what the code shows, and the fix.</figcaption>
</figure>

## **Outcome.** 

The live demos ran smoothly, and the guide, slides, and recording are public for developers who missed the forum.  
