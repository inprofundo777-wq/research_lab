# JAS — журнал решений

## JAS-D001 — Lead: readiness Иакова принята до отбора

**20.12.2026 (Europe/Tallinn). READINESS ACCEPT / STAGE 0 CLOSED.**

Основание — IP-001-D223 и сдача IP-001-D224. Проверены exact immutable inputs:

- source `source_JAS_RST_2026-12-19.md`, commit `0685f3468efa5936b1401b91ba3819081b0d9df4`, blob `f4ffebf330e39ac1264cbab2e1e052541be37a90`;
- readiness `JAS-Readiness-2026-12-19.md`, commit `98813818186a822b7ee2148192097225403c2293`, blob `89986074942d5988c382bb7c76603dc441974834`.

Подтверждены 5/5 глав, 108/108 непрерывных стиховых строк, границы 1:1–5:20, полный immutable readback и раскрытая прежняя/внутриволновая exposure. Material old key, смешение namespace, усечение и STOP-основание не обнаружены.

**Решение:** ACCEPT. `C-SRC-JAS = CLOSED`; `C-EXP-JAS = CLOSED`; `C-SEQ-JAS = CLOSED`. Закрытие относится к readiness и пригодности входа к будущему Stage 0, а не к CTX/LANG/TEXT Verification или историко-печатному тождеству. `L-RES = OPEN`.

**Граница:** Stage 0 настоящим решением не разрешён. Researcher остановлен до отдельного пакетного полномочия.

---

## JAS-D002 — Lead: полное назначение Researcher на Stage 0

