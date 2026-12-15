# Agent skills for web designers and developers

A collection of framework-agnostic skills for recurring tasks in web design and development.

## Available skills

| Skill | What it does |
| --- | --- |
| [portfolio-project](skills/portfolio-project/SKILL.md) | Turns notes and screenshots into a portfolio page or case study. Asks up to five questions about your contribution and checks public sources when client or industry context would help. |

## Install

Run the [Skills CLI](https://github.com/vercel-labs/skills) from your project directory.

```sh
npx skills add jannisstefanis/skills
```

To install a single skill in the current project, specify its name.

```sh
npx skills add jannisstefanis/skills --skill portfolio-project --project
```

To use it across projects, install it globally.

```sh
npx skills add jannisstefanis/skills --skill portfolio-project --global
```

## Usage

Ask your agent to use `portfolio-project` for a new page or an existing draft.

> Use portfolio-project to turn these launch notes and screenshots into a short project page. I built the interactive product reveal. The art direction was handled by the client.

> Use portfolio-project to revise my checkout case study. Match the other entries in this repo and keep the draft in Markdown.

## Updates

Update a specific skill in the current project or across projects.

```sh
npx skills update portfolio-project --project
npx skills update portfolio-project --global
```

## License

[MIT](LICENSE) © 2026 Jannis Stefanis
