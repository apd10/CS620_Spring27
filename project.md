# Automated Research and Discovery Systems

## Semester-Long Project Specification

### 1. Overview

This project explores **automated discovery**: using large language models (LLMs) to conduct research, explore possible solutions, and tackle complex, previously unseen problems autonomously.

The goal is more ambitious than building an application around an LLM. You'll investigate how the harness, orchestration, feedback, and self-improvement strategies shape what a system can discover. The assignments introduce these ideas; the main project tests them on undisclosed problems.

### 2. Team Formation

The expected class size is 30–40 students. Teams of three stay together for the semester and complete both the assignments and the main project.

### 3. Main Project: Automated Research System

Each team will independently build a **general-purpose autonomous research system**. You may choose your architecture, frameworks, and research workflows within the model and infrastructure constraints below. Build a system you can apply to a new problem after submission, not one tuned to a known benchmark.

#### 3.1 Model Constraints

**Every LLM-powered component must use the currently designated model.** No other open- or closed-source LLM may be substituted. A common model makes the competition a test of system design rather than model power. The model will be chosen to fit the available hardware, with the goal of keeping systems affordable to run.

The instructor will announce the initial model before the project begins (for example, Qwen4-35B-A3B) and may update the designation during the semester.

#### 3.2 Coding Environment Restrictions

**The model restriction applies during development, not just evaluation.** For both the assignments and the main project, use only the designated model for AI-assisted coding, debugging, planning, or research. Using another model during development would undermine the comparison even if the submitted system used only the designated model.

Do not use Claude, Cursor with closed-source models, or any assistant powered by a different model. You may use tools such as OpenCode if configured to use the designated model exclusively.

### 4. Infrastructure

Each team receives one **Prajna** account with access to the designated model and NVIDIA A100 GPU infrastructure (80 GB VRAM).

### 5. Assignment Track

The assignments build toward the main project, from orchestrating an LLM to testing how a system can improve itself. They count for **approximately 10–20% of the course grade** and are graded independently of the leaderboard. The sequence is tentative.

#### Assignment 1: Building a Manual LLM Harness

Build a harness around the designated LLM. Use it to manage context, call tools, and coordinate a multi-step workflow.

#### Assignment 2: LLM-Driven Harness Evolution

Investigate how the model can modify and improve its own harness, including the agent architecture and research workflows.

#### Assignment 3: Reinforcement Learning for Recursive Self-Improvement

Explore training-time improvement through reinforcement learning. Investigate how the choice of reward signal affects the system's ability to solve tasks.

#### Assignment 4: Test-Time Recursive Self-Improvement

Investigate how an agent can iteratively revise its strategies and workflows at inference time, while it is solving a task.

### 6. Main Project Evaluation and Leaderboard

The main project counts for **40% of the overall course grade**. All teams receive the same problem at each evaluation, and leaderboard performance depends on how well their systems solve it.

#### 6.1 System Freeze and Evaluation Procedure

1. **Freeze and submit before the problem is revealed.** At the midterm and end-term, submit the implementation, configuration, dependencies, command-line instructions, and anything else needed to produce a run.

Then we will reveal the research problem.

2. **Apply the frozen system to the disclosed problem.** Teams will then work for a limited amount of time to develop a instantiation that needs to be run. The time provided will be reasonable only to provide necessary scaffolding to your research system rather than to run the system itself. Teams will submit the ready to run commandline which in their opinion gives best chance for their system to succeed.

3. **Instructors run the submission** on their infrastructure using the supplied commands.

For example, a team building a GEPA-inspired system might implement Pareto-frontier tracking and reflection before the freeze. At evaluation, the team will implement those functions for problem at hand.

The instructors will announce the procedure and execution time limit before each evaluation. The run limit may be around 12 hours or max time that prajna supports

#### 6.2 Graded Evaluation Structure

At each graded checkpoint, **leaderboard rank counts for 70%** and the **written reports count for 30%**.

#### 6.3 Written Reports

Submit both reports at the midterm and again at the end-term:

- **System report (up to 2 pages of text):** Explain how the system works, including its architecture, research and optimization strategies, evaluation methods and experiments, and the performance and limitations observed.
- **Problem instantiation report (up to 1 page of text):** Explain how you configured and applied the frozen system to the specific evaluation problem.

#### 6.5 Strict No-AI Policy for Reports

**Team members must write both reports themselves. No AI or LLM tools, including the designated model, may be used at any stage of report writing.** 

This includes drafting, rewriting, editing, proofreading, and even spelling or grammar checks.

**Any violation results in a zero for the entire project.**