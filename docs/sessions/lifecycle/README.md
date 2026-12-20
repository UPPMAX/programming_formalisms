---
tags:
  - SDLC
  - software development
  - lifecycle
  - life cycle
---

# Software development lifecycle

!!! info "Learning outcomes"

    Learners ...

    - understand what a software development phase is
    - understand what a software development lifecycle is
    - can name the two main categories of software development lifecycle models
    - understand which software development phases the course uses
    - understand which software development lifecycle models the course uses
    - understand why the course uses Agile
    - understand why the course needs you to be social

??? question "For teachers"

    Prior:

    - What is meant by 'Software development phase?'
    - Could you name some phases in software development?
    - What is meant by 'Software development lifecycle?'
    - Could you name some models of software development lifecycles?
    - Does a programmer need social skills?
    
## What is a software development lifecycle?

A way to develop software.

## Why is it important?

Using the wrong software development lifecycle will
cost you more time and money `[Aniley et al., 2024]`.

## Software development phases

Software develops in phases.
As there are multiple lists of these phases,
here is a list from
[Wikipedia](https://en.wikipedia.org/wiki/Systems_development_life_cycle#Phases),
with my description of each phase:

Phase                |Description
---------------------|-----------------------------------------------
Conceptualization    |Getting an idea
Requirements analysis|Develop an understanding of what is needed
Design               |Create the architecture on how to realize this
Construction         |Write the code
Acceptance           |Make sure it is good enough
Deployment           |Release the finished software
Maintenance          |Keep the software running
Decommission         |Archive or delete the software

## Software development lifecycles

The software development lifecycle is the way how you
transitions between phases.
There are many software development lifecycles.
Yas and colleagues collected the most important ones
and described the advantages and disadvantages of each
cycle `[Yas et al., 2023]`.
Here I follow their primary grouping of development lifecycles,
following either a traditional or an Agile model `[Yas et al., 2023]`:

Model    |Description                                             |Example            |Overview
---------|--------------------------------------------------------|-------------------|-------------------
Tradition|Go through each phase once, do not go back              |Waterfall          |![Yas et al., 2023, figure 3](yas_2023_figure_3.png)
Agile    |Cycle through each of the phases often, in small changes|eXtreme Programming|![Yas et al., 2023, figure 8, enhanced by https://imgenhancer.app](yas_2023_figure_8_enhanced.png)

Note that a software development lifecycle does not need to be a cycle :-)

The same grouping is used by Leau and colleagues ,
where they gives a comparison of traditional
versus agile software development `[Leau et al., 2012]` (Table 1):

<!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

Parameter                            |Agile                                          |Traditional
-------------------------------------|-----------------------------------------------|-----------------------------------------------------------------------
User requirement                     |Iterative acquisition                          |Detailed user requirements are well-defined before coding/implementation
Rework cost                          |Low                                            |High
Development direction                |Readily changeable                             |Fixed
Testing                              |On every iteration                             |After coding phase completed
Customer involvement                 |High                                           |Low
Extra quality required for developers|Interpersonal skills & basic business knowledge|Nothing in particular
Suitable Project scale               |Low to medium-scaled                           |Large-scaled

<!-- markdownlint-enable MD013 -->

## Why we follow the Agile software development model

The literature states:

- In follow-the-sun development, of all the best practices,
  Agile is the one most often recommended `[Kroll et al., 2013]`
- Use Agile `[Aniley et al., 2024]` (although the paper does not describe
  where this recommendation is based on)
- You should implement continuous delivery `[Forsgren et al., 2018]`
- You should use Agile, as software development cycles are 25% shorter
  and project success rates increase by 18%  `[Pastrana et al., 2025]`
- Use Continuous Integration `[Serban et al., 2020]`
- Use Continuous Integration `[Visser et al., 2016]`
- In scientific computing, make incremental changes `[Wilson et al., 2014]`
- In scientific computing, keep changes small `[Wilson et al., 2017]`
- Use Agile for small-medium project development,
  use traditional models for large-scale project

In this course, we mostly follow the Agile model.

## Exercises

## Exercise 1: which phases does the course use?

The course website clearly shows how we preferred to group
the different software development phases. What are these?

???- question "Answer"

    You can see these at the top menu:

    ![Software development phases, as used in this course](course_page_phases.png)

    The phases are:

    - Conceptualization
    - Planning
    - Design
    - Development
    - Deployment

It seems that the 'Testing' phase is missing.
Does this course ignore testing?
Tip: check the table of content of the 'Development' menu item.

???- question "Answer"

    No.

    The 'Development' menu item shows some items with the word 'testing'
    in it.

    This indicates that this course bundles
    development and testing into one phase.

## Exercise 2: software development lifecycle does not need to be cycle?

In the text it is mentioned:

> A software development lifecycle does not need to be a cycle :-)

