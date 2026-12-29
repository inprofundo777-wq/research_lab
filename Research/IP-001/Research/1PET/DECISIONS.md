# 1PET — журнал решений

## 1PET-D001 — Lead: readiness 1 Петра принята до отбора

**20.12.2026 (Europe/Tallinn). READINESS ACCEPT / STAGE 0 CLOSED.**

Основание — IP-001-D223 и сдача IP-001-D224. Проверены exact immutable inputs:

- source `source_1PET_RST_2026-12-19.md`, commit `30e9f9f0539bcabab553e884dbb24d6ea544cd32`, blob `3cdf16d9b3588cbce5e57f672a95ef4af6ba72e5`;
- readiness `1PET-Readiness-2026-12-19.md`, commit `3be8ca56b4570893c240d4eaae970ea87b730e3b`, blob `468a2bc1da45f8cb3f763b8f5202d18af6d0c478`.

Подтверждены 5/5 глав, 105/105 непрерывных стиховых строк, границы 1:1–5:14, полный immutable readback. Exposure завершённого 2PET и предшествующего JAS раскрыта и не использована как evidence/answer key. Material old 1PET key, смешение namespace, усечение и STOP-основание не обнаружены.

**Решение:** ACCEPT. `C-SRC-1PET = CLOSED`; `C-EXP-1PET = CLOSED`; `C-SEQ-1PET = CLOSED`. Закрытие относится к readiness и пригодности входа к будущему Stage 0, а не к CTX/LANG/TEXT Verification или историко-печатному тождеству. `L-RES = OPEN`.

**Граница:** Stage 0 настоящим решением не разрешён. Researcher остановлен до отдельного пакетного полномочия.

---

## 1PET-D002 — Lead: полное назначение Researcher на Stage 0

