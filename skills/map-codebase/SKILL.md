---
name: map-codebase
description: Map an unfamiliar repository or module so a developer knows where to start reading. Use when asked for a codebase tour, an overview of entry points, or a guide to where major components live in the directory structure.
---

# Map a codebase

Give a developer a map they can read in five minutes and use immediately in their IDE. Assume they know how to program and are new to this code.

Map the current repository by default. If the user names a directory, package, or application, focus on that scope. Look outside it only to identify callers, registrations, or dependencies that explain its boundaries.

Use read-only static inspection. Do not install dependencies, run project code, build, or execute tests. Return the map in conversation unless the user asks to save it.

## Investigate

1. **Find the units of code.** Scan the directory tree, README, workspace definitions, manifests, and build or deployment configuration. Identify what ships, runs, or can be imported independently. Skip generated code, dependencies, and build output unless they define a public boundary.
2. **Find ways in.** Search across the scope for launch targets and registrations. Check for independent triggers such as routes, commands, subscriptions, timers, and lifecycle hooks even when you find a main function. For libraries, follow public exports and re-exports to their definitions. For an internal module, look for calls from outside it.
3. **Verify responsibilities.** Read representative files to confirm what each directory contains. Check entry points against registrations and implementations. Flag uncertain or conditional behavior. Directory names alone can be misleading.
4. **Choose the right scale.** For a small project, name files and symbols. For a large monorepo, map applications and shared packages first. Group similar entry points by their registration site or public surface. Preserve distinct triggers even when they reach the same component.

Stop once the reader can locate the major components and identify where to start reading. Keep detailed execution traces, code reviews, setup instructions, and separate reading plans out of the map.

## Return exactly three sections

### Overview

In a few sentences, explain what the mapped code does, who or what uses it, and how it is organized. Mention technologies only when they help explain the structure. Point to one concrete file or symbol to open first and explain why.

### Entry points

Use a compact table with columns **Trigger or caller**, **Entry point**, and **Location**. Distinguish process startup from the ways work arrives after startup. For grouped entries, point to the file where the reader can find the full set, such as a router or export index.

State any significant coverage gaps here, including dynamic registration or areas sampled. If no executable or callable surface is evident, say so and identify how the contents are consumed when known.

### Architecture map

Draw a directory map in a fenced `text` block using ASCII boxes (`+`, `-`, `|`). Show where to find components and modules. Box nesting means filesystem containment only. Omit arrows, connectors, execution order, dependency links, and external systems.

- Label the outer box with the repository or selected directory. Inside it, group sibling directories side by side or stack them to fit the available width.
- Label each box with its actual directory name and a short responsibility where helpful. List key files inside their containing box. For a flat project, use filenames as module labels.
- Collapse long single-child paths into labels like `src/main/java/`. Keep the map readable without wrapping. Select landmarks instead of listing every file.

Example for a fictional repository (adapt the layout to the actual tree)

```text
+-----------------------------------------------------------+
| shop/                                                     |
| +-------------------------------------------------------+ |
| | src/                                                  | |
| | +-----------------------+ +-------------------------+ | |
| | | api/  HTTP handlers   | | orders/  Business rules | | |
| | | routes.ts             | | order.ts                | | |
| | +-----------------------+ +-------------------------+ | |
| +-------------------------------------------------------+ |
| +-------------------------------------------------------+ |
| | tests/  Integration tests                             | |
| | orders.test.ts                                        | |
| +-------------------------------------------------------+ |
+-----------------------------------------------------------+
```

Follow with a table using **Component**, **Location**, and **What to look for**. Give the full repository-relative path and point to a representative file or symbol that helps the reader explore each component.

Before returning, check that box nesting matches the directory tree, borders align, paths exist, and symbols are spelled correctly. Include line numbers only when checked.
