# Automated Research and Discovery Systems

This is a semester-long project in two parts: (1) building a baseline through the midterm, and (2) R&D after the midterm.

The project counts for 50% of the course grade: Part 1 is 20% and Part 2 is 30%.

## 1. Team Formation

There will be 10 teams in total. Team formation is left to students so that teams can choose compatible members. For a class of 30–40, teams will have 3–4 students each.

## 2. Infrastructure

Each team receives one **Prajna** account.

## Part 1

This project explores **automated discovery**: using large language models (LLMs) to conduct research, explore possible solutions, and tackle complex, previously unseen problems autonomously.

In Part 1, you will build an LLM discovery system that outperforms standard baselines such as CORAL, GEPA, EvoX, and ShinkaEvolve on standard benchmarks. The exact details (LLM model, input format, open benchmarks, and closed benchmarks, baselines to beat) will be disclosed soon. As a team, you will submit your system (on date 1) and its harness for the later-disclosed problem (on date 2). This round will be a leaderboard round, where we will evaluate teams based on their ranking on held-out problems. The deadlines appear on course schedule.

### System Freeze and Evaluation Procedure

1. **Freeze and submit before the problem is revealed.** At the midterm, submit the implementation, configuration, dependencies, command-line instructions, and anything else needed to produce a run.

We will then reveal the research problem.

2. **Apply the frozen system to the disclosed problem.** Teams will then have a limited amount of time to develop an instantiation that can be run. The time provided will be reasonable for the necessary scaffolding of your research system. Teams will submit the ready-to-run command line that, in their opinion, gives their system the best chance of succeeding.

3. **Instructors run the submission** on their infrastructure using the supplied commands.

For example, a team building a GEPA-inspired system might implement Pareto-frontier tracking and reflection before the freeze. At evaluation, the team will implement those functions for the problem at hand.

### Written Reports

At the time of the system submission, you will submit a two-page report with evidence that your system matches or improves over some standard automated discovery baselines. Baselines will be given in the Project Part 1 specs.

### Strict No-AI Policy for Reports

There is a strict no-AI policy for reports.

## Part 2

Immediately following the midterm, we will have project hypothesis presentations. This is when the R&D component of the course begins. Each team will work with a single hypothesis: to improve the automated research system, or to investigate a specific aspect of the system.

The team will present (1) the hypothesis, (2) the rationale, (3) the first experiment, and (4) the implications of failure and of success.

Through the end-term presentations, teams will evaluate their hypothesis and make open-ended progress. This ends with a strong presentation of the research before end-terms. This part will be evaluated on the soundness, rigour, and results of the research.
