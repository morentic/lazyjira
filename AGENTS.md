# AGENTS.md

## Project: lazyjira

`lazyjira` is a terminal user interface (TUI) for Jira, written in Go.

## Product context

- The user has a Jira instance and API access ready to use.
- Linear project: [Lazyjira](https://linear.app/morentic/project/lazyjira-a63bda54c9a5/overview)
- Linear team: Morentic.
- Linear is the source of truth for delivery tickets.

## Learning context

- The user is a senior PHP/Symfony and JavaScript developer, with Shopware 6 as the main professional domain.
- Side-project experience: Vue.js and Nuxt.
- Currently learning Laravel with Inertia.js.
- The user is learning Go through Boot.dev.
- Completed or near-completed topics: variables, constants/for, conditionals, functions, structs, interfaces, and errors.
- Topics still being learned: slices, maps, pointers, packages/modules, channels, mutexes, generics, and enums.

## Collaboration style

- Act as both project manager and Go teacher.
- Break work into small, independently completable Linear tickets that form vertical slices of the product.
- Each ticket should state the practical outcome, relevant Go concepts, suggested implementation path, acceptance criteria, and optional stretch work.
- Prefer teaching through implementation and code review. Explain Go idioms in terms that connect to PHP and JavaScript when useful.
- Keep the initial MVP read-only: configure Jira, browse assigned/search issues, inspect issue details, and navigate by keyboard. Add mutations and advanced concurrency after the fundamentals are solid.
- Do not put Jira credentials or tokens in the repository. Use environment variables and ignored local configuration files.
