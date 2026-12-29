# 1JHN — журнал решений

## 1JHN-D001 — Lead: readiness 1 Иоанна принята до отбора

**20.12.2026 (Europe/Tallinn). READINESS ACCEPT / STAGE 0 CLOSED.**

Основание — IP-001-D223 и сдача IP-001-D224. Проверены exact immutable inputs:

- source `source_1JHN_RST_2026-12-19.md`, commit `e3fb06e3e74020fe9f297b331d34e98cf200e192`, blob `752b63635fc26ddfaac7ec3b0ea007fd4909a827`;
- readiness `1JHN-Readiness-2026-12-19.md`, commit `d426902f9b9385716971073b3bad46cdbfe33168`, blob `a66f4898b492bf844082e93f4ae336ea922818b1`.

Подтверждены 5/5 глав, 105/105 непрерывных стиховых строк, границы 1:1–5:21, полный immutable readback. Exposure завершённых 2JHN/3JHN, Евангелия Иоанна и предшествующих JAS/1PET раскрыта; loci и judgments не переносились. Material old 1JHN key, смешение namespace, усечение и STOP-основание не обнаружены.

**Решение:** ACCEPT. `C-SRC-1JHN = CLOSED`; `C-EXP-1JHN = CLOSED`; `C-SEQ-1JHN = CLOSED`. Закрытие относится к readiness и пригодности входа к будущему Stage 0, а не к CTX/LANG/TEXT Verification или историко-печатному тождеству. `L-RES = OPEN`.

**Граница:** Stage 0 настоящим решением не разрешён. Researcher остановлен до отдельного пакетного полномочия.

---

## 1JHN-D002 — Lead: полное назначение Researcher на Stage 0

