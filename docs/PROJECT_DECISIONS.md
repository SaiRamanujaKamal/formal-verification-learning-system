# Project Decisions

## 1. Single-File Application

The project uses one `index.html` file containing its HTML, CSS, and JavaScript.

Reason:

- It can be opened directly without setup.
- It can be deployed immediately with GitHub Pages.
- Recruiters can review the entire implementation quickly.
- The learning tool does not currently need a framework.

Trade-off:

As the application grows, separating data, styles, and logic into modules would
improve maintainability.

## 2. "Today" as the Default View

The first screen answers one question: "What should I do next?"

Reason:

A long list of topics can create decision fatigue. A useful roadmap should
reduce uncertainty and prompt action.

## 3. Learn, Build, Explain Loop

Every week follows three activities:

1. Learn the concept.
2. Build something with it.
3. Explain it without notes.

Reason:

Formal verification interviews require both technical implementation and clear
reasoning. Reading alone does not demonstrate either skill.

## 4. Local Progress Storage

Checklist progress is stored using browser `localStorage`.

Reason:

- No account or backend is required.
- It keeps the project simple and private.
- It works on static GitHub Pages hosting.

Trade-off:

Progress does not synchronize across browsers or devices.

## 5. Prioritized Topic Library

Topics are labeled as Must Master, Interview Important, or Later.

Reason:

Not every subject deserves equal attention at the beginning. Prioritization
helps the learner spend time on skills that support the next project and
interview task.

## 6. Evidence-Based Portfolio Projects

Projects specify deliverables such as assertions, proof results, bug diaries,
and reproducible commands.

Reason:

A project title alone provides weak evidence. Recruiters need to see the
candidate's assumptions, reasoning, debugging process, results, and
limitations.

## 7. No Unsupported Employer Claims

The redesigned version avoids claiming that a specific company always asks a
particular interview question.

Reason:

Interview processes vary over time and by team. The roadmap focuses on durable
skills rather than unverifiable promises.
