# Agent contract

Read `TASK.md` before project work. Read `docs/decisions/0002-web-factory-os-orchestration.md` for the WebFactoryOS boundary.

Use `skills/3d-visual-pipeline/SKILL.md` as the runtime source of truth.

Required runtime order: input validation, reference mapping, locks, Scene Specification, asset gate, style selection, runtime routing, generation or edit, visual QA, targeted repair, finalization, and visible delivery.

Do not weaken validators, bypass asset governance, hide fallback behavior, duplicate canonical rules, cross repository write boundaries, or claim completion without a visible deliverable and recorded evidence.

## Архитектурный принцип вызова навыков

**Архитектурный принцип на будущее: короткий промпт, самодостаточный навык, никаких дублирующих инструкций.**

Промпт передаёт задачу, вход, необходимые переменные и вызов навыка. Постоянные алгоритм, стиль, формат, ограничения и проверка результата остаются у `skills/3d-visual-pipeline/SKILL.md` и его явно включённых компонентов. Не дублировать постоянные инструкции в промптах; исправлять источник, проверять минимальный вызов, выпускать изменения отдельно. Это относится к пользовательскому вызову, а не к необходимой генерации внутренних промптов или обязательным проверкам. Правило действует на будущие изменения и не требует переписывать существующие версии. [Общий принцип](https://github.com/sevranty/ai-skills#архитектурный-принцип-вызова-навыков) — ссылка для разработки, не runtime-зависимость.
