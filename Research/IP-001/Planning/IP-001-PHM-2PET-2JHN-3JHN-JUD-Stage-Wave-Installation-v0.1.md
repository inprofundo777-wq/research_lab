# PHM / 2PET / 2JHN / 3JHN / JUD — Stage-Wave Installation v0.1

**06.12.2026 (Europe/Tallinn). DESIGN PREPARED / NOT AUDITED / RESEARCH NOT AUTHORIZED.** Research Project Lead v0.1 / Package C / bounded Installation. Основание: Owner [IP-001-D189](../DECISIONS.md#ip-001-d189--owner-пакет-1tim2timtit-принят-до-stage-3-и-поставлен-на-паузу-подготовить-пять-коротких-посланий) и [Director brief](./IP-001-PHM-2PET-2JHN-3JHN-JUD-Five-Book-Director-Brief-v0.1.md), commit `413a3edce24d250e62e98a1084149c5f691c284d`, blob `101a29e02601a96b4b2696cfbd6393583b0bfdb7`. Возврат: Director compatibility check → независимый Installation Audit → Owner gate. Researcher, readiness и Stage 0 не активированы.

## 1. Governing inputs и самостоятельные корпуса

Применяется принятый общий R1/A: Installation Package R1 blob `93f4ca4c33c665d6860e70ef035317afa75616b8`, общий Audit PASS `829a5ff71329ffa95077033becdee5e8e42cd8b1`, Owner D029. Нормативный срез D078: Registry `212ffb8d710473aa0ae505321140ea546be38076`; Constitution v0.2 `af22604780b193c4b72ce919d4e945d539f17687`; Methodology v0.4 `3e2c426bcaa63c939f5149fe134d629ac83b7827`; Protocol v0.2 `72bcf9387a77f5ad41abe825da8c17288eaf0b5e` + addendum `be49c8fbe50b5dd9b0589a909aca32b82bea5b00`; Criteria v0.2 `d19f562a79e27855d104cf44f5894ba16b2d255f`; Installation Standard `666dce283511c3c544e9d27b615cd5fbfd55a9b5`; Independence Standard `186a5c13f7162fdd42f2a8373d2ce99c368286f2`; Authority Standard `586547a8cdfacb389fe3d4474c913681e250694a`; Primary Observation Contract v0.2 `9c22803752a2a99076f27dff97d086d411356eb3`.

D127 остаётся **PROPOSED / NOT IN FORCE**. Все пять книг входят в действующую R1/A карту 27 книг; их выбор не меняет общий corpus и не устанавливает обязательную очередь остальных книг.

| Порядок | Книга | Административная граница | Namespace | Local card | SRC / EXP / SEQ / AUTH |
|---:|---|---|---|---|---|
| 1 | Филимону | 1 глава | PHM | [PHM](./PHM-Local-Installation-Card-v0.1.md), commit `6ee201f97d0c23869fd0753a469bcf4cc9ba32ac`, blob `b8ba5b7ebdfadf98abb4eddc3ea7aeaa9ec2b049` | OPEN / OPEN / OPEN / OPEN |
| 2 | 2 Петра | главы 1–3 | 2PET | [2PET](./2PET-Local-Installation-Card-v0.1.md), commit `1d195e1a1bcf7782223f3f6c553265f361d193c8`, blob `1b0b991bb419d988367d5edfe5aa96c6136128a4` | OPEN / OPEN / OPEN / OPEN |
| 3 | 2 Иоанна | 1 глава | 2JHN | [2JHN](./2JHN-Local-Installation-Card-v0.1.md), commit `f75d3949b2e23b5ab5b58e9d46a5d21f63f7a3bf`, blob `7f964bc97a8cb93f1bb071808bdad67232b0010e` | OPEN / OPEN / OPEN / OPEN |
| 4 | 3 Иоанна | 1 глава | 3JHN | [3JHN](./3JHN-Local-Installation-Card-v0.1.md), commit `3a48b99700ba9ee0a7aa3b9469294707980c4274`, blob `6e339de8ad1d957cd2c3562cbbb8144d02ba00f7` | OPEN / OPEN / OPEN / OPEN |
| 5 | Иуды | 1 глава | JUD | [JUD](./JUD-Local-Installation-Card-v0.1.md), commit `b9e6370d64b3f85c1177093de939d62581e53c1b`, blob `0b53d01b1878c1d3a331eaff889e21f1ebd87c96` | OPEN / OPEN / OPEN / OPEN |

Ориентировочная нагрузка ≈139 стихов/7 глав — только design estimate. Фактические counts, носитель, цифровая редакция и полнота не удостоверены. Особо OPEN нумерация 3JHN.

## 2. Feasibility judgment — пять книг за одну stage-wave

**Lead judgment: WAVE ×5 FEASIBLE WITH CONDITIONS.** Оценочный verse-volume меньше завершённой тройки 1TIM/2TIM/TIT (≈139 против 242), поэтому один заход на одинаковый этап пяти книг может сохранить полноту. Рост числа gates с 3 до 5 компенсируется малым размером четырёх одноглавых корпусов; 2PET остаётся крупнейшим локальным corpus.

Feasibility не является обещанием скорости или экономии токенов. Условия:

1. пять отдельных source/readiness, outputs, namespaces, readbacks и решений Lead не сокращаются;
2. работа идёт в фиксированном порядке PHM → 2PET → 2JHN → 3JHN → JUD;
3. перед каждой следующей книгой обновляется накопленная exposure, особенно 2PET↔JUD и 2JHN↔3JHN;
4. при невозможности полного Output Contract Researcher сохраняет сделанное и STOP, а не упрощает coverage;
5. следующий одинаковый stage не начинается, пока нет пяти ACCEPT либо письменного PARTIAL STOP с доказанной независимостью допущенных книг.

Предварительное разбиение на меньшие волны не требуется. Director/Auditor проверяют этот judgment. Фактическая перегрузка, нераздельная трасса или общий exposure defect → RETURN/STOP и пересмотр размера wave.

## 3. WAVE-OC-5-v0.1

После пяти Installation verdict и отдельного Owner C-AUTH Researcher может получить одно адресное задание на одинаковый этап всех пяти книг. Один заход не создаёт общего корпуса.

| Волна | Самостоятельные targets ×5 | Gate |
|---|---|---|
| Readiness | `source_<CODE>_RST_<date>.md` + `<CODE>-Readiness-<date>.md` для каждой книги | пять SUBMITTED / SELECTION NOT AUTHORIZED; Lead отдельно решает C-SRC/C-EXP/C-SEQ |
| Stage 0 | `rr-000_<CODE>_Stage0_Corpus_Map.md` | полный ledger каждого corpus; пять SUBMITTED / NOT ACCEPTED и пять решений |
| Stage 1 | `rr-001_<CODE>_Primary_Observations.md` | Contract v0.2; полная C→U/U→C-Q трасса; пять решений |
| Stage 2 | `rr-002_<CODE>_Repetition_Stable_Evidence_Map.md` | только внутрикнижные R/S/NB/NM; пять решений |
| Stage 3 | `rr-003_<CODE>_Preliminary_Research_Groups.md` | пять preliminary classifications, snapshots/passports и один handoff Owner после пяти ACCEPT |

Все IDs локальны: `PHM-`, `2PET-`, `2JHN-`, `3JHN-`, `JUD-`. Межкнижное повторение и синтез отсутствуют.

## 4. Evidence-only readiness ×5

До отбора по каждой книге отдельно:

- полный непрерывный Синодальный текст всех административных глав;
- идентифицированный носитель и способ получения, дата/время, фактическая нумерация и стиховые границы;
- известная редакция либо честное UNKNOWN;
- chapter/verse counts, последовательность, отсутствие пропусков/дублей/усечения;
- immutable commit/blob и readback: Unicode chars, UTF-8 bytes, lines, verse lines;
- отдельный disclosure прежних чатов, файлов, maps/loci/keys, общей памяти, новых чтений и внутри-wave exposure.

На readiness запрещены C/Q/U/judgments/records/groups и rr-000. Researcher не закрывает C-SRC/C-EXP/C-SEQ. Неполная глава, спорная нумерация, конкретный key или перенос соседней формулы → STOP соответствующей книги. Общий source/exposure defect останавливает затронутый wave.

### Exposure order

PHM disclosure предшествует новым readings остальных книг; 2PET раскрывает PHM; 2JHN раскрывает PHM/2PET; 3JHN — PHM/2PET/2JHN; JUD — все предыдущие, с адресным раскрытием 2PET. Технический commit-order также раскрывается, если отличается от content-reading order. Перед каждым Stage 0–3 disclosure обновляется с предыдущими outputs той же wave.

## 5. Stage output contracts

### Stage 0 — BATCH-WAVE-S0-OC-5

Каждый corpus получает полный verse ledger с anchors; каждый стих — candidate либо мотивированный существенный non-selection. Собственные C/Q содержат locus/context/RST quote, subject, time, speech/genre, action/role/relation/result, Criteria 1–5, basis/uncertainty. Q только при material dependency и остаётся OPEN / NOT VERIFIED. U/judgments/records/groups запрещены.

### Stage 1 — BATCH-WAVE-S1-OC-5

Каждый C получает явную disposition в U; каждая U — reverse trace к C/Q, pinned evidence, attribution/clarity, time/form/type, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE, confidence, alternatives/limitations. Все Q сохраняются; external Verification не активирована.

### Stage 2 — BATCH-WAVE-S2-OC-5

Только внутрикнижное сравнение U. R — доказанное повторение; S — сильное единичное evidence; NB — negative/boundary evidence; NM — материальное сходство без допустимого сведения. Полный охват U/C/Q, неизменные Stage 1 judgments, overlap не считается дополнительным occurrence.

### Stage 3 — BATCH-WAVE-S3-OC-5

Внутрикнижные `<CODE>-G001…` PRELIMINARY / NOT VERIFIED с definition, inclusion/exclusion, records→U/C/loci/evidence, similarities/differences, subject/time/form/type, competing explanation, NB/NM/Q effects. Все records/U/C/Q получают disposition. Для Q — future verification queue с priority, disputed decision, alternatives, impact, CTX/LANG/TEXT need и допустимой открытостью. Это не Verification.

После пяти Stage 3 ACCEPT Lead создаёт пять immutable snapshots/semantic passports и один package handoff Owner. Stage 4 и закрытие не следуют автоматически.

## 6. Genre / exposure safeguards

Local cards обязательны. Общие запреты:

- не переносить candidate/locus/judgment из завершённых книг;
- не считать сходство 2PET/JUD или 2JHN/3JHN собственным evidence;
- не сливать Father/God, Christ/Lord, Spirit, angels, apostolic/human agents;
- relation, mediation, title, sphere «во Христе», prayer, blessing, passive, future event и direct action различать;
- past/pre-Ascension, present/post-Ascension и future evidence не смешивать;
- отсутствие positive Christ action допустимо.

## 7. STOP / PARTIAL STOP / return

Локальный STOP: source defect, disputed corpus boundaries, material old key, uncontrolled exposure, transferred evidence, mixed namespace, incomplete contract/readback. Lead фиксирует affected book, defect, impact and return route. Продолжение остальных возможно только после письменного PARTIAL STOP, доказывающего независимость их inputs/gates и точный разрешённый состав. Исправленная книга догоняет wave по отдельному заданию.

Общий authority/norm/branch/source method/exposure-trace defect останавливает весь затронутый пакет. PARTIAL STOP не маскирует общий дефект. Researcher не объявляет его самостоятельно.

## 8. Out of scope

Stage 4, Verification/MV/capability/P0, назначение оценщиков, cross-book comparison/synthesis, NT-T, formal book closure и следующий пакет не разрешены. Пакеты COL/1TH/2TH и 1TIM/2TIM/TIT остаются на рабочих паузах и не служат answer key.

## 9. Installation Audit contract

Независимый Research Auditor проверяет:

1. независимость от создания этого общего листа, пяти cards и Director check;
2. exact commits/blobs и применимые authority/norms;
3. пять самостоятельных corpus/namespace/targets/gates;
4. достаточность readiness до отбора, source/readback и disclosure;
5. feasibility WAVE ×5 без сокращения Output Contract;
6. специальные risks: 3JHN numbering, PHM personal mediation, 2PET/JUD mutual exposure, 2JHN/3JHN exposure, субъект/время/genre;
7. STOP/PARTIAL STOP and return routes;
8. отсутствие готовых loci/candidates/judgments и запрет Stage 4/Verification/synthesis.

Один отчёт допустим только с пятью раздельными evidence sections и пятью самостоятельными verdict из PASS / PASS WITH CONDITIONS / RETURN / BLOCK / ESCALATE. Audit не закрывает C-SRC/C-EXP/C-SEQ/C-AUTH и не запускает Researcher.

**Return:** Auditor → Director route check → Owner принимает/возвращает каждую установку и отдельно решает C-AUTH readiness. **Current status: INSTALLATION ×5 PREPARED / NOT AUDITED / RESEARCH NOT AUTHORIZED.**