**20.12.2026 (Europe/Tallinn). STAGE 0 AUTHORIZED / ASSIGNED / NOT SUBMITTED.** Основание — Owner [IP-001-D226](../../DECISIONS.md#ip-001-d226--owner-разрешён-stage-0-wave-jas1pet1jhnheb) и единое назначение Lead [IP-001-D227](../../DECISIONS.md#ip-001-d227--lead-полное-единое-назначение-researcher-на-stage-0-wave-jas1pet1jhnheb). Researcher v0.1 / Package C; bounded Corpus Mapping. Вторичная роль не активирована.

### Pinned input и target

- source: `source_JAS_RST_2026-12-19.md`, commit `0685f3468efa5936b1401b91ba3819081b0d9df4`, blob `f4ffebf330e39ac1264cbab2e1e052541be37a90`;
- readiness/disclosure: `JAS-Readiness-2026-12-19.md`, commit `98813818186a822b7ee2148192097225403c2293`, blob `89986074942d5988c382bb7c76603dc441974834`;
- обязательный coverage: **5/5 глав, 108/108 стиховых строк, 1:1–5:20**;
- target: `Research/IP-001/Research/JAS/rr-000_JAS_Stage0_Corpus_Map.md`.

### Output Contract

1. До первого отбора датировать local Lock и раскрыть всю накопленную exposure, включая уже завершённые карты текущей волны.
2. Создать полный непрерывный verse ledger: каждый стих получает проверяемые словесные границы и локального кандидата либо мотивированный существенный non-selection.
3. Использовать только локальные `JAS-C…` и `JAS-Q…`. Каждый C содержит locus, связный контекст, точную цитату pinned RST, субъект, время, речевую/жанровую форму, action/role/relation/result, Criteria 1–5, основание и существенную неопределённость.
4. Q создаётся только при материальной зависимости и остаётся **OPEN / NOT VERIFIED** с конкурирующими вариантами, возможным влиянием и требуемой проверкой.
5. Сохранять сильные единичные, пограничные, отрицательные и ограничивающие случаи. Не выравнивать число C/Q с другими книгами.
6. Запрещены U, INCLUDE/BORDERLINE/CONTEXTUAL/EXCLUDE, R/S/NB/NM, группы, синтез, книжный вывод и внешняя Verification.
7. Различать Бога/Отца, Иисуса Христа и «Господа» там, где референт не установлен; человеческие увещания, молитва, пассивные конструкции, суд и пришествие не превращать автоматически в действие воскресшего Христа. Низкий или нулевой положительный результат допустим.
8. Полностью получить target обратно по immutable commit, подтвердить строковое равенство и записать следующий местный D003: **Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead**, с coverage, C/Q counts, readback, disclosure, неизвестным и STOP/его отсутствием.

Неполный ledger, смена source, material old key, неконтролируемая exposure, перенос evidence/IDs, смешение субъектов или времени, внешний предметный ресурс либо неполный readback → **STOP JAS → Lead**. Researcher самостоятельно PARTIAL STOP не объявляет.

**Граница:** Stage 1–4, Verification/MV, назначение оценщиков, межкнижный синтез, NT-T и книжное закрытие не разрешены. L-RES остаётся OPEN. **Ownership → Researcher → Lead.**

---

## JAS-D003 — Researcher: полный Stage 0 SUBMITTED / NOT ACCEPTED → Lead

**20.12.2026 (Europe/Tallinn).** Исполнено JAS-D002 / IP-001-D227.  
**Target:** [`rr-000_JAS_Stage0_Corpus_Map.md`](./rr-000_JAS_Stage0_Corpus_Map.md), commit `89a78fe8f7fe58e24b769abe629da68ab69bbde9`, blob `f26ca5f1b9fb545f803e0cef5889fe31979e89b4`.

- Coverage: **5/5 глав, 108/108 стихов**; полный ledger 1:1–5:20.
- Candidates: **8** (`JAS-C001–C008`).
- Questions: **6** (`JAS-Q001–Q006`), все **OPEN / NOT VERIFIED**.
- Полный immutable readback выполнен; строковое равенство подтверждено.
- Readiness/exposure и local Lock раскрыты; старые outputs и соседние книги не использованы как answer key.
- Неизвестное: референты «Господь»/«Судия», тип relation/action, время и агент пассивов сохранены через Q.
- STOP отсутствует; L-RES OPEN. Stage 1 не запускался.

**Статус:** SUBMITTED / NOT ACCEPTED. **Ownership → Lead** для отдельного ACCEPT / RETURN / STOP.

---

## JAS-D004 — Lead: Stage 0 Иакова ACCEPT

**20.12.2026 (Europe/Tallinn). STAGE 0 ACCEPT / STAGE 1 CLOSED.** Основание — местное назначение JAS-D002, сдача JAS-D003 и пакетный handoff IP-001-D228. Research Project Lead v0.1 / Package C; самостоятельный Stage 0 Output Contract review.

**Принятый immutable target:** [`rr-000_JAS_Stage0_Corpus_Map.md`](./rr-000_JAS_Stage0_Corpus_Map.md), commit `89a78fe8f7fe58e24b769abe629da68ab69bbde9`, blob `f26ca5f1b9fb545f803e0cef5889fe31979e89b4`.

Проверено:

- полный непрерывный ledger **5/5 глав, 108/108 стихов, 1:1–5:20**;
- каждая ledger-граница совпадает с pinned RST; пропусков, дублей, перестановок и усечения нет;
- **8 локальных C** и **6 локальных Q**; все C имеют locus/context/RST quote, subject, time, form, action/role/relation/result, Criteria 1–5 и uncertainty;
- 11 процитированных стиховых строк в candidate sections дословно совпадают с pinned source;
- все Q имеют competing variants, impact, required check и статус **OPEN / NOT VERIFIED**;
- Референты «Господь»/«Судия», relation/action, будущее время и агенты пассивов сохранены в шести OPEN Q; low-positive outcome не компенсирован переносом соседних корпусов.
- U, judgments, R/S/NB/NM, groups, synthesis, книжный вывод и внешняя Verification отсутствуют; immutable readback и строковое равенство подтверждены.

**Решение Lead: ACCEPT Stage 0.** RETURN, STOP и PARTIAL STOP не применяются. Это принятие corpus map, а не утверждение кандидатов как установленных действий. L-RES CTX/LANG/TEXT остаётся OPEN; книга NOT VERIFIED / NOT CLOSED.

**Граница:** Stage 1 настоящим решением не открыт. Ownership → project Lead для пакетной фиксации → Owner.

