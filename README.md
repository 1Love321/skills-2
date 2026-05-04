# Skills Repository

A collection of AI agent skills for AI Agents. Each directory contains a self-contained skill that extends the capabilities of coding agents.

## Installing Skills

To install a skill from this repository, use:

```bash
npx skills@latest add saikojosh/skills/<skill-name>
```

### Example

Install the **rubber-ducker** skill:

```bash
npx skills@latest add saikojosh/skills/rubber-ducker
```

## Available Skills

- **rubber-ducker** — Interactive rubber ducking to think through problems methodically without direct answers.

## Contributing

- We use Node.js/npm for development. Install dependencies with `npm install`.
- We use Prettier for code formatting and Husky for pre-commit hooks.
- To add a new skill, create a new directory under `skills/` with the skill's name and implement the required files.
- To symlink skills from this local repository for all agents on your system, run: `npx skills@latest add ./ -g` and follow the instructions.