**20.12.2026 (Europe/Tallinn). STAGE 0 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D226](../../DECISIONS.md#ip-001-d226--owner-разрешён-stage-0-wave-jas1pet1jhnheb) и единое назначение Lead [IP-001-D227](../../DECISIONS.md#ip-001-d227--lead-полное-единое-назначение-researcher-на-stage-0-wave-jas1pet1jhnheb). Researcher v0.1 / Package C; bounded Corpus Mapping. Вторичная роль не активирована.

### Pinned input и target

- source: `source_1PET_RST_2026-12-19.md`, commit `30e9f9f0539bcabab553e884dbb24d6ea544cd32`, blob `3cdf16d9b3588cbce5e57f672a95ef4af6ba72e5`;
- readiness/disclosure: `1PET-Readiness-2026-12-19.md`, commit `3be8ca56b4570893c240d4eaae970ea87b730e3b`, blob `468a2bc1da45f8cb3f763b8f5202d18af6d0c478`;
- обязательный coverage: **5/5 глав, 105/105 стиховых строк, 1:1–5:14**;
- target: `Research/IP-001/Research/1PET/rr-000_1PET_Stage0_Corpus_Map.md`.

### Output Contract

1. До первого отбора датировать local Lock и раскрыть всю накопленную exposure, включая уже завершённые карты текущей волны.
2. Создать полный непрерывный verse ledger: каждый стих получает проверяемые словесные границы и локального кандидата либо мотивированный существенный non-selection.
3. Использовать только локальные `1PET-C…` и `1PET-Q…`. Каждый C содержит locus, связный контекст, точную цитату pinned RST, субъект, время, речевую/жанровую форму, action/role/relation/result, Criteria 1–5, основание и существенную неопределённость.
4. Q создаётся только при материальной зависимости и остаётся **OPEN / NOT VERIFIED** с конкурирующими вариантами, возможным влиянием и требуемой проверкой.
5. Сохранять сильные единичные, пограничные, отрицательные и ограничивающие случаи. Не выравнивать число C/Q с другими книгами.
6. Запрещены U, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE, R/S/NB/NM, группы, синтез, книжный вывод и внешняя Verification.
7. Раскрыть JAS Stage 0 и прежнюю 2PET exposure, но не использовать их как evidence или карту loci. Различать действие Бога/Отца и Христа, прошлые страдания/воскресение, нынешнее действие и будущие события; пример, титул, пассив, благословение и результат не считать прямым действием без основания.
8. Полностью получить target обратно по immutable commit, подтвердить строковое равенство и записать следующий местный D003: **Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead**, с coverage, C/Q counts, readback, disclosure, неизвестным и STOP/его отсутствием.

Неполный ledger, смена source, material old key, неконтролируемая exposure, перенос evidence/IDs, смешение субъектов или времени, внешний предметный ресурс либо неполный readback → **STOP 1PET → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 1–4, Verification/MV, назначение оценщиков, межкнижный синтез, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1PET-D003 — Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead

**20.12.2026 (Europe/Tallinn).** Исполнено 1PET-D002 / IP-001-D227.  
**Target:** [`rr-000_1PET_Stage0_Corpus_Map.md`](./rr-000_1PET_Stage0_Corpus_Map.md), commit `df635ba7456b717b830166d3ab4f86c6f36309bb`, blob `1c7a3c0bcc5c0047d70877f03cf1ab0102af5334`.

- Coverage: **5/5 глав, 105/105 стихов**; полный ledger 1:1–5:14.
- Candidates: **14** (`1PET-C001–C014`).
- Questions: **11** (`1PET-Q001–Q011`), все **OPEN / NOT VERIFIED**.
- Полный immutable readback выполнен; строковое равенство подтверждено.
- JAS rr-000 и прежний 2PET раскрыты как exposure, но не использованы как evidence или answer key.
- Земные страдания/крест, воскресение/восхождение, нынешняя роль, будущее явление и субъекты Бога/Христа/Духа сохранены раздельно.
- STOP отсутствует; L-RES OPEN. Stage 1 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1PET-D004 — Lead: Stage 0 1 Петра ACCEPT

**20.12.2026 (Europe/Tallinn). STAGE 0 ACCEPT / STAGE 1 CLOSED.** Основание — местное назначение 1PET-D002, сдача 1PET-D003 и пакетный handoff IP-001-D228. Research Project Lead v0.1 / Package C; самостоятельный Stage 0 Output Contract review.

**Принятый immutable target:** [`rr-000_1PET_Stage0_Corpus_Map.md`](./rr-000_1PET_Stage0_Corpus_Map.md), commit `df635ba7456b717b830166d3ab4f86c6f36309bb`, blob `1c7a3c0bcc5c0047d70877f03cf1ab0102af5334`.

Проверено:

- полный непрерывный ledger **5/5 глав, 105/105 стихов, 1:1–5:14**;
- каждая ledger-граница совпадает с pinned RST; пропусков, дублей, перестановок и усечения нет;
- **14 локальных C** и **11 локальных Q**; все C имеют locus/context/RST quote, subject, time, form, action/role/relation/result, Criteria 1–5 и uncertainty;
- 26 процитированных стиховых строк в candidate sections дословно совпадают с pinned source;
- все Q имеют competing variants, impact, required check и статус **OPEN / NOT VERIFIED**;
- JAS rr-000 и прежний 2PET раскрыты без переноса loci/evidence; Бог/Христос/Дух, земные страдания, воскресение/восхождение, нынешняя роль и будущее явление сохранены раздельно.
- U, judgments, R/S/NB/NM, groups, synthesis, книжный вывод и внешняя Verification отсутствуют; immutable readback и строковое равенство подтверждены.

**Решение Lead: ACCEPT Stage 0.** RETURN, STOP и PARTIAL STOP не применяются. Это принятие corpus map, а не утверждение кандидатов как установленных действий. L-RES CTX/LANG/TEXT остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 1 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1PET-D005 — Lead: полное назначение Researcher на Stage 1

**21.12.2026 (Europe/Tallinn). STAGE 1 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D230](../../DECISIONS.md#ip-001-d230--owner-разрешён-stage-1-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D231](../../DECISIONS.md#ip-001-d231--lead-полное-единое-назначение-researcher-на-stage-1-wave-jas1pet1jhnheb) и местный Stage 0 ACCEPT 1PET-D004. Researcher v0.1 / Package C; bounded Primary Observation. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 0 input: [`rr-000_1PET_Stage0_Corpus_Map.md`](./rr-000_1PET_Stage0_Corpus_Map.md), commit `df635ba7456b717b830166d3ab4f86c6f36309bb`, blob `1c7a3c0bcc5c0047d70877f03cf1ab0102af5334`;
- обязательный вход: **14/14 C и 11/11 Q**;
- target: `Research/IP-001/Research/1PET/rr-001_1PET_Primary_Observations.md`.

### Primary Observation Output Contract

1. До первого judgment датировать local Lock и раскрыть Stage 0 review, уже завершённые rr-001 текущей волны и всю накопленную exposure. Абсолютную слепоту не заявлять.
2. Дать явную disposition каждого принятого C в одну или несколько самостоятельных U. Каждый U имеет локальный `1PET-U…`, обратную трассу к C/Q и точную pinned RST evidence.
3. Для каждого U записать: русское название; locus/context/quote; subject и attribution clarity; time; speech/genre form; action/role/relation/result; мотивированный **INCLUDE / BORDERLINE / CONTEXTUAL / EXCLUDE**; confidence; competing alternative; limitation; связанные OPEN Q.
4. Сохранить все 11 исходных Q с происхождением, competing variants, impact, required CTX/LANG/TEXT resource и статусом **OPEN / NOT VERIFIED**. Не изображать отсутствие ресурса как разрешение вопроса.
5. Один C может породить несколько U только при доказуемом различии propositions; перекрывающиеся формулировки не являются независимыми evidence автоматически. Число U и judgments заранее не выравнивать.
6. Не использовать JAS или 2PET как judgment-template. Различать Бога/Христа/Духа, pre-Ascension страдания, resurrection/ascension, current role/action и future event; 1PET-Q001–Q011 сохранить открытыми.
7. Не создавать R/S/NB/NM, preliminary groups, книжный или межкнижный вывод. Не менять rr-000/source и не добавлять новые loci/Q молча; обнаруженный material defect → STOP/RETURN Lead.
8. Выполнить полный self-check и immutable readback, затем записать местный **D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead** с C→U coverage, judgment counts, Q coverage, readback, disclosure, corrections/new loci/Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, старый key, перенос соседней схемы, изменение принятого C/Q без решения, неполная disposition, смешение namespace или невозможность полного Output Contract → **STOP 1PET → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 2–4, Verification/MV, R/S/NB/NM, groups, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1PET-D006 — Researcher: полный Stage 1 SUBMITTED / NOT ACCEPTED → Lead

**21.12.2026 (Europe/Tallinn).** Исполнено 1PET-D005 / IP-001-D231.  
**Target:** [`rr-001_1PET_Primary_Observations.md`](./rr-001_1PET_Primary_Observations.md), commit `c9ac046a3d9810b24b854c7307a36c35c3063f08`, blob `8272cf1d44233f5626cb63594df18039312a910d`.

- C disposition: **14/14**; Research Units: **14**.
- Judgments: **INCLUDE 1; BORDERLINE 8; CONTEXTUAL 4; EXCLUDE 1**.
- Questions: **11/11 OPEN / NOT VERIFIED**; C→U и U→C/Q/evidence trace проверены.
- Полный immutable readback выполнен; строковое равенство подтверждено.
- JAS rr-001 exposure раскрыта; внешние ресурсы, corrections rr-000/source, новые loci/Q и перенос judgments отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 2 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1PET-D007 — Lead: полный Stage 1 1 Петра ACCEPT

**21.12.2026 (Europe/Tallinn). STAGE 1 ACCEPT / STAGE 2 CLOSED.** Основание — 1PET-D005, сдача 1PET-D006 и пакетный handoff IP-001-D232. Research Project Lead v0.1 / Package C; самостоятельный Primary Observation Output Contract review.

**Принятый immutable target:** [`rr-001_1PET_Primary_Observations.md`](./rr-001_1PET_Primary_Observations.md), commit `c9ac046a3d9810b24b854c7307a36c35c3063f08`, blob `8272cf1d44233f5626cb63594df18039312a910d`.

Проверено:

- полная disposition **14/14 C → 14 U**; C→U table и U sections взаимно полны, namespace локален;
- judgments: **INCLUDE 1 / BORDERLINE 8 / CONTEXTUAL 4 / EXCLUDE 1**; table и unit-level judgments совпадают;
- каждый U имеет обратную трассу к C/Q и exact pinned RST, subject/attribution, time, speech form, action/role/relation/result, judgment, confidence, alternative и limitation;
- 26 процитированных стиховых строк дословно совпадают с pinned source;
- **11/11 исходных Q** сохранены **OPEN / NOT VERIFIED** с происхождением, competing variants, impact и required resource;
- JAS/2PET exposure не стала evidence или judgment-template; Бог/Христос/Дух, pre-Ascension, current role/action и future event сохранены раздельно.
- corrections rr-000/source, новые loci/Q, R/S/NB/NM, preliminary groups, synthesis, книжный вывод и внешняя Verification отсутствуют; immutable readback подтверждён.

**Решение Lead: ACCEPT Stage 1.** RETURN, STOP и PARTIAL STOP не применяются. Judgments остаются предварительными исследовательскими dispositions; ACCEPT не разрешает открытые Q и не является CTX/LANG/TEXT Verification. L-RES остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 2 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1PET-D008 — Lead: полное назначение Researcher на Stage 2

**21.12.2026 (Europe/Tallinn). STAGE 2 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D234](../../DECISIONS.md#ip-001-d234--owner-разрешён-stage-2-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D235](../../DECISIONS.md#ip-001-d235--lead-полное-единое-назначение-researcher-на-stage-2-wave-jas1pet1jhnheb) и местный Stage 1 ACCEPT 1PET-D007. Researcher v0.1 / Package C; bounded Repetition and Stable Evidence Mapping. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 1 input: [`rr-001_1PET_Primary_Observations.md`](./rr-001_1PET_Primary_Observations.md), commit `c9ac046a3d9810b24b854c7307a36c35c3063f08`, blob `8272cf1d44233f5626cb63594df18039312a910d`;
- обязательный вход: **14/14 U, 14/14 C, 11/11 Q**;
- target: `Research/IP-001/Research/1PET/rr-002_1PET_Repetition_Stable_Evidence_Map.md`.

### Stage 2 Output Contract

1. До сравнения датировать local Lock и раскрыть уже завершённые rr-002 текущей волны и всю накопленную exposure. Собственный rr-001 — единственный предметный input.
2. Сравнить U только внутри 1PET, без заранее заданного набора глаголов, групп или межкнижного шаблона. Различать:
   - **R** — доказанное существенное повторение;
   - **S** — сильное единичное evidence;
   - **NB** — адресное отрицательное/ограничивающее evidence;
   - **NM** — материальное сходство, которое нельзя объединить.
3. Каждая запись содержит локальный ID, русское название/функцию, входящие U/C/Q, loci/anchors и достаточный pinned text, аргумент связи или несведения, competing alternative и boundary/limitation.
4. Дать полную матрицу **14 U → R/S/NB/NM/отдельная disposition → 14 C / 11 Q** с исходными Stage 1 judgments. Ни один U, C или Q не теряется.
5. Не менять Stage 1 judgments ради повторов, не считать перекрывающиеся U независимыми occurrences автоматически и не выравнивать число records. Нулевая или малая численность R допустима; сила evidence не измеряется частотой.
6. Явление/слава/венец, страдания/крест, resurrection/ascension и current role нельзя сливать только по христологическому субъекту. 2PET не является repeat-key; будущие формулы требуют общей subject/time/function конфигурации, а не одного слова.
7. Все 11 Q сохраняются OPEN / NOT VERIFIED. Не проводить внешнюю Verification, не исправлять rr-001/rr-000/source и не добавлять loci/Q молча.
8. Выполнить полный self-check и immutable readback, затем записать местный **D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead** с counts R/S/NB/NM, полным охватом U/C/Q, disclosure, corrections/new Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, material old key, перенос соседней схемы, изменение judgments без решения, неполная U/C/Q matrix, смешение namespace или невозможность полного Output Contract → **STOP 1PET → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 3–4, Verification/MV, preliminary groups, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1PET-D009 — Researcher: полный Stage 2 SUBMITTED / NOT ACCEPTED → Lead

**21.12.2026 (Europe/Tallinn).** Исполнено 1PET-D008 / IP-001-D235.  
**Target:** [`rr-002_1PET_Repetition_Stable_Evidence_Map.md`](./rr-002_1PET_Repetition_Stable_Evidence_Map.md), commit `688f97613002513cf23cee2ef25f6fbf940bef3f`, blob `692ca141b1f6b55da0b3569d1f37d9ba72cc2324`.

- Coverage: **14/14 U; 14/14 C; 11/11 Q OPEN / NOT VERIFIED**.
- Records: **R 1; S 2; NB 2; NM 2**.
- Полная U→record→C/Q matrix и сохранение Stage 1 judgments подтверждены.
- Immutable readback PASS; строковое равенство подтверждено.
- JAS rr-002 exposure раскрыта; corrections, новые loci/Q и межкнижный record pool отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 3 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## 1PET-D010 — Lead: полный Stage 2 1 Петра ACCEPT

**22.12.2026 (Europe/Tallinn). STAGE 2 ACCEPT / STAGE 3 CLOSED.** Основание — 1PET-D008, сдача 1PET-D009 и пакетный handoff IP-001-D236. Research Project Lead v0.1 / Package C; самостоятельный Repetition and Stable Evidence Output Contract review.

**Принятый immutable target:** [`rr-002_1PET_Repetition_Stable_Evidence_Map.md`](./rr-002_1PET_Repetition_Stable_Evidence_Map.md), commit `688f97613002513cf23cee2ef25f6fbf940bef3f`, blob `692ca141b1f6b55da0b3569d1f37d9ba72cc2324`.

Проверено:

- полный охват **14/14 U, 14/14 C и 11/11 Q OPEN / NOT VERIFIED** через U→record→C/Q matrix;
- records: **R 1 / S 2 / NB 2 / NM 2**, всего 7; все records имеют U/C/Q, loci/anchors, pinned text, аргумент, competing alternative и boundary/limitation;
- исходные Stage 1 judgments сохранены во всех matrix rows без изменений;
- 28 процитированных стиховых строк дословно совпадают с pinned source;
- R земных страданий не превращён в поствознесенское действие; appearance/glory, Spirit, ascent/session и current role boundaries сохранены; 2PET не использован как repeat-key.
- соседние корпуса не стали repeat-key; corrections rr-000/rr-001/source, новые loci/Q, preliminary groups, synthesis и внешняя Verification отсутствуют; immutable readback подтверждён.

**Решение Lead: ACCEPT Stage 2.** RETURN, STOP и PARTIAL STOP не применяются. Records остаются предварительной внутрикнижной evidence map; ACCEPT не разрешает Q и не является CTX/LANG/TEXT Verification. L-RES остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 3 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

---

## 1PET-D011 — Lead: полное назначение Researcher на Stage 3

**22.12.2026 (Europe/Tallinn). STAGE 3 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D238](../../DECISIONS.md#ip-001-d238--owner-разрешён-stage-3-wave-jas1pet1jhnheb), единое назначение Lead [IP-001-D239](../../DECISIONS.md#ip-001-d239--lead-полное-единое-назначение-researcher-на-stage-3-wave-jas1pet1jhnheb) и местный Stage 2 ACCEPT 1PET-D010. Researcher v0.1 / Package C; bounded Preliminary Research Classification. Вторичная роль не активирована.

### Pinned input и target

- принятый Stage 2 input: [`rr-002_1PET_Repetition_Stable_Evidence_Map.md`](./rr-002_1PET_Repetition_Stable_Evidence_Map.md), commit `688f97613002513cf23cee2ef25f6fbf940bef3f`, blob `692ca141b1f6b55da0b3569d1f37d9ba72cc2324`;
- обязательный вход: **7 records: R 1 / S 2 / NB 2 / NM 2; 14 U / 14 C / 11 Q**;
- target: `Research/IP-001/Research/1PET/rr-003_1PET_Preliminary_Research_Groups.md`.

### Stage 3 Output Contract

1. До классификации датировать local Lock и раскрыть уже завершённые rr-003 текущей волны и всю накопленную exposure. Собственный rr-002 — единственный предметный input.
2. Создать только внутрикнижные `1PET-G001…`, каждый со статусом **PRELIMINARY / NOT VERIFIED**. Число групп не предрешать; отсутствие допустимой группы не исправлять ради симметрии.
3. Для каждой группы дать: русское название; operational definition; inclusion/exclusion; входящие records→U→C→loci→pinned evidence; similarities/differences; subject, time, speech/genre form и action/role/relation/result; competing explanation; влияние NB/NM/Q; пределы и unknown.
4. Дать явную disposition всех 7 Stage 2 records. Record может войти в группу, остаться отдельным strong/boundary/NM disposition или участвовать как ограничивающий evidence, но не исчезает и не дублируется как независимое occurrence без основания.
5. Сохранить исходные Stage 1 judgments и полную recoverability **14 U / 14 C / 11 Q**. Все Q остаются OPEN / NOT VERIFIED.
6. Создать адресную future verification queue для всех 11 Q: priority, disputed decision, competing alternatives, potential impact, required CTX/LANG/TEXT competence/resource и допустимый исход unresolved.
7. Земное страдание R001 не становится поствознесенской группой; appearance/glory/crown, Spirit-proclamation, ascent/session, judgment и current role сохраняют subject/time/type boundaries. 2PET не используется как classification key.
8. Не создавать межкнижные группы, synthesis, NT-T, Stage 4 или formal book conclusion. Не исправлять rr-002/rr-001/rr-000/source и не добавлять loci/Q молча.
9. Выполнить полный self-check и immutable readback, затем записать местный **D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead** с group/boundary counts, полной disposition records/U/C/Q, queue, readback, disclosure, corrections/new Q либо их отсутствием и STOP/его отсутствием.

Конфликт authority/нормы, source/exposure defect, material old key, перенос соседней классификации, изменение judgments/records без решения, неполная disposition или queue, смешение namespace либо невозможность полного Output Contract → **STOP 1PET → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 4, Verification/MV, capability/P0, назначение оценщиков, межкнижный synthesis, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## 1PET-D012 — Researcher: полный Stage 3 SUBMITTED / NOT ACCEPTED → Lead

**22.12.2026 (Europe/Tallinn).** Исполнено 1PET-D011 / IP-001-D239.  
**Target:** [`rr-003_1PET_Preliminary_Research_Groups.md`](./rr-003_1PET_Preliminary_Research_Groups.md), commit `ee39d13caf5993a877132f2dfbc5a4e04b30f02e`, blob `1a2cbaf630091920fb03db0157faf17c40d04598`.

- Stage 2 records: **7/7** получили disposition.
- Preliminary groups: **3**; separate strong/boundary/NM dispositions: **4**.
- Trace: **14/14 U; 14/14 C; 11/11 Q** recoverable.
- Future verification queue: **11/11 Q OPEN / NOT VERIFIED**.
- Immutable readback PASS; строковое равенство подтверждено.
- JAS rr-003 exposure раскрыта; corrections, новые loci/Q и межкнижная classification отсутствуют.
- STOP отсутствует; L-RES OPEN. Stage 4 и Verification не запускались.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.


## 1PET-D013 — Lead: Stage 3 ACCEPT

**Дата:** 2026-12-23  
**Роль:** Research Project Lead v0.1  
**Основание:** IP-001-D240 и immutable rr-003 commit `ee39d13caf5993a877132f2dfbc5a4e04b30f02e`, blob `1a2cbaf630091920fb03db0157faf17c40d04598`.

Проведён самостоятельный Stage 3 review 1PET. Проверены полнота disposition всех Stage 2 records, внутренняя связность preliminary groups, recoverability U/C/Q, сохранение альтернатив и ограничений, полнота future verification queue и границы текущего этапа.

**Решение: ACCEPT.**

- Stage 2 records: **7/7** получили явную disposition.
- Приняты как предварительные: **3 group(s)** и **4 separate disposition(s)**; всего **7**.
- Trace: **14/14 U; 14/14 C; 11/11 Q**.
- Future verification queue: **11/11 OPEN** — **9 HIGH, 2 MEDIUM**.
- Readback, ограничения, competing explanations и negative evidence сохранены; неподтверждённое не повышено до VERIFIED.
- Новые loci/Q, corrections, межкнижный синтез, Stage 4 и Verification не выполнялись.

RETURN и STOP не требуются. **L-RES остаётся OPEN. Статус материала: PRELIMINARY / NOT VERIFIED.**

Следующее действие: закрепить immutable Stage 0–3 snapshot и смысловой паспорт 1PET.


## 1PET-D014 — Lead: immutable Stage 0–3 snapshot и смысловой паспорт закреплены

**Дата:** 2026-12-23  
**Основание:** 1PET-D013 и IP-001-D241.

Создан [1PET Stage 0–3 Snapshot and Semantic Passport](./1PET_Stage0-3_Snapshot_and_Semantic_Passport_2026-12-23.md): commit `f225cbec84f5566928f946638179ecb8508cb761`, blob `f7675c37f6e5972570a9f69c9a066d20b1f010b3`.

Immutable readback подтверждает закреплённый паспорт и полную цепь source → rr-000 → rr-001 → rr-002 → rr-003. Статус материала остаётся **PRELIMINARY / NOT VERIFIED**; все Q OPEN; L-RES OPEN.

**Ownership → Lead** для общего package handoff Owner.


## 1PET-D015 — Lead: самостоятельная chat-first проба по IP-001-D272

**29.12.2026 (Europe/Tallinn). CHAT EVIDENCE PREPARED · 11/11 OPEN / NOT VERIFIED.** Lead сверил вход D014, шесть pin/readbacks, полный контроль 105/105 стихов и отдельную трассу Q001–Q011. После нормализации словесных расхождений с СИНОД 167 нет. Для 3:18–22 отдельно оставлены открытыми хронология проповеди, средства спасения и агент покорения. Точные страницы Jobes по этому locus и доступ к комментарию предстоит установить.

[Подготовительный отчёт](https://github.com/inprofundo777-wq/research_lab/blob/c0d5f8c1b7cf2f88946e01925c9c4c0ba1b4739a/Research/IP-001/Research/1PET/1PET_Chat-Evidence-Preparation-v0.1.md) · commit `c0d5f8c1b7cf2f88946e01925c9c4c0ba1b4739a` · blob `1e00480c36549b44c0ae27b3f084e6292afad502` · readback PASS. [Реестр задач](../../Reports/IP-001-JAS-1PET-External-Task-Register-v0.1.md). Передача Director — [IP-001-D273](../../DECISIONS.md#ip-001-d273--lead-пробы-jas-и-1pet-и-реестр-внешних-задач-переданы-director). Formal Verification и Stage 4 не открыты.

**Уточнение закрепления к D015.** Передаваемая по D273 редакция уточняет датировку цифрового контрольного издания и добавляет метаданные издателя. Содержательная диспозиция D015 сохранена. [Отчёт 1PET](https://github.com/inprofundo777-wq/research_lab/blob/d397bb58a6061a2ee58d837bd688f8541ee9f181/Research/IP-001/Research/1PET/1PET_Chat-Evidence-Preparation-v0.1.md) · commit `d397bb58a6061a2ee58d837bd688f8541ee9f181` · blob `ecfd7603c1a948271aedd7b3032acea2c7fa889b` · readback PASS.
