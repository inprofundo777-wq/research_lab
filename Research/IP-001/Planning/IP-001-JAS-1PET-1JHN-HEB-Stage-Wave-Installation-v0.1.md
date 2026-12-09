# JAS / 1PET / 1JHN / HEB — Stage-Wave Installation v0.1

**09.12.2026 (Europe/Tallinn). DESIGN PREPARED / NOT AUDITED / RESEARCH NOT AUTHORIZED.** Research Project Lead v0.1 / Package C / bounded Installation. Основание: Owner [IP-001-D213](../DECISIONS.md#ip-001-d213--owner-пакет-phm2pet2jhn3jhnjud-принят-следующий-пакет-jas1pet1jhnheb). Возврат: Director compatibility check → независимый Installation Audit → Owner gate. Researcher, readiness и Stage 0 не активированы.

## 1. Governing inputs и самостоятельные корпуса

Применяется принятый общий R1/A: Installation Package R1 blob `93f4ca4c33c665d6860e70ef035317afa75616b8`, общий Audit PASS `829a5ff71329ffa95077033becdee5e8e42cd8b1`, Owner D029. Нормативный срез D078: Registry `212ffb8d710473aa0ae505321140ea546be38076`; Constitution v0.2 `af22604780b193c4b72ce919d4e945d539f17687`; Methodology v0.4 `3e2c426bcaa63c939f5149fe134d629ac83b7827`; Protocol v0.2 `72bcf9387a77f5ad41abe825da8c17288eaf0b5e` + addendum `be49c8fbe50b5dd9b0589a909aca32b82bea5b00`; Criteria v0.2 `d19f562a79e27855d104cf44f5894ba16b2d255f`; Installation Standard `666dce283511c3c544e9d27b615cd5fbfd55a9b5`; Independence Standard `186a5c13f7162fdd42f2a8373d2ce99c368286f2`; Authority Standard `586547a8cdfacb389fe3d4474c913681e250694a`; Primary Observation Contract v0.2 `9c22803752a2a99076f27dff97d086d411356eb3`.

D127 остаётся **PROPOSED / NOT IN FORCE**. Четыре книги входят в действующую R1/A карту 27 книг; их выбор не изменяет общий corpus и не активирует Евангелия/REV.

| Порядок | Книга | Административная граница | Namespace | Local card | SRC / EXP / SEQ / AUTH |
|---:|---|---|---|---|---|
| 1 | Иакова | главы 1–5 | JAS | [JAS](./JAS-Local-Installation-Card-v0.1.md), commit `409562c9c5d17d5a75ec43d92649e04af1b530c7`, blob `59c2f7b77f582dba315c13509cf28e4081657e42` | OPEN / OPEN / OPEN / OPEN |
| 2 | 1 Петра | главы 1–5 | 1PET | [1PET](./1PET-Local-Installation-Card-v0.1.md), commit `c77a66bfb1085589534266aa5511d2eb6d23e5f6`, blob `34641d657f77948ef4ceb5516ff582f6ab592ca4` | OPEN / OPEN / OPEN / OPEN |
| 3 | 1 Иоанна | главы 1–5 | 1JHN | [1JHN](./1JHN-Local-Installation-Card-v0.1.md), commit `aea2fbdd1ef91887c4c34c5d462c507e75af64e1`, blob `5e5b7e819c927bb4c6a6c052184b7ae4a49e47ac` | OPEN / OPEN / OPEN / OPEN |
| 4 | Евреям | главы 1–13 | HEB | [HEB](./HEB-Local-Installation-Card-v0.1.md), commit `e0f3a4b2f0492ea4a43d7f8a7f97076a3ee87efe`, blob `ab6223284f87a7e401a8738d88746e38a7cdbf59` | OPEN / OPEN / OPEN / OPEN |

Ориентировочная нагрузка ≈621 стих / 28 глав — только design estimate: JAS ≈108, 1PET ≈105, 1JHN ≈105, HEB ≈303. Фактические counts, носитель, цифровая редакция и полнота не удостоверены.

## 2. Feasibility и load gate — четыре книги за одну stage-wave

**Lead judgment: WAVE ×4 FEASIBLE ONLY WITH EXPLICIT LOAD GATE.** Один адресный заход на одинаковый этап сохраняет пакетную логику Owner, но общий оценочный объём существенно больше прежних волн; HEB является доминирующим corpus.

Обязательные условия:

1. четыре отдельные source/readiness, outputs, namespaces, readbacks и решения Lead не сокращаются;
2. фиксированный порядок: **JAS → 1PET → 1JHN → HEB**;
3. перед каждой следующей книгой обновляется накопленная exposure; отдельно раскрываются 1PET↔2PET и 1JHN↔2JHN/3JHN;
4. HEB получает chapter-by-chapter completeness check, полный ledger и полный readback; выборочный coverage запрещён;
5. следующий одинаковый stage не начинается, пока нет четырёх ACCEPT либо письменного PARTIAL STOP с доказанной независимостью;
6. если полнота не удерживается, Researcher сохраняет complete outputs уже завершённых книг и STOP до сокращения evidence. Lead может предложить split только как correction route, не как молчаливое изменение Owner package.

Feasibility не является обещанием скорости или экономии токенов. Director/Auditor должны проверить, достаточно ли load gate для единого wave или требуется RETURN с точным разбиением.

## 3. WAVE-OC-4-LARGE-v0.1

После четырёх Installation verdict и отдельного Owner C-AUTH Researcher может получить одно адресное задание на одинаковый этап всех четырёх книг. Один заход не создаёт общего corpus.

| Волна | Самостоятельные targets ×4 | Gate |
|---|---|---|
| Readiness | `source_<CODE>_RST_<date>.md` + `<CODE>-Readiness-<date>.md` | четыре SUBMITTED / SELECTION NOT AUTHORIZED; Lead отдельно решает C-SRC/C-EXP/C-SEQ |
| Stage 0 | `rr-000_<CODE>_Stage0_Corpus_Map.md` | полный ledger каждого corpus; четыре SUBMITTED / NOT ACCEPTED и четыре решения |
| Stage 1 | `rr-001_<CODE>_Primary_Observations.md` | Contract v0.2; полная C→U/U→C-Q трасса; четыре решения |
| Stage 2 | `rr-002_<CODE>_Repetition_Stable_Evidence_Map.md` | только внутрикнижные R/S/NB/NM; четыре решения |
| Stage 3 | `rr-003_<CODE>_Preliminary_Research_Groups.md` | четыре preliminary classifications, snapshots/passports и один handoff Owner после четырёх ACCEPT |

Все IDs локальны: `JAS-`, `1PET-`, `1JHN-`, `HEB-`. Межкнижное повторение и synthesis отсутствуют.

## 4. Evidence-only readiness ×4

До отбора по каждой книге отдельно обязательны:

- полный непрерывный Синодальный текст всех административных глав;
- идентифицированный носитель/способ получения, дата/время, фактическая нумерация и границы;
- известная цифровая редакция либо честное UNKNOWN;
- counts по каждой главе, общий итог, последовательность, отсутствие пропусков/дублей/усечения;
- immutable commit/blob и readback: Unicode chars, UTF-8 bytes, lines, verse lines;
- отдельный disclosure прежних чатов, файлов, maps/loci/keys, общей памяти, новых чтений и внутри-wave exposure.

На readiness запрещены C/Q/U/judgments/records/groups и rr-000. Researcher не закрывает C-SRC/C-EXP/C-SEQ. Неполная глава, конкретный старый key, смешение соседних формул или невозможность полного HEB readback → STOP соответствующей книги. Общий source/exposure defect останавливает затронутый wave.

### Exposure order

JAS disclosure предшествует новым readings остальных книг; 1PET раскрывает JAS и ранее завершённую 2PET; 1JHN раскрывает JAS/1PET и завершённые 2JHN/3JHN; HEB раскрывает все предыдущие readings и прежнюю богословскую знакомость. Технический obtain/commit order раскрывается, если отличается от content-reading order. Перед каждым Stage 0–3 disclosure обновляется с предыдущими outputs той же wave.

## 5. Stage output contracts

### Stage 0 — BATCH-WAVE-S0-OC-4-LARGE

Каждый corpus получает полный verse ledger с anchors; каждый стих — candidate либо мотивированный существенный non-selection. Собственные C/Q содержат locus/context/RST quote, subject, time, speech/genre, action/role/relation/result, Criteria 1–5, basis/uncertainty. Q только при material dependency и остаётся OPEN / NOT VERIFIED. U/judgments/records/groups запрещены. Для HEB ledger подтверждается chapter-by-chapter и 13/13 chapters.

### Stage 1 — BATCH-WAVE-S1-OC-4-LARGE

Каждый C получает явную disposition в U; каждая U — reverse trace к C/Q, pinned evidence, attribution/clarity, time/form/type, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE, confidence, alternatives/limitations. Все Q сохраняются; external Verification не активирована.

### Stage 2 — BATCH-WAVE-S2-OC-4-LARGE

Только внутрикнижное сравнение U. R — доказанное повторение; S — сильное единичное evidence; NB — negative/boundary evidence; NM — материальное сходство без допустимого сведения. Полный охват U/C/Q, неизменные Stage 1 judgments, overlap и длинный аргументативный блок не считаются дополнительными occurrences автоматически.

### Stage 3 — BATCH-WAVE-S3-OC-4-LARGE

Внутрикнижные `<CODE>-G001…` PRELIMINARY / NOT VERIFIED с definition, inclusion/exclusion, records→U/C/loci/evidence, similarities/differences, subject/time/form/type, competing explanation, NB/NM/Q effects. Все records/U/C/Q получают disposition. Для Q — future verification queue с priority, disputed decision, alternatives, impact, CTX/LANG/TEXT need и допустимой открытостью.

После четырёх Stage 3 ACCEPT Lead создаёт четыре immutable snapshots/semantic passports и один package handoff Owner. Stage 4 и закрытие не следуют автоматически.

## 6. Genre / exposure safeguards

Local cards обязательны. Общие запреты:

- не переносить candidate/locus/judgment из завершённых книг;
- не считать 2PET evidence для 1PET или 2JHN/3JHN evidence для 1JHN;
- не сливать Father/God, Son/Christ/Lord, Spirit, angels, quoted speakers, apostolic/human agents;
- relation, mediation, priestly role, title, sphere, prayer, blessing, passive, future event и direct action различать;
- past/pre-Ascension, present/post-Ascension и future evidence не смешивать;
- в HEB различать once-for-all sacrifice, current session/intercession/priesthood и future action;
- отсутствие positive Christ action допустимо.

## 7. STOP / PARTIAL STOP / return

Локальный STOP: source defect, disputed corpus boundary, material old key, uncontrolled exposure, transferred evidence, mixed namespace, incomplete contract/readback или load failure. Lead фиксирует affected book, defect, impact and return route. Продолжение остальных возможно только после письменного PARTIAL STOP, доказывающего независимость их inputs/gates и точный разрешённый состав. Исправленная книга догоняет wave по отдельному заданию.

Общий authority/norm/branch/source method/exposure-trace defect останавливает весь затронутый package. PARTIAL STOP не маскирует общий defect. Researcher не объявляет его самостоятельно.

## 8. Out of scope

Stage 4, Verification/MV/capability/P0, назначение оценщиков, cross-book comparison/synthesis, NT-T, formal book closure и следующий пакет не разрешены. Завершённые книги остаются на рабочих паузах и не служат answer key.

## 9. Installation Audit contract

Независимый Research Auditor проверяет:

1. независимость от создания общего листа, четырёх cards и Director check;
2. exact commits/blobs и применимые authority/norms;
3. четыре самостоятельных corpus/namespace/targets/gates;
4. достаточность readiness до отбора, source/readback и disclosure;
5. feasibility WAVE ×4-LARGE, особенно HEB load gate, без сокращения Output Contract;
6. risks: 1PET/2PET exposure, 1JHN/2JHN/3JHN exposure, HEB quotations/speakers/time/priesthood и JAS low-explicit-attribution risk;
7. STOP/PARTIAL STOP and return routes;
8. отсутствие готовых loci/candidates/judgments и запрет Stage 4/Verification/synthesis.

Один отчёт допустим только с четырьмя раздельными evidence sections и четырьмя самостоятельными verdict из PASS / PASS WITH CONDITIONS / RETURN / BLOCK / ESCALATE. Audit не закрывает C-SRC/C-EXP/C-SEQ/C-AUTH и не запускает Researcher.

**Return:** Auditor → Director route check → Owner принимает/возвращает каждую установку и отдельно решает C-AUTH readiness. **Current status: INSTALLATION ×4 PREPARED / NOT AUDITED / RESEARCH NOT AUTHORIZED.**
