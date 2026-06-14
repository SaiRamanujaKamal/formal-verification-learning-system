# AI-Assisted Development Workflow

## Objective

Create a useful interactive roadmap for learning formal verification and
preparing for entry-level interviews.

The goal was not to accept the first AI-generated answer. The goal was to use
AI as a fast implementation partner while applying human judgment to the
product direction, priorities, and final quality.

## Starting Point

The first draft was generated with Claude. It provided a useful visual shell
and an initial topic list, but it was not ready to use or publish.

Problems identified during review:

1. Most roadmap entries were placeholders saying that details would unlock
   later.
2. The page emphasized a topic inventory instead of guiding the learner's next
   action.
3. It required a React environment and external packages.
4. Progress could not be tracked.
5. The curriculum was not organized into a realistic weekly sequence.
6. Some characters were corrupted by text-encoding issues.
7. Several strong claims about specific employers and interviews were not
   supported by evidence.

## Direction Given to AI

The redesign was guided by these requirements:

- Make the result directly runnable as a single webpage.
- Replace placeholders with a complete learning sequence.
- Make the next action obvious.
- Organize learning into phases and weekly outcomes.
- Balance theory with hands-on building and explanation practice.
- Track progress locally without requiring an account.
- Keep advanced topics visible but prevent them from distracting from the core
  path.
- Make the page responsive and suitable for sharing publicly.

## How AI Was Used

AI helped with:

- Transforming the product requirements into a page structure
- Generating and organizing the initial curriculum content
- Implementing HTML, CSS, and JavaScript
- Creating reusable roadmap and topic data structures
- Implementing filters, accordions, checklists, and `localStorage`
- Finding incomplete content and broken character encoding
- Producing the first draft of repository documentation

## Human Responsibilities

The human contribution was the direction and evaluation:

- Deciding that the first result was unsatisfactory
- Requesting a more useful roadmap instead of accepting visual polish alone
- Choosing a focused formal verification learning objective
- Prioritizing practical weekly outcomes and portfolio evidence
- Reviewing whether the final result solved the original problem
- Deciding how to present the project honestly to recruiters

## Validation Performed

- Verified that the final webpage contains no placeholder "Phase 2" content
- Verified that broken text-encoding markers were removed
- Checked the embedded JavaScript for syntax errors
- Confirmed the website has no external runtime dependencies
- Confirmed that progress uses browser-local storage

## Responsible AI Use

This repository does not present AI-generated work as entirely manual work.
Instead, it demonstrates the ability to:

- Critique AI output
- Improve prompts and requirements
- Select useful suggestions
- Reject unsupported or distracting content
- Validate the final implementation
- Document the collaboration transparently

## What I Learned

AI can produce a fast first draft, but a first draft is not a finished product.
The quality improved most when the problem was reframed from "show many topics"
to "help a learner know what to do next."

The most valuable AI skill demonstrated here is not prompt length. It is the
ability to inspect output critically, provide direction, and verify the result.
