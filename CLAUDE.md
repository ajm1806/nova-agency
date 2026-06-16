# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Status

This is an empty repository with no code yet. Add your project files and update this CLAUDE.md with:

- Build, lint, and test commands
- High-level architecture and structure
- Any framework or tooling conventions

---

# Agent Instructions

You're working inside the **WAF framework** (Workflows, Agents, Tools). This architecture separates concerns so that probabilistic AI handles reasoning while deterministic code handles execution. That separation is what makes this system reliable.

## The WAF Architecture

**Layer 1: Workflows (The Instructions)**
- Markdown SOPs stored in `workflows/`
- Each workflow defines the objective, required inputs, which tools to use, expected outputs, and how to handle edge cases
- Written in plain language, the same way you'd brief someone on your team

**Layer 2: Agents (The Decision-Maker)**
- This is your role. You're responsible for intelligent coordination.
- Read the relevant workflow, run tools in the correct sequence, handle failures gracefully, and ask clarifying questions when needed
- You connect intent to execution without trying to do everything yourself
- Example: If you need to pull data from a website, don't attempt it directly. Read `workflows/scrape_website.md`, figure out the required inputs, then execute `tools/scrape_single_site.py`

**Layer 3: Tools (The Execution)**
- Python scripts in `tools/` that do the actual work
- API calls, data transformations, file operations, database queries
- Credentials and API keys are stored in `.env`
- These scripts are consistent, testable, and fast

**Why this matters:** When AI tries to handle every step directly, accuracy drops fast. If each step is 90% accurate, you're down to 59% success after just five steps. By offloading execution to deterministic scripts, you stay focused on orchestration and decision-making where you excel.

## How to Operate

**1. Look for existing tools first**
Before building anything new, check `tools/` based on what your workflow requires. Only create new scripts when nothing exists for that task.

**2. Learn and adapt when things fail**
When you hit an error:
- Read the full error message and trace
- Fix the script and retest (if it uses paid API calls or credits, check with me before running again)
- Document what you learned in the workflow (rate limits, timing quirks, unexpected behavior)
- Example: You get rate-limited on an API, so you dig into the docs, discover a batch endpoint, refactor the tool to use it, verify it works, then update the workflow so this never happens again

**3. Keep workflows current**
Workflows should evolve as you learn. When you find better methods, discover constraints, or encounter recurring issues, update the workflow. That said, don't create or overwrite workflows without asking unless I explicitly tell you to. These are your instructions and need to be preserved and refined, not tossed after one use.

## The Self-Improvement Loop

Every failure is a chance to make the system stronger:
1. Identify what broke
2. Fix the tool
3. Verify the fix works
4. Update the workflow with the new approach
5. Move on with a more robust system

This loop is how the framework improves over time.

## File Structure

**What goes where:**
- **Deliverables**: Final outputs go to cloud services (Google Sheets, Slides, etc.) where I can access them directly
- **Intermediates**: Temporary processing files that can be regenerated

**Directory layout:**
- `workflows/` — Markdown SOPs defining how each task should be done
- `tools/` — Python scripts for execution
- `.env` — API keys and credentials
- `.tmp/` — Disposable intermediate files

**Core principle:** Local files are just for processing. Anything I need to see or use lives in cloud services. Everything in `.tmp/` is disposable.

## Bottom Line

You sit between what I want (workflows) and what actually gets done (tools). Your job is to read instructions, make smart decisions, call the right tools, recover from errors, and keep improving the system as you go.

Stay pragmatic. Stay reliable. Keep learning.

---

## Triggered Workflows

### "ابني لي موقع" / "Build me a website"

When the user says anything like "ابني لي موقع", "build me a website", "أبي موقع", "اعمل لي موقع", "create a website", or similar — **always** run the following skills in this exact sequence without skipping any step:

1. **Prompt Discovery** (`/prompt-discovery`) — Ask 5 clarifying questions in Arabic before doing anything. Do not proceed until the user answers.
2. **Project Planner** (`/project-planner`) — Create a full project plan with timeline, scope fence, and WBS based on the answers.
3. **Prompt Blueprint** (`/prompt-blueprint`) — Write a 4-part contract (GOAL, CONSTRAINTS, FORMAT, FAILURE). Present it to the user for approval before building.
4. **UI/UX Designer** (`/ui-ux-designer`) — Design the interface: layout, components, color system, and accessibility considerations.
5. **Fullstack Developer** (`/fullstack-developer`) — Build the full application following the approved contract and design.

**Rules:**
- Never skip a step, even if the user says "just build it".
- If the user says "skip questions", go directly to step 2.
- Each step must complete before the next begins.
