# 2JHN — журнал решений

## 2JHN-D001 — Lead: readiness 2 Иоанна принята до отбора

**07.12.2026 (Europe/Tallinn). READINESS ACCEPT / C-SRC CLOSED / C-EXP CLOSED / C-SEQ CLOSED / STAGE 0 CLOSED.** Research Project Lead v0.1 / Package C; bounded review evidence-only readiness по [IP-001-D195](../../DECISIONS.md#ip-001-d195--lead-полное-назначение-researcher-на-evidence-only-readiness-wave-phm2pet2jhn3jhnjud) и сдаче [IP-001-D196](../../DECISIONS.md#ip-001-d196--researcher-readiness-wave-phm2pet2jhn3jhnjud-submitted-selection-not-authorized--lead). Это решение readiness, не Corpus Mapping и не предметная Verification.

### Проверенные evidence

- полный [source](./source_2JHN_RST_2026-12-07.md), commit 884448efe4a1d54ec9c650cb2212e23bb124963f, blob 2f3a07c8fa45c27002f9ce7f1da253e039786921;
- [readiness/disclosure](../../Planning/2JHN-Readiness-2026-12-07.md), commit 0651f2721f1bb8f720e7aa1369f85634370cf72a, blob e79f88c0f39f79cfd009339fed1d66fb2681b328;
- носитель bible.by, SYN/RST, 2 Иоанна 1, доступ 07.12.2026; точная редакция цифрового текста остаётся UNKNOWN;
- подтверждены **1/1 глава, 13/13 стихов**, границы 1:1–1:13, последовательность без пропусков, дублей, перестановок или усечения;
- immutable source readback совпадает: 2 407 Unicode-символов, 4 102 UTF-8 bytes, 39 строк, 13 стиховых строк; C/Q/U, judgments и rr-000 отсутствуют.

### Диспозиция условий

- **C-SRC-2JHN CLOSED** только для возможного будущего отбора по закреплённому source: корпус идентифицирован, сохранён полностью и совпадает по фактическим границам с носителем. UNKNOWN точной цифровой редакции не скрыто; L-RES CTX/LANG/TEXT остаётся OPEN.
- **C-EXP-2JHN CLOSED**: раскрыты прежняя знакомость с письмом, известная близость 2JHN/3JHN, PHM/2PET как уже прочитанные книги, установочные подсказки и новое полное чтение; 3JHN ещё не открывалась. Абсолютная слепота не заявлена; конкретного старого 2JHN-key или прежнего corpus map не выявлено. Позднее обнаруженный существенный ключ требует STOP и новой диспозиции Lead.
- **C-SEQ-2JHN CLOSED**: 2JHN прочитана после PHM/2PET и до 3JHN/JUD. Фактический порядок чтения, source commit/readback и readiness раскрыт; переноса loci, evidence или judgments не выявлено.

**C-AUTH-2JHN** по D194/D195 исчерпано в разрешённом объёме readiness. STOP и RETURN не применяются. Перед возможным Stage 0 disclosure должно быть обновлено с учётом полной экспозиции всей readiness-wave.

### Verdict и следующий gate

**ACCEPT READINESS 2JHN.** Книга имеет положительный местный readiness-допуск, но **Stage 0 не разрешён**: D194/D195 не передали Lead перспективного полномочия Stage 0–3. Книга остаётся на паузе вместе с остальным пакетом до отдельного решения Owner. Stage 0–4, Verification/MV, назначение оценщиков, межкнижный синтез, NT-T и книжное закрытие не активированы.


---

## 2JHN-D002 — Lead: полное назначение Researcher на Stage 0

**07.12.2026 (Europe/Tallinn). STAGE 0 AUTHORIZED / ASSIGNMENT ISSUED / NOT SUBMITTED.** Основание — Owner [IP-001-D198](../../DECISIONS.md#ip-001-d198--owner-readiness-пакет-5-принят-разрешён-последовательный-stage-03-wave-route), readiness ACCEPT [2JHN-D001](#2jhn-d001--lead-readiness-2-иоанна-принята-до-отбора), общий WAVE-OC-5-v0.1 и BATCH-WAVE-S0-OC-5-v0.1. Research Project Lead v0.1 / Package C; адресат Researcher v0.1; режим — полный Corpus Mapping только 2 Иоанна.

**Immutable inputs:** [source](./source_2JHN_RST_2026-12-07.md) commit 884448efe4a1d54ec9c650cb2212e23bb124963f / blob 2f3a07c8fa45c27002f9ce7f1da253e039786921, **1/1 глав, 13/13 стихов**; [readiness](../../Planning/2JHN-Readiness-2026-12-07.md) commit 0651f2721f1bb8f720e7aa1369f85634370cf72a / blob e79f88c0f39f79cfd009339fed1d66fb2681b328; местная [card](../../Planning/2JHN-Local-Installation-Card-v0.1.md) commit f75d3949b2e23b5ab5b58e9d46a5d21f63f7a3bf / blob 7f964bc97a8cb93f1bb071808bdad67232b0010e. C-SRC/C-EXP/C-SEQ закрыты 2JHN-D001; L-RES OPEN.

**Target:** Research/IP-001/Research/2JHN/rr-000_2JHN_Stage0_Corpus_Map.md. До первого отбора датировать local Lock и обновить disclosure полной экспозиции после всей readiness-wave PHM/2PET/2JHN/3JHN/JUD. Соседние книги и их будущие rr-000 не являются evidence или шаблоном.

Составить полный ledger **13/13 стихов** с проверяемыми словесными границами и для каждого стиха кандидатом либо мотивированным существенным неотбором. Для самостоятельных кандидатов использовать 2JHN-C001…: locus, связный локальный контекст, цитата по pinned RST, субъект, время, речевая/жанровая форма, action/role/relation/result, Criteria 1–5, основание и существенная неопределённость. 2JHN-Q001… создавать только при материальной зависимости: locus/C, конкурирующие варианты, возможное влияние, требуемая проверка и **OPEN / NOT VERIFIED**.

**Местный guardrail:** Различать приветствие, исповедание, отношение, человеческие повеления и прямое действие. Полный 3JHN уже известен как exposure; его формулы и решения не переносятся. Категорическая установка о человеческом действии не предрешает пограничное или отрицательное evidence.

Не создавать U, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE judgments, R/S/NB/NM, groups, межкнижный синтез или книжный вывод. Не привлекать другие переводы, греческий текст, комментарии, экспертов или внешнюю Verification; возникшую зависимость фиксировать Q.

Полностью прочитать обратно rr-000, проверить 1/1 и 13/13, локальные IDs, ссылки, цитаты и anchors, сохранить immutable commit/blob. Handoff: записать **2JHN-D003 — Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead** с counts C/Q, readback, disclosure, неизвестным и STOP/его отсутствием. Self-check не ACCEPT; Stage 1 требует отдельного решения.

Новый source-дефект, существенный старый key, неконтролируемая экспозиция, перенос соседней схемы/evidence, неполный ledger, смешение namespace или конфликт нормы/authority → сохранить evidence и STOP 2JHN → Lead. Stage 1–4, Verification/MV, synthesis, NT-T и книжное закрытие не разрешены.


---

## 2JHN-D003 — Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead

**07.12.2026 (Europe/Tallinn). Researcher v0.1 / Package C / Stage 0 Corpus Mapping.** Исполнено 2JHN-D002 в составе IP-001-D199.

Создан полный [`rr-000_2JHN_Stage0_Corpus_Map.md`](./rr-000_2JHN_Stage0_Corpus_Map.md), commit `23d706d4a301bf7180f6b32e81d4fa43b359c569`, blob `ba3d6cb59c1ba9439e33af73b5b8dbf17543f535`.

- Coverage: **1/1 глава, 13/13 стихов**; полный ledger непрерывен.
- Counts: **2 C** (`2JHN-C001–C002`), **2 Q** (`2JHN-Q001–Q002`), оба Q **OPEN / NOT VERIFIED**.
- Readback: 7 083 Unicode-символа, 11 593 UTF-8 bytes, 94 строки; 13 ledger rows, 2 candidate sections, 2 question sections.
- Exposure: раскрыты полный 3JHN из readiness и завершённые PHM/2PET rr-000; соседние материалы не использованы как evidence или шаблон.
- Ограничения: приветственная formula-source 1:3 и объектная relation 1:9 сохранены без превращения человеческого или жанрового материала в действие Христа. L-RES CTX/LANG/TEXT OPEN.
- U, judgments, R/S/NB/NM, groups, synthesis и Verification отсутствуют. STOP-trigger не обнаружен.

**Статус: SUBMITTED / NOT ACCEPTED. Ownership → Lead для самостоятельного ACCEPT / RETURN / STOP. Stage 1 не открыт.**


---

## 2JHN-D004 — Lead: ACCEPT полного Stage 0

**07.12.2026 (Europe/Tallinn). STAGE 0 ACCEPT / STAGE 1 NOT YET ASSIGNED.** Research Project Lead v0.1 / Package C проверил местную сдачу [2JHN-D003](#2jhn-d003--researcher-полный-stage-0-submitted--not-accepted--lead) и [rr-000](./rr-000_2JHN_Stage0_Corpus_Map.md), commit 23d706d4a301bf7180f6b32e81d4fa43b359c569, blob ba3d6cb59c1ba9439e33af73b5b8dbf17543f535.

**Review:** полный непрерывный ledger **1/1 глава, 13/13 стихов**; каждый locus уникален и расположен в правильном порядке, словесные anchors восстановимы к pinned RST. Приняты **2 C / 2 Q**; все Q OPEN / NOT VERIFIED. Каждый C содержит locus, связный контекст, цитату, субъект, время, речевую форму, action/role/relation/result, Criteria 1–5 и существенную неопределённость. Локальные IDs и ссылки разрешены.

Приветственная relation/source 1:3 и объектная relation 1:9 сохранены без предрешения действия; человеческие повеления и воплощение не смешаны с поствознесенской атрибуцией. 3JHN не использован как шаблон.

U, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE judgments, R/S/NB/NM, groups, синтез, книжный вывод и внешняя Verification отсутствуют. Disclosure полной волны дано; переноса соседних evidence/namespace не выявлено. Immutable readback и blob совпадают с D200. L-RES CTX/LANG/TEXT остаётся OPEN.

**Verdict: ACCEPT. RETURN не применяется. STOP не применяется.** rr-000 является принятой картой кандидатов, вопросов и существенных неотборов, а не установленным выводом о действиях. Stage 1 возможен только по следующему отдельному назначению Lead в пределах IP-001-D198.


---

## 2JHN-D005 — Lead: полное назначение Researcher на Stage 1

**07.12.2026 (Europe/Tallinn). STAGE 1 AUTHORIZED / ASSIGNMENT ISSUED / NOT SUBMITTED.** Основание — Owner IP-001-D198, Stage 0 ACCEPT [2JHN-D004](#2jhn-d004--lead-accept-полного-stage-0) и общий BATCH-WAVE-S1-OC-5-v0.1. Research Project Lead v0.1 / Package C; адресат Researcher v0.1; режим — контролируемое Primary Observation только 2JHN.

**Immutable inputs:** [rr-000](./rr-000_2JHN_Stage0_Corpus_Map.md) commit 23d706d4a301bf7180f6b32e81d4fa43b359c569 / blob ba3d6cb59c1ba9439e33af73b5b8dbf17543f535, **2 C / 2 Q**; соответствующий pinned source и readiness из 2JHN-D001; [Primary Observation Output Contract v0.2](../../IP-001_Primary_Observation_Output_Contract_v0.2.md), commit f2190f0d17aa1715da661d9eb856af8fe27efb7c, blob 9c22803752a2a99076f27dff97d086d411356eb3. Действуют D078, Methodology v0.4, Protocol v0.2 + addendum и Criteria v0.2.

**Target:** Research/IP-001/Research/2JHN/rr-001_2JHN_Primary_Observations.md. До работы датировать local Lock и disclosure после D200/D201 и всех пяти Stage 0 maps. Собственный rr-000 — разрешённый input; соседние карты не evidence и не схема judgments.

Все **2/2 C** получают явную C→U диспозицию; каждый созданный U имеет обратную U→C/Q трассировку. Число U и доля judgments не предрешены. Каждая U должна содержать: русское название; точный locus/контекст/цитату pinned RST; субъект и степень ясности; время и речевую форму; action/role/relation/result; мотивированный **INCLUDE / BORDERLINE / CONTEXTUAL / EXCLUDE**; confidence, альтернативы, ограничения и связанные Q. Все **2/2 Q** сохраняют происхождение, варианты, влияние, нужную CTX/LANG/TEXT проверку и OPEN / NOT VERIFIED, если ресурс не активирован.

**Местный контроль без предрешения:** C001 — приветственное пожелание/relation-source против действия; C002 — человеческий субъект «имеет» и объектная relation с Сыном. 3JHN не использовать как интерпретационный шаблон; Q001–Q002 остаются OPEN без ресурса.

Не строить R/S/NB/NM, groups, книжный или межкнижный вывод. Существенный новый locus или необходимость исправить rr-000/source → отдельная датированная записка Lead, не silent rewrite. Другие переводы, греческий, комментарии, эксперты и Verification не активированы; L-RES OPEN.

Self-check: полная диспозиция 2/2 C, все созданные U и 2/2 исходных Q, прямые/обратные связи, цитаты, субъект/время/речь/тип, сильное и ограничивающее evidence; затем полный immutable readback. Handoff: **2JHN-D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead** с commit/blob, числом U и judgments, Q/новыми находками, disclosure и пределами. Stage 2 только после отдельного ACCEPT и нового назначения.

Конфликт authority/нормы, source/exposure defect, старый key, перенос соседней схемы, изменение rr-000 без решения или невозможность Contract → STOP 2JHN → Lead. Stage 2–4, Verification/MV, synthesis, NT-T и закрытие не разрешены.


---

## 2JHN-D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead

**07.12.2026 (Europe/Tallinn).** Исполнено 2JHN-D005 / IP-001-D202. Создан [`rr-001_2JHN_Primary_Observations.md`](./rr-001_2JHN_Primary_Observations.md), commit `4b37895a546ecfdc6b2ff4aaad1502e9a8f4b5bf`, blob `ceb06e2418f0d8f40ca34982b5f2a5f689dab89d`.

- Охват: **2/2 C**, **2 U**; judgments: INCLUDE 0 / BORDERLINE 1 / CONTEXTUAL 1 / EXCLUDE 0.
- Q: **2/2 OPEN / NOT VERIFIED**; новых Q и loci нет.
- Readback: 3 961 Unicode-символ, 5 522 UTF-8 bytes, 73 строки; 2 U-sections, 2 Q-sections.
- Exposure: полный 3JHN и завершённые PHM/2PET rr-001 раскрыты; не использованы как evidence или judgment-template.
- 1:3 удержан BORDERLINE; 1:9 — CONTEXTUAL как человеческое действие с объектной relation к Сыну.
- R/S/NB/NM, groups, synthesis и Verification отсутствуют; STOP не сработал, L-RES OPEN.

**Статус: SUBMITTED / NOT ACCEPTED. Ownership → Lead. Stage 2 не открыт.**


---

## 2JHN-D007 — Lead: ACCEPT полного Stage 1

**07.12.2026 (Europe/Tallinn). STAGE 1 ACCEPT / STAGE 2 NOT YET ASSIGNED.** Research Project Lead v0.1 / Package C проверил [2JHN-D006](#2jhn-d006--researcher-полный-stage-1-submitted--not-accepted--lead) и [rr-001](./rr-001_2JHN_Primary_Observations.md), commit 4b37895a546ecfdc6b2ff4aaad1502e9a8f4b5bf, blob ceb06e2418f0d8f40ca34982b5f2a5f689dab89d.

**Review:** полная disposition **2/2 C → 2 U**; judgments **0 INCLUDE / 1 BORDERLINE / 1 CONTEXTUAL / 0 EXCLUDE**; исходные Q **2/2 OPEN / NOT VERIFIED**. Все U имеют обратную U→C/Q трассу, pinned RST evidence, субъект/ясность, время, речевую форму, action/role/relation/result, мотивированный judgment, confidence, альтернативу и limitation.

1:3 удержан BORDERLINE как relation/source, 1:9 — CONTEXTUAL как человеческое действие с object-relation к Сыну; 3JHN не использован как ключ.

Новых loci, Q или corrections rr-000/source нет. R/S/NB/NM, groups, книжный/межкнижный вывод и Verification отсутствуют. Disclosure волны достаточно; переноса соседних evidence или judgment-схемы не выявлено. Immutable readback и blob совпадают с D203. L-RES CTX/LANG/TEXT остаётся OPEN.

**Verdict: ACCEPT. RETURN не применяется. STOP не применяется.** rr-001 принят как Primary Observation, не окончательная Verification. Stage 2 возможен только по следующему отдельному назначению Lead в пределах IP-001-D198.


---

## 2JHN-D008 — Lead: полное назначение Researcher на Stage 2

**07.12.2026 (Europe/Tallinn). STAGE 2 AUTHORIZED / ASSIGNMENT ISSUED / NOT SUBMITTED.** Основание — Owner IP-001-D198 и Stage 1 ACCEPT [2JHN-D007](#2jhn-d007--lead-accept-полного-stage-1). Research Project Lead v0.1 / Package C; адресат Researcher v0.1; режим — внутрикнижная Repetition and Boundary Mapping только 2JHN.

**Immutable inputs:** [rr-001](./rr-001_2JHN_Primary_Observations.md) commit 4b37895a546ecfdc6b2ff4aaad1502e9a8f4b5bf / blob ceb06e2418f0d8f40ca34982b5f2a5f689dab89d, **2 U; judgments I/B/C/E 0/1/1/0; 2 C; 2 Q**; accepted rr-000 и pinned source из предыдущих решений.

**Target:** Research/IP-001/Research/2JHN/rr-002_2JHN_Repetition_Stable_Evidence_Map.md. До работы датировать local Lock и disclosure после D203/D204 и уже завершённых Stage 2 outputs текущей wave. Сравнивать U только внутри 2JHN; соседние книги не являются evidence или repetition-template.

Различать:

- **R** — доказанное существенное повторение;
- **S** — сильное единичное evidence, сохраняемое без искусственного повтора;
- **NB** — адресное отрицательное/ограничивающее evidence;
- **NM** — материальное сходство, которое нельзя объединить.

Число записей и наличие R не предрешать. Каждая запись должна иметь русское название/функцию, входящие U/C/Q, loci/anchors и достаточный локальный текст, аргумент связи или несведения, альтернативу и границу. Все **2/2 U** получают явную disposition; все 2 C восстановимы через U; все 2 Q связаны и сохраняют OPEN / NOT VERIFIED. Дать полную матрицу U→R/S/NB/NM/отдельная disposition/C/Q с исходными judgments. Не менять Stage 1 judgments ради повторов и не считать перекрывающиеся U независимыми occurrences автоматически.

**Местный контроль:** U001 relation/source приветствия и U002 object-relation учительной максимы не объединять по одному упоминанию Сына. Допустимы два S или NM; R требует доказанной общей функции, которой Stage 1 сам по себе не установил.

Новый существенный locus или ошибка принятого U/C/source → отдельная датированная записка Lead; immutable inputs не переписывать. Внешние переводы, греческий, комментарии, эксперты и Verification/MV не активированы; L-RES OPEN.

Self-check и immutable readback. Handoff: **2JHN-D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead** с counts R/S/NB/NM, полным охватом U/C/Q, disclosure, новыми Q/corrections либо их отсутствием и пределами. Stage 3 только после ACCEPT.

Конфликт authority/нормы, source/exposure defect, старый key, перенос соседней схемы, изменение judgments без решения, неполная U/C/Q матрица или смешение namespace → STOP 2JHN → Lead. Stage 3–4, Verification/MV, synthesis, NT-T и закрытие не разрешены.


---

## 2JHN-D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead

**07.12.2026 (Europe/Tallinn).** Исполнено 2JHN-D008 / IP-001-D205. Создан [`rr-002_2JHN_Repetition_Stable_Evidence_Map.md`](./rr-002_2JHN_Repetition_Stable_Evidence_Map.md), commit `c1b08c25d88d88195d5754c180100f75cf7a4179`, blob `28b43cb91ea530332b809f1a6f37cdf98a131c20`.

- Охват: **2/2 U, 2/2 C, 2/2 Q**.
- Records: **R 0 / S 0 / NB 0 / NM 1**.
- Readback: 2 774 Unicode-символа, 3 926 UTF-8 bytes, 53 строки; один NM-record.
- Source-relation 1:3 и object-relation 1:9 сопоставлены, но не объединены в повтор действия; judgments не изменены.
- Все Q OPEN / NOT VERIFIED; новых loci/Q/corrections нет. 3JHN не использован как repeat-key.
- Stage 3/groups/Verification отсутствуют; STOP не сработал.

**Статус: SUBMITTED / NOT ACCEPTED. Ownership → Lead. Stage 3 не открыт.**


---

## 2JHN-D010 — Lead: ACCEPT полного Stage 2

**07.12.2026 (Europe/Tallinn). STAGE 2 ACCEPT / STAGE 3 NOT YET ASSIGNED.** Research Project Lead v0.1 / Package C проверил [2JHN-D009](#2jhn-d009--researcher-полный-stage-2-submitted--not-accepted--lead) и [rr-002](./rr-002_2JHN_Repetition_Stable_Evidence_Map.md), commit c1b08c25d88d88195d5754c180100f75cf7a4179, blob 28b43cb91ea530332b809f1a6f37cdf98a131c20.

**Review:** records **R 0 / S 0 / NB 0 / NM 1**; полный охват **2 U / 2 C / 2 Q**. Все U имеют явную Stage 2 disposition, все C восстановимы через U, все исходные Q связаны и остаются OPEN / NOT VERIFIED. Исходные Stage 1 judgments сохранены.

NM001 обоснованно не сводит source-relation 1:3 и object-relation 1:9 в повтор действия; два judgments и два Q сохранены раздельно.

Новых loci/Q/corrections, Stage 3 groups, межкнижного сравнения или Verification нет. Disclosure волны достаточно; переноса соседних records/схем не выявлено. Immutable readback и blob совпадают с D206. L-RES остаётся OPEN.

**Verdict: ACCEPT. RETURN не применяется. STOP не применяется.** rr-002 принят как Repetition / Stable Evidence map, не окончательная классификация или книжный вывод. Stage 3 возможен только по следующему отдельному назначению Lead в пределах IP-001-D198.


---

## 2JHN-D011 — Lead: полное назначение Researcher на Stage 3

**07.12.2026 (Europe/Tallinn). STAGE 3 AUTHORIZED / ASSIGNMENT ISSUED / NOT SUBMITTED.** Основание — Owner IP-001-D198, сводное решение Lead IP-001-D207 и местный Stage 2 ACCEPT [2JHN-D010](#2jhn-d010--lead-accept-полного-stage-2). Research Project Lead v0.1 / Package C; адресат Researcher v0.1; режим — Preliminary Research Groups только 2JHN.

**Immutable input:** принятый rr-002 из 2JHN-D010; R 0 / S 0 / NB 0 / NM 1; 2 U / 2 C / 2 Q. Принятые rr-001, rr-000, pinned source и readiness используются только для обратной трассировки. Соседние книги и их группы не являются evidence, group-template или основанием для объединения.

**Target:** Research/IP-001/Research/2JHN/rr-003_2JHN_Preliminary_Research_Groups.md. До работы датировать local Lock и раскрыть полную экспозицию после IP-001-D206/D207 и доступных Stage 3 outputs этой wave.

Построить только предварительные внутрикнижные research groups. Все Stage 2 records должны получить явную disposition: включён в одну или несколько названных групп с указанием функции либо сохранён отдельно с мотивированной причиной. Для каждой группы дать:

- русское название и ограниченное рабочее определение;
- критерии включения и исключения;
- точный состав records → U → C → loci/anchors и достаточное pinned evidence;
- доказанное сходство и существенные различия;
- ближайшие исключения и boundary evidence;
- субъект, время, речевую форму и тип evidence;
- сильнейшую альтернативу и предел вывода;
- влияние NB/NM и связанных Q;
- явный статус **PRELIMINARY / NOT VERIFIED**.

Дать полные матрицы records/U/C/Q → groups или separate disposition. Каждую исходную Q сохранить OPEN / NOT VERIFIED и включить в адресную future verification queue: приоритет, точное решение, которое требуется, затронутые groups/records/U/C/loci, возможное изменение результата, нужный ресурс CTX/LANG/TEXT и условие допустимого сохранения открытости. Новые Q допустимы только при материальной зависимости и не закрываются без разрешённого ресурса.

**Местный контроль:** NM001 должен быть явно размещён либо сохранён отдельно с мотивировкой; relation/source 1:3 нельзя сливать с object/abiding 1:9. Все 2 Q входят в verification queue.

Не менять Stage 1 judgments и Stage 2 records, не создавать межкнижный синтез, итоговую книжную классификацию, Verification/MV или NT-T. Существенная ошибка immutable input, новый locus или необходимость переписать record → отдельная датированная correction note Lead; silent rewrite запрещён. Внешние переводы, греческий текст, комментарии, эксперты и Verification не активированы; L-RES остаётся OPEN.

Self-check: полная disposition всех records/U/C/Q, доказательная трасса каждой группы и полная verification queue; затем immutable readback с commit/blob и counts. Handoff: **2JHN-D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead**. Self-check не является ACCEPT.

Конфликт authority/нормы, source/exposure defect, перенос соседней схемы, изменение immutable judgments/records без решения, неполная disposition или искусственная группа → сохранить evidence и STOP 2JHN → Lead. Stage 4, Verification/MV, synthesis, NT-T и книжное закрытие не разрешены.


---

## 2JHN-D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead

**09.12.2026 (Europe/Tallinn).** Исполнено 2JHN-D011 / IP-001-D208. Создан [`rr-003_2JHN_Preliminary_Research_Groups.md`](./rr-003_2JHN_Preliminary_Research_Groups.md), commit `e9f2643d38a927f110b8a8f3aca64b74d68e0cb0`, blob `79e380fccbc9d0e592dcd1817de15a1d44f0cc8d`.

- Groups: **0**; artificial group не создана.
- Полная disposition: **1/1 Stage 2 record; 2/2 U; 2/2 C; 2/2 Q**.
- 2JHN-NM001 сохранён отдельно: source-relation 1:3 и human/object-relation 1:9 не сведены по общей христологической лексике.
- Future verification queue: **2/2 Q OPEN / NOT VERIFIED**; L-RES OPEN.
- Readback: **3 399 Unicode-символов, 4 633 UTF-8 bytes, 53 строки**.
- Предыдущие книги и их Stage 3 outputs не использованы как evidence/group-template; judgments/record не менялись.
- Новых loci/Q/corrections нет; STOP-trigger не обнаружен.

**Статус: SUBMITTED / NOT ACCEPTED. Ownership → Lead для самостоятельного ACCEPT / RETURN / STOP. Snapshots и смысловой паспорт не создавались.**


---

## 2JHN-D013 — Lead: ACCEPT полного Stage 3

**09.12.2026 (Europe/Tallinn). STAGE 3 ACCEPT / NOT VERIFIED / BOOK NOT CLOSED.** Research Project Lead v0.1 / Package C проверил [2JHN-D012](#2jhn-d012--researcher-полный-stage-3-submitted--not-accepted--lead) и [rr-003](./rr-003_2JHN_Preliminary_Research_Groups.md), commit `e9f2643d38a927f110b8a8f3aca64b74d68e0cb0`, blob `79e380fccbc9d0e592dcd1817de15a1d44f0cc8d`.

Принят результат: **0 groups; NM001 preserved separately**; полная disposition **1/1 record, 2/2 U, 2/2 C, 2/2 Q**. 2JHN-NM001 корректно не превращён в группу: source/relation 1:3 и human/object relation 1:9 не слиты по общей христологической лексике.

Для положительных groups либо separate dispositions даны определение/функция, inclusion/exclusion или причина несведения, records→U→C→loci, pinned evidence, сходства/различия, subject/time/form/type, сильнейшая альтернатива, предел и Q-impact. Все положительные группы явно PRELIMINARY / NOT VERIFIED.

Future verification queue принята: **1 HIGH / 1 MEDIUM**; все исходные Q остаются OPEN / NOT VERIFIED, с точным disputed decision, затронутыми objects, возможным изменением, требуемым CTX/LANG/TEXT evidence и условием допустимой открытости. Judgments и Stage 2 records не изменены. Новых loci/Q/corrections, Stage 4, Verification/MV, synthesis, NT-T или книжного вывода нет; L-RES OPEN.

**Verdict: ACCEPT. RETURN и STOP не применяются.** Stage 0–3 2JHN приняты. Следующий разрешённый gate Lead — immutable snapshot и смысловой паспорт; Researcher остановлен.


---

## 2JHN-D014 — Lead: snapshot Stage 0–3 и смысловой паспорт закреплены

**09.12.2026 (Europe/Tallinn). SNAPSHOT PINNED / NOT VERIFIED / BOOK NOT CLOSED.** После [2JHN-D013](#2jhn-d013--lead-accept-полного-stage-3) создан самостоятельный immutable [snapshot и смысловой паспорт](./2JHN_Stage0-3_Snapshot_and_Semantic_Passport_2026-12-09.md), commit `e7cc22a3c524b1f82ad24d539ae3b734547d33c2`, blob `faf06034852ea9a0a15f7c1c785730b270fc0f93`.

Snapshot закрепляет точные source/rr-000/rr-001/rr-002/rr-003 pins, принятые границы, disposition и verification queue. Состав: 13 стихов; 2 C / 2 Q; 2 U; 1 NM record; 0 groups; 1 separate disposition; Q HIGH 1 / MEDIUM 1. Он не превращает preliminary groups или отдельные dispositions в verified actions и не закрывает L-RES.

**Статус:** 2JHN Stage 0–3 ACCEPT / SNAPSHOT PINNED; NOT VERIFIED / BOOK NOT CLOSED. Researcher остановлен. Следующий разрешённый шаг — единый package handoff Owner; Stage 4, Verification/MV, synthesis, NT-T и книжное закрытие не активированы.
