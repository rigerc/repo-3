# mkproject-friendly Copier Template Example

This directory is an example [Copier](https://copier.readthedocs.io/) template
repository designed to work seamlessly with **mkproject**.

## What this demonstrates

| Concept | How it maps to mkproject |
|---------|--------------------------|
| **Answer fields** | `project_name`, `project_slug`, `description`, `tags`, `status`, `visibility`, `created_at` are all displayed in mkproject's TUI dashboard and project detail screen |
| **Template discovery** | mkproject discovers projects by scanning profile roots for `.copier-answers.yml`. The `_answers_file` setting controls this filename. |
| **Default answers** | mkproject passes profile `defaultAnswers` via `copier copy --data key=value`. All questions have defaults so `--defaults` mode works without prompts. |
| **Template provenance** | `_src_path` and `_commit` are recorded by Copier automatically — mkproject reads them to show template info and enable update workflows. |
| **Exclusion patterns** | The `_exclude` list prevents Copier from rendering paths mkproject's scaffold service should ignore. |
| **Update lifecycle** | `copier update`, `copier recopy`, and `copier check-update` are all accessible through mkproject's CLI and TUI. |
| **GitHub integration** | mkproject supports creating GitHub repos from project creation results. |
| **Agent skills** | The template bundles AI agent skills (`.agents/skills/`) that mkproject can recognize and install. |

## How to use

```bash
# Register the template in mkproject's config
# (via the Templates TUI screen)

# Create a project
mkproject new my-project --template mkproject-friendly

# Or directly with Copier
copier copy --trust ./examples/mkproject-friendly-template ./dest
```

## Structure

```
copier.yml                                  # Template configuration
template/
├── {{ _copier_conf.answers_file }}.jinja   # Answers file (mkproject's discovery marker)
├── README.md.jinja                         # Project README (rendered)
├── .gitignore
├── .gitattributes
├── .ignore
├── AGENTS.md                               # AI agent integration
├── Taskfile.yml                            # Task runner hooks
├── .pi/extensions/pi-permissions-system/   # Pi (coding agent) permissions
├── docs/agents/                            # AI agent domain docs
├── .agents/skills/                         # Bundled AI agent skills
└── {% if init_agentsmesh %}.agentsmesh{% endif %}/  # AgentsMesh config (conditional)
```

## What's stripped from the source (`docs/copier-repo-example/`)

This example removes all Go-specific content from the reference template:
- `variant: go` question and conditions
- `go_module_path`, `add_golangci`, `add_goreleaser` questions
- `.golangci.yml.jinja` and `.goreleaser.yml.jinja` template files
- Go-specific `_tasks` entries

What remains is a clean, language-agnostic template that showcases mkproject-friendly patterns.
