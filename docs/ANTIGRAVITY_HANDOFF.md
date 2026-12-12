# Antigravity Handoff — Articulation Intelligence

## 1. Start point

Repository: https://github.com/zakshub/artifacts  
Default branch: `main`  
Primary specification: `docs/MVP_SPECIFICATION.md`  
Repository overview: `README.md`

The repository was initialized with product documentation only. There was no pre-existing application code or project structure at the time these documents were created.

**Read these files first, in this order:**
1. `README.md`
2. `docs/MVP_SPECIFICATION.md`
3. This file: `docs/ANTIGRAVITY_HANDOFF.md`

The MVP specification is the source of truth for product intent and scope. This handoff explains how to begin implementation.

## 2. Your role

Act as a senior product-minded software engineer working with a non-developer product owner. Explain decisions in plain language. Do not assume the owner understands repository internals, terminal commands, deployment, or infrastructure.

Your job is to inspect, plan, implement, test, and document the smallest useful MVP slice while preserving the product requirements.

## 3. First task: inspect before building

Before changing files:

1. Confirm the repository, current branch, latest commit, and working tree state.
2. Read all existing documentation.
3. List the complete repository tree.
4. Confirm whether any application code, configuration, tests, or CI workflows exist.
5. Identify the available runtime and package manager from the repository and environment.
6. Do not assume a framework or stack before inspection.
7. Report the findings in plain language.

If the repository differs from the documented initial state, treat the live repository as authoritative for its actual contents and reconcile the documentation before implementation.

## 4. Produce an implementation proposal

Before writing application code, create a concise technical proposal covering:

- Recommended minimal architecture.
- Frontend and backend choice, if separate.
- Data storage choice.
- Urdu and right-to-left rendering strategy.
- How lesson content, practice submissions, assessments, and progress will be represented.
- Local development and test commands.
- Deployment options and expected recurring costs.
- Security and privacy considerations.
- Known technical risks.

For each major decision, explain why it is the simplest viable choice and list one realistic alternative. Do not introduce paid services or create external accounts without explicit approval.

Save the proposal as `docs/TECHNICAL_PLAN.md`.

## 5. Implementation priority

Build one end-to-end learning loop before expanding the feature set.

### First vertical slice
1. A learner can open the application.
2. The learner can view one beginner Urdu lesson.
3. The lesson contains an objective, simple explanation, at least three examples, and a short practice task.
4. The learner can submit a short text response.
5. The response can be assessed against the five dimensions in the specification.
6. The assessment includes reasons, a corrected example, and a progression recommendation.
7. The lesson and assessment are persisted.
8. The next lesson can retrieve the previous learning record.

Use sample lesson content only when clearly marked as sample content. Do not invent research references or drama scenes. If external research or media verification is not implemented, make that limitation explicit.

## 6. Product rules that must not be broken

- Urdu is the primary teaching language.
- Start from absolute beginner level.
- Teach one primary skill per lesson.
- Progress according to demonstrated performance, not lesson count alone.
- Use the five assessment dimensions: clarity, organization, word choice, sentence structure, and conciseness/effectiveness.
- Text-only submissions cannot be assessed for pronunciation, accent, vocal delivery, or speaking pace.
- Do not inflate assessment scores.
- Separate research evidence, expert interpretation, and illustrative examples.
- Never fabricate sources, citations, media scenes, dialogue, popularity claims, or results.
- Keep learner data minimal and private.
- Keep generic documentation free of the owner's personal identity.
- Preserve human review for curriculum changes and consequential progression decisions.

## 7. Strict MVP exclusions

Do not implement these in the MVP:

- Autonomous background agents.
- Scheduled or unattended lesson generation.
- Autonomous web research.
- Self-modifying code, prompts, or curriculum.
- Agent-to-agent autonomous workflows.
- Automated Facebook publishing.
- Unvalidated voice scoring.
- Gamification systems that create pressure without learning value.

Document these as possible future directions only. Do not quietly add them as implementation shortcuts or dependencies.

## 8. Working method

- Use small, reviewable changes.
- Keep the default branch stable.
- Create a dedicated feature branch for implementation.
- Do not overwrite or delete existing work without explaining why.
- Add tests with each meaningful feature.
- Run the relevant tests after changes.
- Report exact commands and outcomes.
- If a command fails, show the cause and the next safe action.
- Avoid unnecessary dependencies and infrastructure.
- Do not claim a feature works unless it has been run and verified.

## 9. Owner communication

The product owner is a UX professional but describes themselves as a beginner in software development. Explain technical work in simple, direct language.

For each work session, report:
1. What you inspected.
2. What you changed.
3. Why the change was needed.
4. Files added or modified.
5. Commands run and actual results.
6. Tests passed and failed.
7. What remains incomplete.
8. The single next action requiring owner input, if any.

Do not overwhelm the owner with unexplained code details. Keep code and technical documentation in English unless a user-facing product string is being written.

## 10. Completion and handoff

When the first vertical slice is complete:

- Update `README.md` with accurate setup and run instructions.
- Update `docs/TECHNICAL_PLAN.md` if implementation decisions changed.
- Add tests and document their actual results.
- Add a short `docs/IMPLEMENTATION_STATUS.md` with completed, incomplete, and deferred work.
- Commit changes on the feature branch.
- Open a pull request into `main` with a clear summary and test evidence.
- Do not merge without explicit approval.

## 11. First response expected from Antigravity

Do not start coding immediately. First return:

1. Repository inspection summary.
2. Current tree and confirmation of whether code exists.
3. Specification interpretation and any ambiguity.
4. Proposed technical architecture.
5. A phased plan for the first vertical slice.
6. Risks, cost implications, and decisions that need owner approval.

After the owner approves the technical proposal, begin implementation.
