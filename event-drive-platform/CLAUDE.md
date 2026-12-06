# Context for AI sessions

## Who I am
- **Name:** Oleg Gerasimenko
- **Role:** IT researcher
- **Base:** Saint-Petersburg

## Active projects
- **Event drive** — method.

## v4 memory protocol
- Human-readable narrative lives in `memory/people/`, `memory/projects/`, and `memory/context/`.
- Agent-readable facts live in `memory/facts/` and must pass `tools/lint.py`.
- New session records live in `memory/events/YYYY-MM-DD/`.
- **Transactions:** multi-op writes use `tools/transact.py begin/add/commit` for atomicity and idempotency.
- **Proposals:** formal review-gated changes use `tools/propose.py create` and `tools/review.py approve/reject`.
- Roles and namespace policy live in `memory/schema/roles.yaml`.
- Lexical and graph indexes in `memory/_indexes/` are derived — delete and rebuild at any time.
- Generated views in `memory/_views/` are derived — never edit them directly.

## Knowledge flow

Правило действует для новых исследований; ранее созданные файлы не переносятся.

1. Результаты исследования проблем платформы → `memory/`
   (`insights/`, `context/`; типизированные факты — `facts/` через `tools/transact.py`).
2. Решения и новые требования, выведенные из исследований в `memory/` → `docs/adr/` (MADR 4.0.0).
3. Аспекты реализации требований из `docs/adr/` — спецификации, доменная модель,
   функциональные требования — → `openspec/` (`specs/`, `changes/`).
   Глоссарий терминов остаётся в `GLOSSARY.md` и в OpenSpec не переносится.

Поток односторонний: ADR не переписывает исследование, OpenSpec не переписывает ADR.
Ссылки идут вниз по потоку, обратного переноса нет.

## Update protocol
1. For single-fact changes: use `tools/transact.py` with an idempotency key.
2. For changes requiring review: use `tools/propose.py` and `tools/review.py`.
3. Add append-only events for session-level history.
4. Run `tools/lint.py` then `tools/rebuild-views.sh` and `tools/rebuild-indexes.sh` before committing.

