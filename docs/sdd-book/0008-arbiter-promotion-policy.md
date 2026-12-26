---
status: "accepted"
date: 2026-08-18
deciders: "оператор + Codex"
spec: "specs/002-methodology-and-astryx-refactor"
supersedes: null
superseded-by: null
---

# 0008. Промотувати SDD-арбітра з shadow у blocking лише за baseline

## Контекст і формулювання проблеми

Арбітр SDD може блокувати зміни, але без реального baseline помилки арбітра самі стають delivery-ризиком. Policy вже визначає advisory-процедуру; системне рішення потрібно закріпити як ADR, щоб його не обходили окремі агенти.

## Рушії рішення

* безпечна промоція control plane;
* вимірюваний false-positive rate;
* ручна відповідальність оператора і можливість rollback.

## Розглянуті варіанти

* залишити arbiter завжди advisory;
* одразу зробити arbiter blocking;
* промотувати після контрольованого baseline.

## Підсумок рішення

Обрано контрольовану промоцію: мінімум N≥20 завершених PASS/FAIL verdicts, ручний огляд кожного, false-positive rate <10% (не більше одного з 20) і відсутність критичного FP. Поточний baseline — 0: `logs/sdd_judge/` відсутній. Будь-яке порушення порога або критичний FP негайно повертає режим у shadow.

### Наслідки

* Добре: blocking режим спирається на evidence.
* Добре: rollback є частиною контракту, а не ad hoc рішенням.
* Погано: промоція відкладається до накопичення 20 verdicts.

## Плюси і мінуси варіантів

### Завжди advisory

* Добре: мінімальний ризик блокування.
* Погано: немає enforcement системних правил.

### Одразу blocking

* Добре: миттєве enforcement.
* Погано: неперевірені FP можуть зупинити delivery.

### Baseline-підтверджена промоція

* Добре: баланс enforcement і вимірюваного ризику.
* Погано: потребує часу на збір та ручний огляд evidence.

## Додаткова інформація

Нормативна procedure деталізована в `docs/for-agents/debt-and-promotion-policy.md`.

## Семантичні зв'язки
**Цей документ є частиною:** [[INDEX]]

**Цей документ пов'язаний з:**
- [[sdd-book/0009-astryx-canonical-design-system]] — наступний розділ (0009 astryx canonical design system)