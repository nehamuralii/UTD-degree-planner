# UTD Degree Planner

This repository is intended to hold tooling for planning a University of Texas at Dallas degree path. It currently contains only this README and does not yet include application source code, package metadata, tests, CI configuration, or deployment scripts.

## Current repository state

- **Implementation:** no planner implementation has been committed yet.
- **Setup:** there are no install, build, seed, or test commands to run.
- **Runtime:** no local server, database, hosted service, or scheduled job is defined.
- **Docs:** this README is the only project documentation.

Because there is no committed source code, this document avoids describing planner behavior that cannot be verified from the repository.

## Developer setup

At the moment, setup is limited to cloning the repository:

```bash
git clone https://github.com/nehamuralii/UTD-degree-planner.git
cd UTD-degree-planner
```

No dependencies need to be installed until the first implementation files are added.

## Documentation to add with the first implementation

When code is introduced, update this README or add focused docs that cover:

1. **Planner workflow:** how users enter degree requirements, completed courses, prerequisites, transfer credits, and target graduation terms.
2. **Data model:** where degree plans, course catalogs, prerequisite rules, and user selections are stored.
3. **Setup and operations:** required language/runtime versions, install commands, environment variables, database setup, seed data, and troubleshooting steps.
4. **Validation constraints:** how the planner handles prerequisites, co-requisites, repeated courses, credit limits, catalog-year differences, and unavailable courses.
5. **Testing:** how to run unit, integration, and end-to-end checks, including any fixtures for UTD catalog data.

Keeping these details close to the implementation will make the project easier to onboard, review, and maintain as the codebase grows.
