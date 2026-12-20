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

