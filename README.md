# UTD Degree Planner

UTD Degree Planner is a repository for a future degree-planning tool for
University of Texas at Dallas students.

## Current repository status

This repository currently contains documentation only. There is no application
code, package manifest, build script, database schema, deployment configuration,
or runnable service checked in yet.

Verified contents:

```text
README.md
```

Because there is no implementation, there are no verified setup, test,
development, or operational commands to run from this repository today.

## Intended project scope

When implementation begins, this project should document the workflows and
rules needed to help students plan degree progress. Important areas to cover
will likely include:

- Degree requirement sources and how they are interpreted.
- Course, prerequisite, and catalog-year constraints.
- Student-facing planning workflows and expected inputs.
- Any generated plans, exports, or advising handoff formats.

## Developer setup

No local setup is currently required beyond cloning the repository:

```sh
git clone https://github.com/nehamuralii/UTD-degree-planner.git
cd UTD-degree-planner
```

Do not assume a runtime, package manager, database, or external service until
those files are added to the repository.

When the first implementation lands, update this section with:

- Runtime and package manager versions.
- Install, build, lint, test, and local development commands.
- Required environment variables, with safe example values.
- External services, databases, seed data, or API credentials needed locally.
- Common troubleshooting steps for setup failures.

## Documentation checklist for future changes

When code is added, update this README or add focused docs covering:

- The user workflow the code supports.
- Public interfaces such as routes, APIs, CLI commands, or data files.
- Key constraints and assumptions, especially degree-plan rules.
- Operational runbooks for recurring maintenance tasks.
- Known pitfalls for contributors.
