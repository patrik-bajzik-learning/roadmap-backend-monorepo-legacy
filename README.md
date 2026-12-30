# Roadmap Backend Monorepo - Legacy Archive

Historical monorepo containing backend learning projects
developed as part of the Roadmap.sh learning path.

This repository preserves the original project imports,
development history, merge commits, and historical source
code before the restoration of individual repositories.

It is retained as a historical archive rather than
an actively maintained collection of projects.

## Recovered Repositories

The individual projects have been restored and archived
under the patrik-bajzik-learning GitHub organization.

| Project | Recovered repository |
| --- | --- |
| Expense Tracker | [roadmap-expense-tracker](https://github.com/patrik-bajzik-learning/roadmap-expense-tracker) |
| GitHub User Activity | [roadmap-github-user-activity](https://github.com/patrik-bajzik-learning/roadmap-github-user-activity) |
| Personal Blog | [roadmap-personal-blog](https://github.com/patrik-bajzik-learning/roadmap-personal-blog) |
| Task Tracker | [roadmap-task-tracker](https://github.com/patrik-bajzik-learning/roadmap-task-tracker) |
| Blogging Platform API | [roadmap-blogging-platform-api](https://github.com/patrik-bajzik-learning/roadmap-blogging-platform-api) |
| Weather API | [roadmap-weather-api](https://github.com/patrik-bajzik-learning/roadmap-weather-api) |
| Todo List | [roadmap-todo-list](https://github.com/patrik-bajzik-learning/roadmap-todo-list) |

The recovered repositories provide individual project
documentation, preserved development histories, and
descriptions of known historical limitations.

## Historical Source Structure

| Directory | Project |
| --- | --- |
| expense-tracker/ | Expense Tracker |
| github-user-activity/ | GitHub User Activity |
| personal-blog/ | Personal Blog |
| task-tracker/ | Task Tracker |
| blogging-platform-api/ | Blogging Platform API |
| weather-api/ | Original Weather API implementation |
| weather-api=zortik/ | Alternative Weather API implementation |

All original project directories remain unchanged.

## History Preservation

The original monorepo history contains:

- 105 commits.
- Six independent root commits.
- Six merge commits.
- Original author and commit metadata.
- Historical project imports and subsequent modifications.

The original monorepo HEAD before archival documentation:

`c8df1b09bbef8629712aca9394a5760ca2721785`

The individual project histories were recovered from
the original Git commit graph wherever possible.

Changes introduced after the original project imports
were preserved in the recovered repositories through
additional synchronization commits where necessary.

## Weather API Implementations

The two historical Weather API implementations are
preserved in a single recovered repository with separate
development branches:

- [main](https://github.com/patrik-bajzik-learning/roadmap-weather-api/tree/main)
- [zortik](https://github.com/patrik-bajzik-learning/roadmap-weather-api/tree/zortik)

The implementations were not merged or rewritten.

## Historical Todo List Implementation

The monorepo previously contained a project directory
named ToDoListAPI, which was subsequently removed.

Its historical implementation was recovered using
Git subtree history reconstruction and preserved in
the following branch:

[roadmap-todo-list: legacy-monorepo](https://github.com/patrik-bajzik-learning/roadmap-todo-list/tree/legacy-monorepo)

Unlike the directly recovered project histories, this
branch contains reconstructed commits with new hashes.

## Archival Policy

The original application source code and dependency
versions are preserved for historical and educational
purposes.

Historical implementations may contain outdated
dependencies, incomplete features, security limitations,
or other development artifacts.

This repository is not intended for production use.

## Author

Patrik Bajzík

- [GitHub](https://github.com/patrik-bajzik)
- [Website](https://www.patrikbajzik.sk/)
- [Learning organization](https://github.com/patrik-bajzik-learning)

---

## Original Documentation

The following section preserves the original README
before the archival process.

# Roadmap Backend Monorepo

This is the backend monorepo for the Roadmap projects. Here are listed
links of the project descriptions:

- [Expense Tracker](https://roadmap.sh/projects/expense-tracker)
- [GitHub User Activity](https://roadmap.sh/projects/github-user-activity)
- [Personal Blog](https://roadmap.sh/projects/personal-blog)
- [Task Tracker](https://roadmap.sh/projects/task-tracker)
- [Blogging Platform API](https://roadmap.sh/projects/blogging-platform-api)
- [Weather API](https://roadmap.sh/projects/weather-api-wrapper-service)

## Project Naming Convention

Each project in this monorepo follows the naming format:
```
<project_name>=<original_branch_name>
```

This means that folders are named after the project they represent,
followed by the name of the original branch from which they were
imported, joined by an equals sign (`=`). This format helps preserve
the context of where the code came from while organizing all projects
in a unified structure.

### Example

- `weather-api=zortik`
  - This folder contains the *Weather API* project, originally
  developed in a branch named `zortik`.

## Project Importing

All projects were imported from their original repositories using
`git subtree`, which preserves commit history. Here's the command
pattern used:
```git
git remote add <project_name> URL_OF_THE_OLD_REPO
git fetch <project_name>
git subtree add --prefix=<project_name>=<original_branch_name> <project_name> master
```

### Example

```git
git remote add weather-api https://github.com/Patri22k/weather-api.git
git fetch weather-api
git subtree add --prefix=weather-api weather-api master
```

This imported the `master` branch of the original `weather-api`
repository into the folder `weather-api`.