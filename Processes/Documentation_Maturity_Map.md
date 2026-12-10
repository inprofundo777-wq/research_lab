# Карта развития и зрелости документации Research Lab

**Статус:** действующая навигационная карта, не норма и не independent audit. **Сверено:** 10.12.2026 по [IP-001-D218–D221](../Research/IP-001/DECISIONS.md#ip-001-d221--director-focused-check-a2навигации-d220-handoff-owner) и [RQ-RL-002 parent](https://github.com/inprofundo777-wq/project_hub/blob/main/Development/RQ-RL-002-Project-Carrier-v0.1.md). **Владелец:** Research Lab Director; основание [RL-D001](../DECISIONS.md#rl-d001--решение-owner-о-языке-и-навигации).

Карта различает действующий документ, ограниченно проверенный механизм, историческую версию и предложение. Статус документа не запускает исследование и не повышает роль. Точный gate и pinned версии — в назначении соответствующего проекта.

## Шкала зрелости

| Метка | Значение |
|---|---|
| Историческая версия | сохранена для воспроизводимости, не подменяется новой |
| Предложение | текст подготовлен, полномочного принятия нет |
| Кандидат / Validation Pending | возможная конфигурация ещё не проверена в требуемой области |
| Ограниченно проверено | был конкретный тест/аудит, вывод ограничен его объектом |
| Действует | принято для указанной области и новых совместимых назначений |
| Действует с зависимостями | норма/пакет принят, но местное применение требует gate/ресурса |

## Базовый слой

| Поверхность | Состояние / evidence | Следующая проверка |
|---|---|---|
| [DNA In Profundo](https://github.com/inprofundo777-wq/editorial_system/blob/main/Constitution/DNA.md) | вышестоящее основание; изменения не принадлежат Lab | при новом типе задачи сверить границу с владельцем проекта |
| [Конституция v0.2](../Constitution/Constitution_v0.2.md) | действует; главный предмет — Писание | широкий междисциплинарный предмет требует отдельного решения Owner, не выводится из RQ-RL-002 |
| [Методология v0.4](../Methodology/methodology_v0.4.md) | действует для новых совместимых назначений; §1.1 русский смысловой язык; §§18–19 — Learning/versions | поздняя Verification и новые методы только с отдельным договором/ресурсом |
| v0.1–v0.3 Methodology | исторические версии, применимы там, где pinned в прежних назначениях | не менять результаты задним числом |
| [Реестр ролей](../Roles/VERSION_REGISTRY.md) | четыре роли v0.1 Scoped Active в перечисленных use; broader modes Validation Pending | не объявлять System Review, поздний subject review и book close валидированными по ранним успехам |
| [Стандарты установки/полномочия/независимости](../Roles/README.md#стандарты-и-точки-входа) | применяются в адресных назначениях; формальный status некоторых стандартов Candidate/Pilot сохраняется | проверять конкретный envelope, не повышать реестр навигационной записью |
| [Правило журналов](./Documentation_and_Decision_Records.md) | действует RL-D001; три уровня реально применены IP-001, но корневая/планировочная навигация неоднократно отставала | Director — root/maturity/request map; Lead — project/Planning/book README; сверять при handoff |
| [Карта запросов](./Research_Request_Map.md) | живая навигация, теперь согласована с parent RQ-RL-002 | при новом child/Owner gate сверять с parent, не дублировать его стадии |
| [Formation](./Formation/README.md) | ограниченное применение; общий режим Validation Pending | новый запрос только по exact assignment |
| [Book Cycle Template](./Templates/Book_Cycle.md) | рабочий шаблон; RL-D003 требует предварительную resource map | на конкретной книге проверить ресурс, независимость и поздний gate; запись OPEN не равна READY |

## Исследования и будущие функции

| Поверхность | Точное состояние | Следующий gate / предел |
|---|---|---|
| [IP-001 Protocol v0.2](../Research/IP-001/IP-001_Protocol_v0.2.md) + [addendum D029](../Research/IP-001/IP-001_Protocol_Addressing_and_Stage3_Handoff_Addendum_v0.1.md) | действуют для новых совместимых назначений с pinned Methodology; D127 22-book boundary пока предложение | не менять корпус/метод молча |
| [Общая установка R1/A](../Research/IP-001/Planning/IP-001-NT-Book-Cycle-Installation-Package-v0.1-R1.md) | принята с зависимостями D029; общий Audit PASS — о дизайне, не 27 книжных verdict | каждая книга: local card, Installation Audit, Owner gate |
| [IP-001 — книжные циклы](../Research/IP-001/README.md) | 18/27 имеют Stage 0–3 ACCEPT и паузы; Verification, Stage 4 и book close не пройдены ни одной книгой | предметный ресурс/проверка и полномочие отдельно; ранние ACCEPT не служат поздним PASS |
| JAS / 1PET / 1JHN / HEB | четыре Installation PASS WITH CONDITIONS D218; A2 maps и навигация сверены D221, C-AUTH OPEN | Owner по четырём установкам и только evidence-only readiness; HEB full 13/13 load gate |
| [RQ-RL-002 Formation R2](../Development/Formations/FP-RL-002-Formation-Report-R2.md) и [Installation](../Development/Validation-Runs/RL-WAVE-2/Artifacts/RQ-RL-002-Limited-Review-Installation-Package-v0.1.md) | existing inputs; substantive A/G child work не назначено | parent Project Hub держит целое; Lab действует лишь после точного child assignment/компетенции/gate |
| [Конституционная граница RQ-RL-002](../Development/Reviews/AR-RL-Constitutional-Alignment-2026-10-09.md) | открытый вопрос; прежняя сверка Director — внутренняя, не independent Audit | не превращать клиническое/кризисное исследование в действующий предмет Lab без решения |
| [Evolution Standard](../Roles/Standards/Versioning_and_Evolution_v0.1.md) | Pilot / validation pending; различает Local Delta, Overlay, Patch, Revision | проверять масштаб реального изменения, не переносить в другие системы автоматически |
| [CS-RL-003](../Development/Change-Sets/CS-RL-003-Research-Language-Norm-Proposal.md) | принят через v0.4/RL-D001; 2COR-D013–015 показал позднее применение | отдельный случай не доказывает постоянную профилактику всех дефектов |
| [Общий Learning Brainstorm](https://github.com/inprofundo777-wq/project_hub/blob/main/Development/Brainstorms/Evidence-Learning-System-Brainstorm-2026-12-09.md) | консультации Director/Master подготовлены; общая база и пилот не внедрены | Overview сводит, Owner решает следующий ограниченный шаг |

## Как изменяется карта

Director обновляет точную строку при новом проверенном результате или решении, указывая область и следующий gate. При противоречии карты и полномочного журнала действует журнал, а карта исправляется в том же handoff. Ни файл, ни self-check не повышают зрелость без отдельного основания. Содержательная поправка роли, Protocol, Methodology или Constitution требует собственного version/Owner route.
