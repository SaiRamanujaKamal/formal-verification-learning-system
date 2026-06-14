# Formal Verification Learning System

A dependency-free, interactive learning platform for aspiring formal
verification engineers. It combines a structured 16-week roadmap, curated
resources, progress analytics, interview preparation, and industry-relevant
portfolio projects in one responsive webpage.


## Screenshot

### Dashboard

![Dashboard](docs/dashboard.png)

The dashboard highlights the learner's next action, progress analytics,
estimated study effort, and progress management tools.

### Roadmap

![Roadmap](docs/roadmap.png)

The roadmap organizes learning into four phases with difficulty levels,
time estimates, and curated resources.

### Topic Library

![Topic Library](docs/topic-library.png)

The searchable topic library allows filtering by priority, skills,
resources, and interview relevance.

### Portfolio Projects

![Portfolio Projects](docs/projects.png)

Portfolio projects include objectives, required skills, suggested
assertions, deliverables, and interview talking points.

## Project Overview

This project demonstrates an AI-assisted product development workflow.

Starting from an AI-generated Formal Verification roadmap, I evaluated the
initial output, identified missing functionality, defined improved product
requirements, and guided multiple rounds of refinement to transform it into a
complete learning platform.

The final application combines structured learning paths, curated resources,
interview preparation, progress analytics, and portfolio project planning in a
single dependency-free web application.

The project highlights how human oversight, requirement engineering, and AI
collaboration can be used together to create useful software for others.

## Evolution of the Project

Initial AI-generated version:

- Topic list only
- Placeholder content
- No progress tracking
- No learning resources
- No interview preparation
- No portfolio project guidance

Final version:

- Structured 16-week learning roadmap
- Curated learning resources
- Progress analytics dashboard
- Searchable knowledge base
- Interview preparation section
- Six portfolio project blueprints
- JSON export and import functionality

This evolution demonstrates the value of iterative human-AI collaboration and
continuous refinement.

## Features

- Next-action dashboard with persistent progress tracking
- Completed and remaining week counts
- Estimated completed and remaining study hours
- Complete 16-week roadmap grouped into four phases
- Difficulty and effort estimates for every week
- Recommended books, documentation, websites, videos, and practice platforms
- Search across topics, skills, resources, projects, and interview questions
- Interview preparation questions with answers and follow-up discussion points
- Six detailed portfolio projects with assertions and interview talking points
- JSON progress export and import
- Backward compatibility with the original `localStorage` progress format
- Responsive and accessible dependency-free interface

## Learning Coverage

| Area | Coverage |
| --- | --- |
| Digital design | Combinational logic, sequential logic, timing, FSMs |
| RTL | Verilog, SystemVerilog, synthesizable design practices |
| Assertions | SVA syntax, implication, repetition, protocol patterns |
| Formal methods | Safety, liveness, BMC, induction, invariants, vacuity |
| Debugging | Counterexample analysis, assumptions, over-constraint |
| Tools | SymbiYosys, YosysHQ resources, formal harness structure |
| Architecture | Pipelines, caches, RV32I, ready/valid, AXI-Lite, CDC |
| Career preparation | Portfolio evidence and interview rehearsal |

## Portfolio Projects

- FIFO Verification
- UART Verification
- AXI-Lite Slave Verification
- Arbiter Verification
- Cache Controller Verification
- RISC-V Decoder Verification

Each project defines its objective, required skills, deliverables, suggested
assertions, and interview talking points.

## Technologies Used

- Semantic HTML5
- Modern responsive CSS
- Vanilla JavaScript
- Browser `localStorage`
- JSON, Blob, FileReader, and object URL browser APIs
- GitHub Pages-compatible static hosting

No frameworks, packages, build tools, or external runtime dependencies are
required.

## Run Locally

Download the repository and double-click `index.html`.

## Deploy with GitHub Pages

1. Create a public GitHub repository.
2. Upload the contents of this project folder to the repository root.
3. Open the repository's **Settings**.
4. Select **Pages** from the sidebar.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)` folder.
7. Save and wait for GitHub to publish the website.
8. Add the published URL to the Live Demo section above.

## Project Structure

```text
.
|-- index.html
|-- README.md
|-- CHANGELOG.md
|-- LICENSE
|-- .gitignore
`-- docs
    |-- AI_WORKFLOW.md
    |-- PROJECT_DECISIONS.md
    |-- dashboard.png
    |-- roadmap.png
    |-- topic-library.png
    `-- projects.png
```

## Portfolio Value

This repository demonstrates more than the final webpage. It shows the ability
to:

- Critically evaluate and improve AI-generated output
- Convert a broad idea into clear product requirements
- Organize technical learning content into an actionable system
- Build useful functionality without unnecessary dependencies
- Preserve backward compatibility while adding features
- Communicate technical decisions and limitations honestly

See [docs/AI_WORKFLOW.md](docs/AI_WORKFLOW.md) for the AI-assisted development
process and [docs/PROJECT_DECISIONS.md](docs/PROJECT_DECISIONS.md) for design
reasoning.

## Current Limitations

- Progress synchronizes through manual JSON export/import rather than accounts.
- Resource links require internet access.
- Study-hour estimates are guidance and should be adjusted per learner.

## License

Licensed under the [MIT License](LICENSE).
