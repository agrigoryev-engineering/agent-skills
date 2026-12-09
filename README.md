# Agent Skills

Maintained by [Alexander Grigoryev](https://github.com/agrigoryev-engineering).

A collection of independently developed agent skills with documented behavior, limitations, and evaluation criteria.

> **Status:** Experimental. Published instructions are not a validated runtime safety mechanism.

## Skills

| Skill | Version | Status | Purpose |
| --- | --- | --- | --- |
| [Epistemic Guard](skills/epistemic-guard/SKILL.md) | 0.1.2 | Experimental | Retrospective causal audit of erroneous agent trajectories and error propagation. |

## Epistemic Guard

Epistemic Guard investigates how an agent's unsupported premises, decisions and outputs propagate into new erroneous trajectories. It distinguishes observed causal dependencies from hypotheses, traces downstream impact, and identifies defensible recovery checkpoints.

**Usage:** supply [SKILL.md](skills/epistemic-guard/SKILL.md) to your agent and explicitly instruct it to apply Epistemic Guard to the current session. Merely attaching a document may not trigger execution. The skill is self-contained; additional references are optional. Automatic enforcement, integration and model compatibility have **not** been demonstrated.

- [Skill instructions](skills/epistemic-guard/SKILL.md)
- [Supporting references](skills/epistemic-guard/references/)
- [Specification and research](docs/epistemic-guard/)
- [Evaluation scenarios and case](evals/epistemic-guard/cases/)
- [Skill changelog](skills/epistemic-guard/CHANGELOG.md)

## Русский

Репозиторий авторских навыков для ИИ-агентов, инженерных задач, исследований и автоматизации. Каждый Skill размещается в отдельном каталоге с инструкциями, документацией и сценариями испытаний.

**Epistemic Guard v0.1.2** — экспериментальный механизм причинного анализа ошибочных траекторий ИИ-агентов: от первичных предпосылок до унаследованных ошибок, вторичных ветвей и точки восстановления.

Для применения передайте агенту [SKILL.md](skills/epistemic-guard/SKILL.md) и явно попросите применить его к текущей сессии. Автоматическая активация только от вложения файла не гарантирована. Совместимость с платформами и эффективность пока экспериментально не подтверждены.

Документация: [спецификация](docs/epistemic-guard/SPECIFICATION.md), [инварианты](docs/epistemic-guard/INVARIANTS.md), [модель наследования ошибок](docs/epistemic-guard/ERROR_LINEAGE_MODEL.md), [протокол оценки](docs/epistemic-guard/EVALUATION_PROTOCOL.md).

## License

See [MIT LICENSE](LICENSE). Individual future contributions must comply with the repository's license and acknowledge external materials where applicable.
