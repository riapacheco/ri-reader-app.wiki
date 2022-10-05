# A Documentation Space
Welcome to the `RiReader` app Wiki! Since I was a product manager for quite a while before _finally_ switching to software development recently, I'm pretty much utilizing this wiki as a product documentation space. Not that I want to jump back to product or anything... it's just that we have it for a reason... to make app planning/development easier and to ensure that what's produced consistently focuses on the user. To view any of these pages, use the sidebar to the right of this screen. Below are a few summaries.

## Product Marketing
The product marketing page is a quick summary of the value that the application provides expanded into multiple use-cases. It follows the typical <strong>Enterprise Data Sheet formula</strong><sup>1</sup> (which has never led anyone wrong) of: 
> <sup>1</sup><strong>Enterprise Foundational Product Marketing Formula</strong> <br>`{{ boilerplate statement }}` <br>+ `{{ 3 value propositions }}` <br>+ `{{ feature-to-benefit list }}`

[Find it here](https://github.com/riapacheco/ri-reader-app/wiki/Product-Marketing)

## User Stories
The purpose of a user story is to enable development discussions (on an intuitive level) but contain them so that they don't pull at a developer's cognitive load. User story syntax is as follows: 
> <sup>2</sup><strong>User Story Syntax</strong> <br>As a <code>{{ user role }}</code>, <br>I want <code>{{ user objective, task, or experience }}</code>, <br>so that <code>{{ user outcome }}</code>

[Find it here](https://github.com/riapacheco/ri-reader-app/wiki/Dev-Cycle-Docs)

## UX UI Design
I tried to skip this step, since this is the first time I'm approaching an application as a developer and I like to think that I'm an intuitive artist when it comes to my code. However, the truth is **I was a fool for thinking I could**. This page is where you'll find mockups (AdobeXD) as well as a breakdown of each view from the user's perspective using <strong>Scott Belsky's super effective UX Discovery formula</strong><sup>3</sup> of: 
> <sup>3</sup><strong>UX Discovery Formula</strong> <br><code>{{ why am I here? }}</code> <br>+ <code>{{ what can I do here? }}</code> <br>+ <code>{{ what's next? }}</code>. 

[Find it here](https://github.com/riapacheco/ri-reader-app/wiki/UX---UI-Design)


## Data Modelling
Though in an ideal world I could have skipped this part... we're not living in an ideal world. So, this page contains how the data in the app will be structured and how different entities relate to each other; as well as how data will be instantiated and manipulated after it's called into the client. It's broken down as follows:
* Entity Relationship Diagram [ERD]
* Interfaces [straight data types]
* Instantiated Interfaces [extended interfaces]
* Models, Aggregators, and Instantiators [models, services, and that sort of thing]

[Find it here](https://github.com/riapacheco/ri-reader-app/wiki/Data-Modelling)

## PRD (Product Requirements Documents)
I _really_ thought I could have bypassed this. However, **who would want to bypass a single source of truth that compiles all planning and tools into a single interface?** _sigh_. There's a PRD for each epic (so ~4 in total). These are for the following `view-models`:
1. [Collections](https://github.com/riapacheco/ri-reader-app/wiki/PRD-1-of-4:-Collections-View-Model)
2. [Insights](https://github.com/riapacheco/ri-reader-app/wiki/PRD-2-of-4:-Insights-View-Model)
3. [Capture](https://github.com/riapacheco/ri-reader-app/wiki/PRD-3-of-4:-Capture-View-Model)
4. [Account](https://github.com/riapacheco/ri-reader-app/wiki/PRD-4-of-4:-Account-Profile-MGMT)

<br><br><br>