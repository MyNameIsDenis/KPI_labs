# Lab 4 — аудит машини станів

**Що перевірено:** перша версія `process.mmd` проти `spec.md`, UC-05 (Lab 2) і sequence-діаграм (Lab 3).
За чеклістом: повнота переходів, досяжність, guard-и, fork/join, повідомлення (хто надсилає,
хто приймає, що без відповіді).

**Правило виправлення:** спершу змінюється spec (критерій), потім `process.mmd` перегенеровується.

## Топ-3 розбіжності

| # | Розбіжність | Проти чого | Виправлення через spec | Статус |
|---|---|---|---|---|
| 1 | У v1 з AWAITING_CONFIRMATION вів лише перехід `confirmTransfer(code)`. Якщо клієнт не відповідає на SMS, процес зависав назавжди («діра»). Код, введений після expiresAt, вважався дійсним | Gherkin S3/2, FR-13, sequence S3 (ExpiryScheduler) | Додано **AC-4**. До таблиці «Повідомлення» додано колонку «Без відповіді». Додано перехід `expireOverdue` і guard `[now ≥ expiresAt]` | ✅ {{lab4-fix1}} |
| 2 | У v1 кожна перевірка (баланс, денний ліміт, ліміт TRUSTEE) мала власний перехід у REJECTED в обхід join. Після першого відхилення інші паралельні гілки лишалися «висіти», а причина відхилення залежала від того, яка гілка завершиться першою (суперечить FR-05) | FR-05, sequence S2 (`firstFailed` після `par`) | Додано **AC-5**: вихід лише через join, рішення в choice після join | ✅ {{lab4-fix2}} |
| 3 | У v1 після правильного коду був перехід одразу в COMPLETED. Стану PROCESSING (є в ER) і гілки «баланс змінився» (FR-10, `alt` у sequence S1) не було | ER `TRANSFER.status`, sequence S1 | Додано **AC-6**: стани = TRANSFER.status, кожна гілка alt sequence має перехід. Додано PROCESSING і choice `debitChoice` | ✅ {{lab4-fix3}} |

## Повторна перевірка
**Досяжність** (обхід від `[*]`): CREATED → recipientChoice → {REJECTED, fork → 3 перевірки → join → checksChoice} →
{REJECTED, AWAITING_CONFIRMATION} → {codeChoice, CANCELLED} → {PROCESSING, AWAITING_CONFIRMATION, CANCELLED} →
debitChoice → {COMPLETED, REJECTED} → notifyFork → 2 push → join → `[*]`. Усі 6 збережених станів і 5 внутрішніх
кроків досяжні. З кожного стану є шлях до `[*]`. Цикл AWAITING ↔ codeChoice скінченний: attemptsLeft ≤ 3, а таймаут 5 хв.

**Guard-и:** recipientChoice {ACTIVE | не ACTIVE}; checksChoice {усі OK | ≥ 1 не OK}; codeChoice
{now ≥ expiresAt | вірний і now < expiresAt | невірний і > 1 | невірний і = 1}; debitChoice {≤ | >}. Кожен набір
взаємовиключний і повний.

**Повідомлення ↔ sequence (Lab 3):**
| Перехід процесу | Повідомлення в sequence |
|---|---|
| `[*] → CREATED` | S1/S2: `submitTransfer`, `createTransfer` |
| `checksChoice → AWAITING_CONFIRMATION` | S1: `issueConfirmation`, `sendSms` (async) |
| `AWAITING_CONFIRMATION → codeChoice` | S1/S3: `confirmTransfer`, `verifyCode` |
| `AWAITING_CONFIRMATION → CANCELLED` | S3/2: `expireOverdue`, `onConfirmationExpired` |
| `codeChoice → AWAITING_CONFIRMATION` / `CANCELLED` | S3/1: `alt` FR-11 / FR-12 |
| `debitChoice → COMPLETED` / `REJECTED` | S1: `alt` FR-09 / FR-10 у `executeTransfer` |
| `notifyFork → 2 push` | S1: `par sendPush` ініціатору / власнику отримувача |
| `REJECTED`, `CANCELLED → [*]` | S2, S3: `sendPush` ініціатору |

**UC ↔ процес:** S1 = шлях до COMPLETED; S2/1–S2/4 = переходи в REJECTED з recipientChoice і checksChoice;
S3/1 і S3/2 = переходи в CANCELLED.
