# Skills

A collection of reusable [Agent Skills](https://agentskills.io/) for everyday tasks. Each skill lives in its own directory under [skills/](skills/) and can be installed independently.

## Installation

With [Node.js](https://nodejs.org/) 22.20 or newer and [Git](https://git-scm.com/) installed, open a terminal in your project and run the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add sskelkar/skills
```

The CLI fetches this collection directly from GitHub. Follow the prompts to choose skills and agents. Installation defaults to the current project. Add `-g` to make the skills available across your projects.

To install just `map-codebase`, run this instead.

```sh
npx skills add sskelkar/skills --skill map-codebase
```

To browse the collection without installing anything, run `npx skills add sskelkar/skills --list`.

## Available skills

### [map-codebase](skills/map-codebase/SKILL.md)

Get oriented in an unfamiliar repository in about five minutes. The map points you to the source files worth opening first.

- **Overview** explains what the code does and where to start reading.
- **Entry points** shows how work enters the system, from startup and public APIs to background jobs.
- **Architecture map** groups components into horizontal layers by responsibility. Each ASCII box names a component and points to a source file.

The agent reads source files without running the project or changing the code. It returns the map in chat unless you ask it to save a copy.

## Usage

Ask your agent to map the whole repository or narrow the scope to one application or package.

> Use map-codebase to show me how this repository fits together and which file to open first.

> Use map-codebase on `services/orders`. Show me where requests and background jobs enter the service.
