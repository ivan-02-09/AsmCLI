# AsmCLI

Репозиторий навыков для ИИ-агентов, работающих с ассемблером и интринсиками.

## Навыки

| Навык | Назначение | Файлы |
|---|---|---|
| `asm-max-opt` v1.1 | Оптимизация и аудит x86-64 / ARM64: сначала замер, затем одна правка и повторный замер; в справочниках — SVE/SVE2 и Zen 5 | [SKILL.md](skills/asm-max-opt/SKILL.md) |

Скилл универсален по архитектуре: платформенные правила и инструменты
выбираются по CPU/ОС; недоступные метрики явно отмечаются, а не выдумываются.

Основные файлы находятся в `skills/asm-max-opt/`:

- [Пороги и справочные значения](skills/asm-max-opt/references/thresholds.md)
- [Предусловия ABI](skills/asm-max-opt/references/abi.md)
- [Инструменты и их ограничения](skills/asm-max-opt/references/tools.md)
- [Кейсы и контрпримеры](skills/asm-max-opt/references/cases.md)
- [Ограничения llvm-mca](skills/asm-max-opt/references/limitations.md)
- [Чек-лист аудита](skills/asm-max-opt/checklists/asm_audit.md)
- [Приёмочные задачи](skills/asm-max-opt/benchmarks/acceptance.md)

## Подключение

Навык доступен в каталогах обнаружения `.claude/skills/` (Claude Code) и
`.agents/skills/` (агенты, использующие каталог `.agents/skills`). В обоих
случаях это символьные ссылки на `skills/asm-max-opt/`; файлы не дублируются.
Если агент не поддерживает эти каталоги, укажите ему путь к
`skills/asm-max-opt/SKILL.md` вручную. В Claude Code навык можно вызвать явно:
`/asm-max-opt`.

Приёмочные задачи — сценарии для агента, а не исполняемые бенчмарки. Числа в
справочниках приведены как исходные данные навыка; перед использованием в
отчёте их нужно проверить по правилу §13.