**20.12.2026 (Europe/Tallinn). STAGE 0 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D226](../../DECISIONS.md#ip-001-d226--owner-разрешён-stage-0-wave-jas1pet1jhnheb) и единое назначение Lead [IP-001-D227](../../DECISIONS.md#ip-001-d227--lead-полное-единое-назначение-researcher-на-stage-0-wave-jas1pet1jhnheb). Researcher v0.1 / Package C; bounded Corpus Mapping. Вторичная роль не активирована.

### Pinned input и target

- source: `source_1JHN_RST_2026-12-19.md`, commit `e3fb06e3e74020fe9f297b331d34e98cf200e192`, blob `752b63635fc26ddfaac7ec3b0ea007fd4909a827`;
- readiness/disclosure: `1JHN-Readiness-2026-12-19.md`, commit `d426902f9b9385716971073b3bad46cdbfe33168`, blob `a66f4898b492bf844082e93f4ae336ea922818b1`;
- обязательный coverage: **5/5 глав, 105/105 стиховых строк, 1:1–5:21**;
- target: `Research/IP-001/Research/1JHN/rr-000_1JHN_Stage0_Corpus_Map.md`.

### Output Contract

1. До первого отбора датировать local Lock и раскрыть всю накопленную exposure, включая уже завершённые карты текущей волны.
2. Создать полный непрерывный verse ledger: каждый стих получает проверяемые словесные границы и локального кандидата либо мотивированный существенный non-selection.
3. Использовать только локальные `1JHN-C…` и `1JHN-Q…`. Каждый C содержит locus, связный контекст, точную цитату pinned RST, субъект, время, речевую/жанровую форму, action/role/relation/result, Criteria 1–5, основание и существенную неопределённость.
4. Q создаётся только при материальной зависимости и остаётся **OPEN / NOT VERIFIED** с конкурирующими вариантами, возможным влиянием и требуемой проверкой.
5. Сохранять сильные единичные, пограничные, отрицательные и ограничивающие случаи. Не выравнивать число C/Q с другими книгами.
6. Запрещены U, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE, R/S/NB/NM, группы, синтез, книжный вывод и внешняя Verification.
7. Раскрыть JAS/1PET Stage 0, завершённые 2JHN/3JHN и знакомство с Евангелием Иоанна, не перенося loci/judgments. Различать Отца и Сына, действие и отношение/сферу/результат; формулы пребывания, жизни, свидетельства, познания и рождения не считать действием Христа без установленного субъекта и времени.
8. Полностью получить target обратно по immutable commit, подтвердить строковое равенство и записать следующий местный D003: **Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead**, с coverage, C/Q counts, readback, disclosure, неизвестным и STOP/его отсутствием.

Неполный ledger, смена source, material old key, неконтролируемая exposure, перенос evidence/IDs, смешение субъектов или времени, внешний предметный ресурс либо неполный readback → **STOP 1JHN → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 1–4, Verification/MV, назначение оценщиков, межкнижный синтез, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1JHN-D003 — Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead

**20.12.2026 (Europe/Tallinn).** Исполнено 1JHN-D002 / IP-001-D227.  
**Target:** [`rr-000_1JHN_Stage0_Corpus_Map.md`](./rr-000_1JHN_Stage0_Corpus_Map.md), commit `3a00a2480f9e7b523f2d9090eaeb1e474475b51d`, blob `f2a91b6d08634860a3e88357e640f72a4d4a9c84`.

- Coverage: **5/5 глав, 105/105 стихов**; полный ledger 1:1–5:21.
- Candidates: **20** (`1JHN-C001–C020`).
- Questions: **13** (`1JHN-Q001–Q013`), все **OPEN / NOT VERIFIED**.
- Полный immutable readback выполнен; строковое равенство подтверждено.
- JAS/1PET rr-000, 2JHN/3JHN и Johannine exposure раскрыты, но не использованы как evidence или answer key.
- Отец/Бог, Сын/Христос, Дух, помазание, местоименные референты, действие, роль, отношение и результат сохранены раздельно.
- STOP отсутствует; L-RES OPEN. Stage 1 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1JHN-D004 — Lead: Stage 0 1 Иоанна ACCEPT

**20.12.2026 (Europe/Tallinn). STAGE 0 ACCEPT / STAGE 1 CLOSED.** Основание — местное назначение 1JHN-D002, сдача 1JHN-D003 и пакетный handoff IP-001-D228. Research Project Lead v0.1 / Package C; самостоятельный Stage 0 Output Contract review.

**Принятый immutable target:** [`rr-000_1JHN_Stage0_Corpus_Map.md`](./rr-000_1JHN_Stage0_Corpus_Map.md), commit `3a00a2480f9e7b523f2d9090eaeb1e474475b51d`, blob `f2a91b6d08634860a3e88357e640f72a4d4a9c84`.

Проверено:

- полный непрерывный ledger **5/5 глав, 105/105 стихов, 1:1–5:21**;
- каждая ledger-граница совпадает с pinned RST; пропусков, дублей, перестановок и усечения нет;
- **20 локальных C** и **13 локальных Q**; все C имеют locus/context/RST quote, subject, time, form, action/role/relation/result, Criteria 1–5 и uncertainty;
- 28 процитированных стиховых строк в candidate sections дословно совпадают с pinned source;
- все Q имеют competing variants, impact, required check и статус **OPEN / NOT VERIFIED**;
- JAS/1PET rr-000, 2JHN/3JHN и Johannine exposure раскрыты без переноса loci/judgments; Отец/Сын, relation/action, пребывание, жизнь, свидетельство и временные вопросы сохранены раздельно.
- U, judgments, R/S/NB/NM, groups, synthesis, книжный вывод и внешняя Verification отсутствуют; immutable readback и строковое равенство подтверждены.

**Решение Lead: ACCEPT Stage 0.** RETURN, STOP и PARTIAL STOP не применяются. Это принятие corpus map, а не утверждение кандидатов как установленных действий. L-RES CTX/LANG/TEXT остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 1 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1JHN-D005 — Lead: полное назначение Researcher на Stage 1

**21.12.2026 (Europe/Tallinn). STAGE 1 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D230](../../DECISIONS.md#ip-001-d230--owner-разрешён-stage-1-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D231](../../DECISIONS.md#ip-001-d231--lead-полное-единое-назначение-researcher-на-stage-1-wave-jas1pet1jhnheb) и местный Stage 0 ACCEPT 1JHN-D004. Researcher v0.1 / Package C; bounded Primary Observation. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 0 input: [`rr-000_1JHN_Stage0_Corpus_Map.md`](./rr-000_1JHN_Stage0_Corpus_Map.md), commit `3a00a2480f9e7b523f2d9090eaeb1e474475b51d`, blob `f2a91b6d08634860a3e88357e640f72a4d4a9c84`;
- обязательный вход: **20/20 C и 13/13 Q**;
- target: `Research/IP-001/Research/1JHN/rr-001_1JHN_Primary_Observations.md`.

### Primary Observation Output Contract

1. До первого judgment датировать local Lock и раскрыть Stage 0 review, уже завершённые rr-001 текущей волны и всю накопленную exposure. Абсолютную слепоту не заявлять.
2. Дать явную disposition каждого принятого C в одну или несколько самостоятельных U. Каждый U имеет локальный `1JHN-U…`, обратную трассу к C/Q и точную pinned RST evidence.
3. Для каждого U записать: русское название; locus/context/quote; subject и attribution clarity; time; speech/genre form; action/role/relation/result; мотивированный **INCLUDE / BORDERLINE / CONTEXTUAL / EXCLUDE**; confidence; competing alternative; limitation; связанные OPEN Q.
4. Сохранить все 13 исходных Q с происхождением, competing variants, impact, required CTX/LANG/TEXT resource и статусом **OPEN / NOT VERIFIED**. Не изображать отсутствие ресурса как разрешение вопроса.
5. Один C может породить несколько U только при доказуемом различии propositions; перекрывающиеся формулировки не являются независимыми evidence автоматически. Число U и judgments заранее не выравнивать.
6. Не использовать Евангелие Иоанна, 2JHN/3JHN или JAS/1PET как answer key. Различать Отца/Сына, action/relation/result, пребывание, жизнь, свидетельство и temporal scope; 1JHN-Q001–Q013 сохранить открытыми.
7. Не создавать R/S/NB/NM, preliminary groups, книжный или межкнижный вывод. Не менять rr-000/source и не добавлять новые loci/Q молча; обнаруженный material defect → STOP/RETURN Lead.
8. Выполнить полный self-check и immutable readback, затем записать местный **D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead** с C→U coverage, judgment counts, Q coverage, readback, disclosure, corrections/new loci/Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, старый key, перенос соседней схемы, изменение принятого C/Q без решения, неполная disposition, смешение namespace или невозможность полного Output Contract → **STOP 1JHN → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 2–4, Verification/MV, R/S/NB/NM, groups, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1JHN-D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead

**21.12.2026 (Europe/Tallinn).** Исполнено 1JHN-D005 / IP-001-D231.  
**Target:** [`rr-001_1JHN_Primary_Observations.md`](./rr-001_1JHN_Primary_Observations.md), commit `2c9eb039cf403f49096dc7d6484b8141d6f268cb`, blob `5aead5ced2cb0a459dfce50e89672ef8af650a93`.

- C disposition: **20/20**; Research Units: **20**.
- Judgments: **INCLUDE 0; BORDERLINE 14; CONTEXTUAL 3; EXCLUDE 3**.
- Questions: **13/13 OPEN / NOT VERIFIED**; C→U и U→C/Q/evidence trace проверены.
- Полный immutable readback выполнен; строковое равенство подтверждено.
- JAS/1PET rr-001 exposure раскрыта; внешние ресурсы, corrections rr-000/source, новые loci/Q и перенос judgments отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 2 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1JHN-D007 — Lead: полный Stage 1 1 Иоанна ACCEPT

**21.12.2026 (Europe/Tallinn). STAGE 1 ACCEPT / STAGE 2 CLOSED.** Основание — 1JHN-D005, сдача 1JHN-D006 и пакетный handoff IP-001-D232. Research Project Lead v0.1 / Package C; самостоятельный Primary Observation Output Contract review.

**Принятый immutable target:** [`rr-001_1JHN_Primary_Observations.md`](./rr-001_1JHN_Primary_Observations.md), commit `2c9eb039cf403f49096dc7d6484b8141d6f268cb`, blob `5aead5ced2cb0a459dfce50e89672ef8af650a93`.

Проверено:

- полная disposition **20/20 C → 20 U**; C→U table и U sections взаимно полны, namespace локален;
- judgments: **INCLUDE 0 / BORDERLINE 14 / CONTEXTUAL 3 / EXCLUDE 3**; table и unit-level judgments совпадают;
- каждый U имеет обратную трассу к C/Q и exact pinned RST, subject/attribution, time, speech form, action/role/relation/result, judgment, confidence, alternative и limitation;
- 28 процитированных стиховых строк дословно совпадают с pinned source;
- **13/13 исходных Q** сохранены **OPEN / NOT VERIFIED** с происхождением, competing variants, impact и required resource;
- Johannine exposure не стала answer key; Отец/Сын, relation/action/result, пребывание, жизнь, свидетельство и temporal scope сохранены раздельно.
- corrections rr-000/source, новые loci/Q, R/S/NB/NM, preliminary groups, synthesis, книжный вывод и внешняя Verification отсутствуют; immutable readback подтверждён.

**Решение Lead: ACCEPT Stage 1.** RETURN, STOP и PARTIAL STOP не применяются. Judgments остаются предварительными исследовательскими dispositions; ACCEPT не разрешает открытые Q и не является CTX/LANG/TEXT Verification. L-RES остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 2 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1JHN-D008 — Lead: полное назначение Researcher на Stage 2

**21.12.2026 (Europe/Tallinn). STAGE 2 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D234](../../DECISIONS.md#ip-001-d234--owner-разрешён-stage-2-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D235](../../DECISIONS.md#ip-001-d235--lead-полное-единое-назначение-researcher-на-stage-2-wave-jas1pet1jhnheb) и местный Stage 1 ACCEPT 1JHN-D007. Researcher v0.1 / Package C; bounded Repetition and Stable Evidence Mapping. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 1 input: [`rr-001_1JHN_Primary_Observations.md`](./rr-001_1JHN_Primary_Observations.md), commit `2c9eb039cf403f49096dc7d6484b8141d6f268cb`, blob `5aead5ced2cb0a459dfce50e89672ef8af650a93`;
- обязательный вход: **20/20 U, 20/20 C, 13/13 Q**;
- target: `Research/IP-001/Research/1JHN/rr-002_1JHN_Repetition_Stable_Evidence_Map.md`.

### Stage 2 Output Contract

1. До сравнения датировать local Lock и раскрыть уже завершённые rr-002 текущей волны и всю накопленную exposure. Собственный rr-001 — единственный предметный input.
2. Сравнить U только внутри 1JHN, без заранее заданного набора глаголов, групп или межкнижного шаблона. Различать:
   - **R** — доказанное существенное повторение;
   - **S** — сильное единичное evidence;
   - **NB** — адресное отрицательное/ограничивающее evidence;
   - **NM** — материальное сходство, которое нельзя объединить.
3. Каждая запись содержит локальный ID, русское название/функцию, входящие U/C/Q, loci/anchors и достаточный pinned text, аргумент связи или несведения, competing alternative и boundary/limitation.
4. Дать полную матрицу **20 U → R/S/NB/NM/отдельная disposition → 20 C / 13 Q** с исходными Stage 1 judgments. Ни один U, C или Q не теряется.
5. Не менять Stage 1 judgments ради повторов, не считать перекрывающиеся U независимыми occurrences автоматически и не выравнивать число records. Нулевая или малая численность R допустима; сила evidence не измеряется частотой.
6. Повторяемость местоимений, пребывания, жизни, свидетельства, помазания или явления не доказывает общий субъект/действие. Отец/Сын, relation/action/result и temporal scope сохраняются; Gospel/2JHN/3JHN не являются repeat-key.
7. Все 13 Q сохраняются OPEN / NOT VERIFIED. Не проводить внешнюю Verification, не исправлять rr-001/rr-000/source и не добавлять loci/Q молча.
8. Выполнить полный self-check и immutable readback, затем записать местный **D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead** с counts R/S/NB/NM, полным охватом U/C/Q, disclosure, corrections/new Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, material old key, перенос соседней схемы, изменение judgments без решения, неполная U/C/Q matrix, смешение namespace или невозможность полного Output Contract → **STOP 1JHN → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 3–4, Verification/MV, preliminary groups, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1JHN-D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead

**21.12.2026 (Europe/Tallinn).** Исполнено 1JHN-D008 / IP-001-D235.  
**Target:** [`rr-002_1JHN_Repetition_Stable_Evidence_Map.md`](./rr-002_1JHN_Repetition_Stable_Evidence_Map.md), commit `52beaf9ca68803fc24caf5e0c5d34fe480d05660`, blob `8cbf025520551fd4bedb06dcca1cff59ad253efa`.

- Coverage: **20/20 U; 20/20 C; 13/13 Q OPEN / NOT VERIFIED**.
- Records: **R 1; S 5; NB 4; NM 3**.
- Полная U→record→C/Q matrix и сохранение Stage 1 judgments подтверждены.
- Immutable readback PASS; строковое равенство подтверждено.
- JAS/1PET rr-002 exposure раскрыта; corrections, новые loci/Q и межкнижный record pool отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 3 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1JHN-D010 — Lead: полный Stage 2 1 Иоанна ACCEPT

**22.12.2026 (Europe/Tallinn). STAGE 2 ACCEPT / STAGE 3 CLOSED.** Основание — 1JHN-D008, сдача 1JHN-D009 и пакетный handoff IP-001-D236. Research Project Lead v0.1 / Package C; самостоятельный Repetition and Stable Evidence Output Contract review.

**Принятый immutable target:** [`rr-002_1JHN_Repetition_Stable_Evidence_Map.md`](./rr-002_1JHN_Repetition_Stable_Evidence_Map.md), commit `52beaf9ca68803fc24caf5e0c5d34fe480d05660`, blob `8cbf025520551fd4bedb06dcca1cff59ad253efa`.

Проверено:

- полный охват **20/20 U, 20/20 C и 13/13 Q OPEN / NOT VERIFIED** через U→record→C/Q matrix;
- records: **R 1 / S 5 / NB 4 / NM 3**, всего 13; все records имеют U/C/Q, loci/anchors, pinned text, аргумент, competing alternative и boundary/limitation;
- исходные Stage 1 judgments сохранены во всех matrix rows без изменений;
- 28 процитированных стиховых строк дословно совпадают с pinned source;
- Повтор земного явления, единичные current/future loci, relation boundaries и несводимые pronoun/anointing/abiding similarities сохранены без переноса Johannine answer key.
- соседние корпуса не стали repeat-key; corrections rr-000/rr-001/source, новые loci/Q, preliminary groups, synthesis и внешняя Verification отсутствуют; immutable readback подтверждён.

**Решение Lead: ACCEPT Stage 2.** RETURN, STOP и PARTIAL STOP не применяются. Records остаются предварительной внутрикнижной evidence map; ACCEPT не разрешает Q и не является CTX/LANG/TEXT Verification. L-RES остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 3 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1JHN-D011 — Lead: полное назначение Researcher на Stage 3

**22.12.2026 (Europe/Tallinn). STAGE 3 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D238](../../DECISIONS.md#ip-001-d238--owner-разрешён-stage-3-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D239](../../DECISIONS.md#ip-001-d239--lead-полное-единое-назначение-researcher-на-stage-3-wave-jas1pet1jhnheb) и местный Stage 2 ACCEPT 1JHN-D010. Researcher v0.1 / Package C; bounded Preliminary Research Classification. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 2 input: [`rr-002_1JHN_Repetition_Stable_Evidence_Map.md`](./rr-002_1JHN_Repetition_Stable_Evidence_Map.md), commit `52beaf9ca68803fc24caf5e0c5d34fe480d05660`, blob `8cbf025520551fd4bedb06dcca1cff59ad253efa`;
- обязательный вход: **13 records: R 1 / S 5 / NB 4 / NM 3; 20 U / 20 C / 13 Q**;
- target: `Research/IP-001/Research/1JHN/rr-003_1JHN_Preliminary_Research_Groups.md`.

### Stage 3 Output Contract

1. До классификации датировать local Lock и раскрыть уже завершённые rr-003 текущей волны и всю накопленную exposure. Собственный rr-002 — единственный предметный input.
2. Создать только внутрикнижные `1JHN-G001…`, каждый со статусом **PRELIMINARY / NOT VERIFIED**. Число групп не предрешать; отсутствие допустимой группы не исправлять ради симметрии.
3. Для каждой группы дать: русское название; operational definition; inclusion/exclusion; входящие records→U→C→loci→pinned evidence; similarities/differences; subject, time, speech/genre form и action/role/relation/result; competing explanation; влияние NB/NM/Q; пределы и unknown.
4. Дать явную disposition всех 13 Stage 2 records. Record может войти в группу, остаться отдельным strong/boundary/NM disposition или участвовать как ограничивающий evidence, но не исчезает и не дублируется как независимое occurrence без основания.
5. Сохранить исходные Stage 1 judgments и полную recoverability **20 U / 20 C / 13 Q**. Все Q остаются OPEN / NOT VERIFIED.
6. Создать адресную future verification queue для всех 13 Q: priority, disputed decision, competing alternatives, potential impact, required CTX/LANG/TEXT competence/resource и допустимый исход unresolved.
7. Не объединять pronoun, abiding, anointing, life, witness, prayer и appearance без общей субъектно-временной конфигурации. R001 земного явления сохраняет EXCLUDE boundary; Gospel/2JHN/3JHN не являются classification key.
8. Не создавать межкнижные группы, synthesis, NT-T, Stage 4 или formal book conclusion. Не исправлять rr-002/rr-001/rr-000/source и не добавлять loci/Q молча.
9. Выполнить полный self-check и immutable readback, затем записать местный **D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead** с group/boundary counts, полной disposition records/U/C/Q, queue, readback, disclosure, corrections/new Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, material old key, перенос соседней классификации, изменение judgments/records без решения, неполная disposition или queue, смешение namespace либо невозможность полного Output Contract → **STOP 1JHN → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 4, Verification/MV, capability/P0, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1JHN-D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead

**22.12.2026 (Europe/Tallinn).** Исполнено 1JHN-D011 / IP-001-D239.  
**Target:** [`rr-003_1JHN_Preliminary_Research_Groups.md`](./rr-003_1JHN_Preliminary_Research_Groups.md), commit `8fd5ab21b54f7c06e181422abdac000055f6b63b`, blob `074e7455a4a34b554b097513c08e35c0ea2bd966`.

- Stage 2 records: **13/13** получили disposition.
- Preliminary groups: **5**; separate strong/boundary/NM dispositions: **8**.
- Trace: **20/20 U; 20/20 C; 13/13 Q** recoverable.
- Future verification queue: **13/13 Q OPEN / NOT VERIFIED**.
- Immutable readback PASS; строковое равенство подтверждено.
- JAS/1PET rr-003 exposure раскрыта; corrections, новые loci/Q и межкнижная classification отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 4 и Verification не запускались.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.


## 1JHN-D013 — Lead: Stage 3 ACCEPT

**Дата:** 2026-12-23  
**Роль:** Research Project Lead v0.1  
**Основание:** IP-001-D240 и immutable rr-003 commit `8fd5ab21b54f7c06e181422abdac000055f6b63b`, blob `074e7455a4a34b554b097513c08e35c0ea2bd966`.

Проведён самостоятельный Stage 3 review 1JHN. Проверены полнота disposition всех Stage 2 records, внутренняя связность preliminary groups, recoverability U/C/Q, сохранение альтернатив и ограничений, полнота future verification queue и границы текущего этапа.

**Решение: ACCEPT.**

- Stage 2 records: **13/13** получили явную disposition.
- Приняты как предварительные: **5 group(s)** и **8 separate disposition(s)**; всего **13**.
- Trace: **20/20 U; 20/20 C; 13/13 Q**.
- Future verification queue: **13/13 OPEN** — **9 HIGH, 4 MEDIUM**.
- Readback, ограничения, competing explanations и negative evidence сохранены; неподтверждённое не повышено до VERIFIED.
- Новые loci/Q, corrections, межкнижный синтез, Stage 4 и Verification не выполнялись.

RETURN и STOP не требуются. **L-RES остаётся OPEN. Статус материала: PRELIMINARY / NOT VERIFIED.**

Следующее действие: закрепить immutable Stage 0–3 snapshot и смысловой паспорт 1JHN.


## 1JHN-D014 — Lead: immutable Stage 0–3 snapshot и смысловой паспорт закреплены

**Дата:** 2026-12-23  
**Основание:** 1JHN-D013 и IP-001-D241.

Создан [1JHN Stage 0–3 Snapshot and Semantic Passport](./1JHN_Stage0-3_Snapshot_and_Semantic_Passport_2026-12-23.md): commit `28a508b2d6a14e78b7d1d6b4245c544e6f1312df`, blob `8205b1c7c8bf96126964f36fd66fca89373e5537`.

Immutable readback подтверждает закреплённый паспорт и полную цепь source → rr-000 → rr-001 → rr-002 → rr-003. Статус материала остаётся **PRELIMINARY / NOT VERIFIED**; все Q OPEN; L-RES OPEN.

**Ownership → Lead** для общего package handoff Owner.


## 1JHN-D015 — Lead: назначение Researcher на ограниченную пробу D275

**29.12.2026 (Europe/Tallinn).** Researcher v0.1 / Package C, Scoped Active bounded textual probe, 1JHN only. Основание IP-001-D275, D262, Output Contract D263. Q001–Q013 OPEN / NOT VERIFIED. Все шесть входов прочитаны по указанным версиям, совпадение blob PASS.

| Вход | Commit | Blob |
|---|---|---|
| [source_1JHN_RST_2026-12-19.md](https://github.com/inprofundo777-wq/research_lab/blob/e3fb06e3e74020fe9f297b331d34e98cf200e192/Research/IP-001/Research/1JHN/source_1JHN_RST_2026-12-19.md) | `e3fb06e3e74020fe9f297b331d34e98cf200e192` | `752b63635fc26ddfaac7ec3b0ea007fd4909a827` |
| [rr-000_1JHN_Stage0_Corpus_Map.md](https://github.com/inprofundo777-wq/research_lab/blob/3a00a2480f9e7b523f2d9090eaeb1e474475b51d/Research/IP-001/Research/1JHN/rr-000_1JHN_Stage0_Corpus_Map.md) | `3a00a2480f9e7b523f2d9090eaeb1e474475b51d` | `f2a91b6d08634860a3e88357e640f72a4d4a9c84` |
| [rr-001_1JHN_Primary_Observations.md](https://github.com/inprofundo777-wq/research_lab/blob/2c9eb039cf403f49096dc7d6484b8141d6f268cb/Research/IP-001/Research/1JHN/rr-001_1JHN_Primary_Observations.md) | `2c9eb039cf403f49096dc7d6484b8141d6f268cb` | `5aead5ced2cb0a459dfce50e89672ef8af650a93` |
| [rr-002_1JHN_Repetition_Stable_Evidence_Map.md](https://github.com/inprofundo777-wq/research_lab/blob/52beaf9ca68803fc24caf5e0c5d34fe480d05660/Research/IP-001/Research/1JHN/rr-002_1JHN_Repetition_Stable_Evidence_Map.md) | `52beaf9ca68803fc24caf5e0c5d34fe480d05660` | `8cbf025520551fd4bedb06dcca1cff59ad253efa` |
| [rr-003_1JHN_Preliminary_Research_Groups.md](https://github.com/inprofundo777-wq/research_lab/blob/8fd5ab21b54f7c06e181422abdac000055f6b63b/Research/IP-001/Research/1JHN/rr-003_1JHN_Preliminary_Research_Groups.md) | `8fd5ab21b54f7c06e181422abdac000055f6b63b` | `074e7455a4a34b554b097513c08e35c0ea2bd966` |
| [1JHN_Stage0-3_Snapshot_and_Semantic_Passport_2026-12-23.md](https://github.com/inprofundo777-wq/research_lab/blob/28a508b2d6a14e78b7d1d6b4245c544e6f1312df/Research/IP-001/Research/1JHN/1JHN_Stage0-3_Snapshot_and_Semantic_Passport_2026-12-23.md) | `28a508b2d6a14e78b7d1d6b4245c544e6f1312df` | `8205b1c7c8bf96126964f36fd66fca89373e5537` |

**Доступ и disclosure.** Закреплённый источник полон 105/105. Lead прочёл принятые стадии и D275; выводы прежних стадий и соседние пробы доступны как экспозиция. Исполнителю раскрыть фактически просмотренное и прежнее знакомство с выводами, независимость не заявлять. Доступ СИНОД 167 и NA28 подтверждён на главе 1; до локальных суждений проверить доступ ко всем нужным главам. Каталог Brown RL-LIT-004 подтверждает библиографию; страницы и экземпляр требуют отдельного readback Lead/исполнителя.

**Выход.** В `1JHN_Chat-Evidence-Preparation-v0.1.md` сверить все 105 стихов против именованного контроля, указать различия и provenance; по 13 Q из D275 и rr-003 дать U/C/G/NM, ближайший греческий контекст, референт, действие/роль/отношение/результат, время, сильнейшую альтернативу и решающее свидетельство. Отдельно отметить пределы Brown и нужду в аппарате по конкретному варианту. При существенном дефекте источника STOP с остатком → Lead. Lead оформляет реестр 13 задач, отдельную диспозицию и handoff Director. HEB, внешние обращения, приобретения, Verification, Stage 4 и закрытие вне назначения.


## 1JHN-D016 — Lead: самостоятельная chat-first проба по IP-001-D275

**29.12.2026 (Europe/Tallinn). CHAT EVIDENCE PREPARED · 13/13 OPEN / NOT VERIFIED.** По D015 сверены шесть закреплённых входов, раскрытие экспозиции, 105/105 стихов против СИНОД 167, основной текст NA28 и все 13 раздельных трасс Q. После нормализации 103/105 совпадений; расхождения 2:1 и 5:3 указаны в отчёте. Lead прочёл страницы Brown RL-LIT-004 по вопросам; доступ к критическому аппарату остаётся отдельной задачей при зависимости.

[Подготовительная проба 1JHN](https://github.com/inprofundo777-wq/research_lab/blob/093613253582b821787883f073dc2dbe7c8b07f7/Research/IP-001/Research/1JHN/1JHN_Chat-Evidence-Preparation-v0.1.md) · commit `093613253582b821787883f073dc2dbe7c8b07f7` · blob `c6b98ff32909b417ee67c56708649fc1fa1c71b0` · readback PASS. [Реестр 13 задач](https://github.com/inprofundo777-wq/research_lab/blob/5fd98f1066f7dd923e37cf07c4f8ac88aca2ddfc/Research/IP-001/Reports/IP-001-1JHN-External-Task-Register-v0.1.md) · commit `5fd98f1066f7dd923e37cf07c4f8ac88aca2ddfc` · blob `2f6917978a5ba9dc5de41fe8055f53ea5b9eb434`. Передача Director — [IP-001-D276](../../DECISIONS.md#ip-001-d276--lead-проба-1jhn-и-реестр-внешних-задач-переданы-director). Formal Verification и Stage 4 не открыты.
