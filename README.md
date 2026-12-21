# UTD Degree Planner

UTD Degree Planner is a repository for a future degree-planning tool for
University of Texas at Dallas students.

## Current repository status

This repository is currently a placeholder. The only tracked project file on
`main` is this README:

```text
README.md
```

There is not yet any application source code, package manifest, build script,
test suite, database schema, deployment configuration, or runnable service in
the repository.

Because no implementation files are present, there are no verified local
install, build, test, lint, development-server, migration, or deployment
commands to run from this repository today.

## Intended project scope

When implementation begins, the project should document the workflows and rules
needed to help students plan degree progress. Important areas to cover include:

- Degree requirement sources and how catalog years are represented.
- Course, prerequisite, corequisite, credit-hour, and repeatability constraints.
- Student-facing planning flows, including expected inputs and outputs.
- How generated plans are reviewed, exported, or shared with advising.
- Data update workflows for course catalogs and degree requirements.

## Developer setup

No local setup is currently required beyond cloning the repository:

```sh
git clone https://github.com/nehamuralii/UTD-degree-planner.git
cd UTD-degree-planner
```

Do not assume a runtime, package manager, framework, database, or external
service until the corresponding files are added to the repository.

When the first implementation lands, update this section with:

- Required runtime and package manager versions.
- Install, build, lint, test, and local development commands.
- Required environment variables, with safe example values.
- External services, databases, seed data, or API credentials needed locally.
- Common troubleshooting steps for setup or data-loading failures.

## Documentation checklist for future changes

As code is added, update this README or add focused docs for:

- The user workflow each subsystem supports.
- Public interfaces such as routes, APIs, CLI commands, or data files.
- Key constraints and assumptions, especially degree-planning rules.
- Operational runbooks for recurring maintenance or data refresh tasks.
- Known pitfalls for contributors and how to diagnose them.