What is meant by this?

???- question "Answer"

    It highlights that the traditional model is not a cycle at all.

## Exercise 3: which lifecycle does the course use?

The course logo gives a hint at our software development life cycle.

What is it?

???- question "Answer"

    The course logo contains a circle, hinting at a cycle.
    Having (many) cycles is typical of an Agile software
    development lifecycle.

## Exercise 4: what does the course lifecycle require of team members?

We use Agile as most (all?) literature recommends this for
our project size. However, Agile has **more**
demands on the team. What are these?

???- question "Answer"

    The team members need 'Interpersonal skills & basic business knowledge'.

    It can be found in the table from `[Leau et al., 2012]` (Table 1):

    <!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

    Parameter                            |Agile                                          |Traditional
    -------------------------------------|-----------------------------------------------|-----------------------------------------------------------------------
    Extra quality required for developers|Interpersonal skills & basic business knowledge|Nothing in particular

    <!-- markdownlint-enable MD013 -->

## [References](../../references/README.md)

- `[Aniley et al., 2024]` Aniley, D. Bitew, E. Alemneh Jalew,
  and G. Abeba Agegnehu. "Selection of software development life cycle
  models using machine learning approach." Int J Comput Appl 186 (2024): 36-43.

- `[Forsgren et al., 2018]` Forsgren, Nicole, Jez Humble, and Gene Kim.
  Accelerate: The science of lean software and devops:
  Building and scaling high performing technology organizations.
  IT Revolution, 2018.

