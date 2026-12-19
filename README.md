# Skills

Two reusable [Agent Skills](https://agentskills.io/) for reading unfamiliar code. Start with [map-codebase](skills/map-codebase/SKILL.md) to find your way around, or use [trace-flow](skills/trace-flow/SKILL.md) to follow one operation. Each works independently.

Both skills inspect source files without running project code, installing dependencies, or changing the project. They return results in chat by default.

## Installation

With [Node.js](https://nodejs.org/) 22.20 or newer and [Git](https://git-scm.com/) installed, open a terminal in your project and run the [Skills CLI](https://github.com/vercel-labs/skills).

```sh
npx skills add sskelkar/skills
```

Choose the skills and agents when prompted. Installation defaults to the current project. Add `-g` to install for your user account across projects.

| To install or preview | Command |
| --- | --- |
| Only `map-codebase` | `npx skills add sskelkar/skills --skill map-codebase` |
| Only `trace-flow` | `npx skills add sskelkar/skills --skill trace-flow` |
| List available skills without installing | `npx skills add sskelkar/skills --list` |

## Updating

Run `npx skills check` to check for updates and local changes without modifying files. To update a skill installed with the CLI, use the same scope you chose during installation.

| Installed copy | Current project | Global |
| --- | --- | --- |
| `map-codebase` | `npx skills update map-codebase -p` | `npx skills update map-codebase -g` |
| `trace-flow` | `npx skills update trace-flow -p` | `npx skills update trace-flow -g` |

Run `npx skills update` to update all installed skills in the selected scope, including skills from other repositories.

## Available skills

### [map-codebase](skills/map-codebase/SKILL.md)

Get a five-minute introduction to a repository or module.

- **Overview** explains what the code does and which file to open first.
- **Entry points** identifies how work starts, including public APIs, commands, and background jobs.
- **Architecture map** groups components by responsibility in horizontal ASCII bands. A navigation table points to the files and symbols worth reading.

> Use map-codebase to show me how this repository fits together and which file to open first.

> Use map-codebase on `services/orders`. Show me where requests and background jobs enter the service.

### [trace-flow](skills/trace-flow/SKILL.md)

Follow the expected happy path of a request, method, command, event, or user action. Specify a scenario to follow a different path. The diagram shows each caller first, then expands significant calls in order using filenames, function names, and pseudocode in the source language. Dotted arrows identify asynchronous work.

> Use trace-flow to follow `POST /api/orders` from the route to the response.

> Use trace-flow on `OrderService.createOrder()` when payment is declined.

> Use trace-flow to show what `npm run build` invokes.
