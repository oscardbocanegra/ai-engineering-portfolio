# Engineering standards

## Definition of done

- [ ] Problem statement, business or research objective, and acceptance criteria.
- [ ] Dataset origin, license/usage rights, version, schema, and acquisition instructions.
- [ ] Data validation and exploratory analysis with documented assumptions.
- [ ] Baseline, validation design, relevant metrics, and leakage checks.
- [ ] Reproducible split, random seeds where relevant, environment and run instructions.
- [ ] Verified results with limitations, error analysis, and known failure modes.
- [ ] Modular code and automated tests for critical transformations and interfaces.
- [ ] Inference or deployment instructions where relevant; monitoring and rollback considerations where relevant.
- [ ] No credentials, private data, proprietary code, or restricted coursework.
- [ ] README links and commands verified against the actual repository.

## Repository conventions

- Use English for code, documentation, and commit messages.
- Use lowercase kebab-case directory names and descriptive commit messages.
- Keep each project's dependencies and configuration local to that project.
- Prefer notebooks for exploration and modules for reusable production-style logic.
- Track data and model versions with references; do not commit large binaries or raw datasets unless explicitly reviewed.
- Report actual experiment results, including negative findings. Never present a target metric as achieved.
- Use public or synthetic data; document privacy, security, and fairness considerations where applicable.

## Example lifecycle

`notebooks/` → `src/` → `tests/` → `reports/` → optional deployment.

Avoid unnecessary infrastructure for small experiments; choose architecture according to project needs.