- `[Kroll et al., 2013]` Kroll, Josiane, et al.
  "A systematic literature review of best practices and challenges in
  follow-the-sun software development."
  2013 IEEE 8th International Conference on Global Software Engineering
  Workshops. IEEE, 2013.
  [Paper homepage](https://doi-org.ezproxy.its.uu.se/10.1109/ICGSEW.2013.10)

- `[Leau et al., 2012]` Leau, Yu Beng, et al.
  "Software development life cycle AGILE vs traditional approaches."
  International Conference on Information and Network Technology.
  Vol. 37. No. 1. 2012.

- `[Pastrana et al., 2025]` Pastrana, Manuel, et al.
  "Best Practices Evidenced for Software Development Based on DevOps
  and Scrum: A Literature Review."
  Applied Sciences 15.10 (2025): 5421.
  [Paper homepage](https://doi.org/10.3390/app15105421)

- `[Serban et al., 2020]` Serban, Alex, et al.
  "Adoption and effects of software engineering best practices
  in machine learning." Proceedings of the 14th ACM/IEEE
  International Symposium on Empirical Software Engineering and
  Measurement (ESEM). 2020.
  [Paper homepage](https://doi.org/10.1145/3382494.3410681)

- `[Visser et al., 2016]` Visser, Joost, et al.
  Building software teams: Ten best practices for
  effective software development. " O'Reilly Media, Inc.", 2016.

- `[Yas et al., 2023]` Yas, Qahtan M., Abdulbasit Alazzawi, and
  Bahbibi Rahmatullah. "A comprehensive review of software development
  life cycle methodologies: Pros, cons, and future directions."
  Iraqi Journal for Computer Science and Mathematics 4.4 (2023): 14.

- `[Wilson et al., 2014]` Wilson, Greg, et al.
  "Best practices for scientific computing."
  PLoS biology 12.1 (2014): e1001745.
  [Paper homepage](https://doi.org/10.1371/journal.pbio.1001745)

- `[Wilson et al., 2017]` Wilson, Greg, et al.
  "Good enough practices in scientific computing."
  PLoS computational biology 13.6 (2017): e1005510.
  [Paper homepage](https://doi.org/10.1371/journal.pcbi.1005510)


<!-- New SDLC with AI

# **AI-SDLC** denotes the **AI-integrated software development lifecycle**: AI embedded across every phase from requirements to maintenance.

The AI Software Development Lifecycle (AI-SDLC) is a framework in which AI capabilities are built into each phase of software development rather than bolted on afterward. Traditional SDLC models typically add AI functionality after the fact, producing workflow inefficiencies and performance bottlenecks during testing (Arshad et al., 2025). The proposed remedy is a holistic framework embedding AI and optimization strategies throughout requirements gathering, development, testing, and maintenance, so these become hybrid rather than AI-versus-traditional processes (Arshad et al., 2025).

## Competing Lifecycle Models

Several distinct architectures have been proposed, differing in phase structure and in how much autonomy is delegated to AI.

| Model | Structure | Distinguishing Feature |
|---|---|---|
| **CDAC AI Life Cycle** | 3 phases, 17–19 stages | Design/Develop/Deploy; ethics and governance built in (De Silva & Alahakoon, 2022) |
| **AI-SDLC (AI-Optimized)** | 6 phases | AI Engineers and Code Optimizers as new roles (Arshad et al., 2025) |
| **V-Bounce** | Adapted V-model | Humans shift to validators; AI as implementation engine (Hymel, 2024) |
| **Agentic SDLC (A-SDLC)** | Six-layer reference architecture | Central Orchestrator coordinating specialized agents (Bhati, 2026; Saha & Patra, 2026) |
| **Lean Spec-Driven AI-SDLC** | 6 phases (Bootstrap→Deploy) | Repository-local AGENTS.md guidance for coding agents (Martin & Schwander, 2026) |

**Figure 1:** Proposed AI-SDLC frameworks and their structural differences

The CDAC life cycle spans three phases and 17 constituent stages from conception to production, addressing the gap left by approaches adapted rather than designed for AI (De Silva & Alahakoon, 2022). The AI-Optimized SDLC instead retains six conventional phases but tailors each to optimization and AI tool utilization, with iterative feedback loops (Arshad et al., 2025). The V-Bounce model reduces time in implementation phases and shifts emphasis toward requirements gathering, architecture design, and continuous validation (Hymel, 2024). The lean spec-driven variant combines TDD, the testing pyramid, Clean Architecture, CI/CD, and Kanban within a deliberately minimal six-phase structure (Martin & Schwander, 2026).

## Phase-by-Phase AI Applications

AI contributes across the full lifecycle. In planning, machine learning models have transformed software effort estimation, enabling more precise forecasts and better resource management (Durrani et al., 2024), while AI-powered project management tools predict bottlenecks and resource constraints early (Hymel, 2024). In requirements, NLP automates requirements gathering and prioritization (Abbas et al., 2025), and sentiment analysis aligned with urgency helped one e-commerce company identify checkout optimization as its top priority (Abbas et al., 2025). In design, AI analyzes user interaction data to suggest improvements bridging user research and implementation (Hymel, 2024), and AI-powered tools automate architectural design and UI development (Durrani et al., 2024).

In development, developers using GitHub Copilot completed coding tasks roughly 55% faster with higher first-attempt test success (Alenezi & Akour, 2025), and AI reviews and optimizes code for performance and security in real time (Hymel, 2024). In testing, AI generates test cases from software configuration and predicts likely defects from prior bug data and code patterns (Abbas et al., 2025), with AI-driven automation simulating scenarios and reducing the need for a separate QA stage (Hymel, 2024). In maintenance, AI predicts and prevents failures by analyzing usage patterns and performance metrics (Hymel, 2024), and automated refactoring tools such as IntelliCode and DeepCode reduce technical debt (Abbas et al., 2025).

## Reported Outcomes and Adoption

A survey of 250 practitioners found 68% used AI tools in at least one SDLC phase, most commonly coding and debugging (Alenezi & Akour, 2025). AWS's AI-DLC methodology, based on over 100 customer experiments, reports 10–15x productivity gains, 40–60% improvement in development velocity, and 40–60% reduction in defects (Addla, 2026). Agentic systems show a rise from 1.96% to 78.4% on SWE-bench Verified between October 2023 and April 2026, with 13.6%–55.8% time savings across controlled studies (Bhati, 2026). AI-driven optimization has demonstrated increased development speed, improved code quality, and proactive issue identification (Goel et al., 2024), and AI tools save human developers effort, time, and cost at every lifecycle stage (Barenkamp et al., 2020).

## Risks and Open Problems

The evidence is consistent that AI should augment rather than replace human judgment (Burte, 2025). Agent-generated code that appears functionally correct may still contain vulnerabilities difficult to detect without systematic validation (Martin & Schwander, 2026), and concerns include reliability of AI-generated code, security vulnerabilities, and bias propagation from training data (Guimarães & Nascimento, 2025; Jedhe, 2026). Complex models making decisions without clear explanations—the black-box problem—restrict trust and adoption (Arora et al., 2025), and XAI research is skewed, with 68% focused on maintenance versus 8% on management and requirements (Arora et al., 2025). Integration across the entire lifecycle remains lacking even where individual-phase AI use is common (Durrani et al., 2024), and five open problems—evaluation, governance, technical debt, skill redistribution, and the economics of attention—will determine whether the agentic transition is net-positive (Bhati, 2026).

In short, the AI Software Development Lifecycle refers to frameworks that embed AI across all development phases—with several competing models, documented productivity and quality gains, and unresolved concerns around validation, explainability, and governance.
 
_These search results were found and analyzed using Consensus, an AI-powered search engine for research. Try it at https://consensus.app. © 2026 Consensus NLP, Inc. Personal, non-commercial use only; redistribution requires copyright holders’ consent._
 
## References
 
Abbas, T., Rathore, S. A., Turki, A., Khan, S., Alghushairy, O., & Daud, A. Y. (2025). Enhancing Software Engineering With AI: Innovations, Challenges, and Future Directions. *IET Software, 2025*, 5691460. https://doi.org/10.1049/sfw2/5691460
 
Addla, N. (2026). AI-Driven Development Lifecycle (AI-DLC): Reimagining Software Engineering for the AI Era. *International Journal of Artificial Intelligence Data Science and Machine Learning, 7*, 266-270. https://doi.org/10.63282/3050-9262.ijaidsml-v7i1p145
 
Alenezi, M., & Akour, M. A. (2025). AI-Driven Innovations in Software Engineering: A Review of Current Practices and Future Directions. *Applied Sciences, 15*, 1344. https://doi.org/10.3390/app15031344
 
Arora, L., Girija, S. S., Kapoor, S., Raj, A., Pradhan, D., & Shetgaonkar, A. (2025). Explainable Artificial Intelligence Techniques for Software Development Lifecycle: A Phase-specific Survey. *IEEE Annual International Computer Software and Applications Conference (COMPSAC)*, 2281-2288. https://doi.org/10.1109/compsac65507.2025.00321
 
Arshad, N., Butt, T. A., & Iqbal, M. (2025). A Comprehensive Framework for Intelligent, Scalable, and Performance-Optimized Software Development. *IEEE Access, 13*, 74062-74077. https://doi.org/10.1109/access.2025.3564139
 
Barenkamp, M., Rebstadt, J., & Thomas, O. (2020). Applications of AI in classical software engineering. *AI Perspectives, 2*, 1. https://doi.org/10.1186/s42467-020-00005-4
 
Bhati, H. (2026). Agentic AI in the Software Development Lifecycle: Architecture, Empirical Evidence, and the Reshaping of Software Engineering. *arXiv, abs/2604.26275*. https://doi.org/10.48550/arxiv.2604.26275
 
Burte, S. (2025). AI-Powered Software Development Life Cycle: From Requirements to Maintenance. *AI Systems Engineering, 1*, 1-8. https://doi.org/10.64229/ykh1jf83
 
De Silva, D., & Alahakoon, D. (2022). An artificial intelligence life cycle: From conception to production. *Patterns, 3*, 100489-100489. https://doi.org/10.1016/j.patter.2022.100489
 
Durrani, U. K., Akpınar, M., Adak, M. F., Kabakuş, A. T., Öztürk, M. M., & Saleh, M. (2024). A Decade of Progress: A Systematic Literature Review on the Integration of AI in Software Engineering Phases and Activities (2013-2023). *IEEE Access, 12*, 171185-171204. https://doi.org/10.1109/access.2024.3488904
 
Goel, P. K., Komal, K., & Vashishth, N. (2024). AI-Driven Software Development Lifecycle Optimization. *Advances in systems analysis, software engineering, and high performance computing book series*, 70-86. https://doi.org/10.4018/979-8-3693-3502-4.ch005
 
Guimarães, E. T., & Nascimento, N. M. D. (2025). AI in the Software Development Lifecycle: Insights and Open Research Questions. *ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE)*, 1353-1357. https://doi.org/10.1145/3696630.3730538
 
Hymel, C. (2024). The AI-Native Software Development Lifecycle: A Theoretical and Practical New Methodology. *arXiv, abs/2408.03416*. https://doi.org/10.48550/arxiv.2408.03416
 
Jedhe, S. S. (2026). Uses of Artificial Intelligence in Software Engineering Life Cycle. *Zenodo (CERN European Organization for Nuclear Research)*. https://doi.org/10.5281/zenodo.19914584
 
Martin, A., & Schwander, S. (2026). A Lean and Spec-Driven AI-Assisted Software Development Lifecycle for Applied AI Education: The AI-SDLC Approach. *arXiv, abs/2609.24348*. https://doi.org/10.48550/arxiv.2609.24348
 
Saha, A. N., & Patra, D. (2026). AI-First Software Development Lifecycle: An Agent-Driven Framework for Autonomous Planning, Coding, Testing, and Deployment. *Zenodo (CERN European Organization for Nuclear Research)*. https://doi.org/10.5281/zenodo.19506963
 

-->
