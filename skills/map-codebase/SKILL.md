---
name: map-codebase
description: Map an unfamiliar repository or module so a developer knows where to start reading. Use when asked for a codebase tour, an overview of entry points, or a guide to the architectural layers, components, and files in a project.
---

# Map a codebase

Give a developer a map they can read in five minutes and use immediately in their IDE. Assume they know how to program and are new to this code.

Map the current repository by default. If the user names a directory, package, or application, focus on that scope. Within the repository, inspect surrounding code only for callers, registrations, or dependencies that explain those boundaries. If the requested scope cannot be located, ask for the path before mapping.

Use read-only static inspection. Do not install dependencies, run project code, build, or execute tests. Return the map in conversation unless the user asks to save it.

## Investigate

1. **Find the units of code.** Scan the directory tree, README, workspace definitions, manifests, and build or deployment configuration. Identify what ships, runs, or can be imported independently. Skip generated code, dependencies, and build output unless they define a public boundary.
2. **Find ways in.** Search across the scope for launch targets and registrations. Check for independent triggers such as routes, commands, subscriptions, timers, and lifecycle hooks even when you find a main function. For libraries, follow public exports and re-exports to their definitions. For an internal module, look for calls from outside it.
3. **Verify responsibilities.** Read representative implementations to identify what each component does. Group components by shared responsibility, even when they live in different feature directories. Check entry points against registrations and implementations. Flag uncertain or conditional behavior. Directory names alone can be misleading.
4. **Choose the right scale.** For a small project, name files and symbols. For a large monorepo, map applications and shared packages first. Group similar entry points by their registration site or public surface. Preserve distinct triggers even when they reach the same component.

Stop once the reader can locate the major components and identify where to start reading. Keep detailed execution traces, code reviews, setup instructions, and separate reading plans out of the map.

## Return exactly three sections

### Overview

In a few sentences, explain what the mapped code does, who or what uses it, and how it is organized. Mention technologies only when they help explain the structure. Point to one concrete file or symbol to open first and explain why.

### Entry points

Use a compact table with columns **Trigger or caller**, **Entry point**, and **Location**. Distinguish process startup from the ways work arrives after startup. Use repository-relative paths. For grouped entries, point to the registration file or export index. If registrations are distributed, give representative locations and label the sample.

State any significant coverage gaps here, including dynamic registration or areas sampled. If no executable or callable surface is evident, replace the table with a sentence explaining how the contents are consumed when known.

### Architecture map

Draw a layered component map in a fenced `text` block using ASCII borders (`+`, `-`, `|`).

- Give each high-level responsibility a full-width horizontal band with an uppercase heading. Derive the labels from the code. A web service might have presentation, business rules, and persistence. A compiler might have parsing, analysis, and code generation. If the project has no clear layers, use its actual areas of responsibility as bands.
- Inside each band, draw a separate box for each major component. Name its job and include a representative source path. If several components share a long path prefix, print it once under the band heading and make the filenames relative to it.
- Place boxes side by side when they fit. Stack them when necessary to preserve readable paths. For large repositories, select the most useful landmarks and state what you omitted.
- Bands describe responsibilities. Their order implies no execution sequence or dependency direction. Omit arrows and connectors.

This example groups files from two feature directories by the work they do.

```text
+------------------------------------------------------------------+
|                           PRESENTATION                           |
| +-----------------------------+  +-----------------------------+ |
| | Order endpoints             |  | Refund endpoints            | |
| | src/orders/http/routes.ts   |  | src/refunds/http/routes.ts  | |
| +-----------------------------+  +-----------------------------+ |
+------------------------------------------------------------------+
|                          BUSINESS RULES                          |
| +-----------------------------+  +-----------------------------+ |
| | Order pricing               |  | Refund eligibility          | |
| | src/orders/pricing.ts       |  | src/refunds/eligibility.ts  | |
| +-----------------------------+  +-----------------------------+ |
+------------------------------------------------------------------+
|                           PERSISTENCE                            |
| +-----------------------------+  +-----------------------------+ |
| | Order storage               |  | Refund storage              | |
| | src/orders/db/store.ts      |  | src/refunds/db/store.ts     | |
| +-----------------------------+  +-----------------------------+ |
+------------------------------------------------------------------+
```

Follow with a compact table using **Component**, **Location**, and **What to look for**. Reuse component names from the diagram, give full repository-relative paths, and identify a useful symbol or behavior to inspect in each file.

Before returning, verify each component's placement against its implementation. Check that borders align, paths resolve, and symbols are spelled correctly. Include line numbers only when checked.
