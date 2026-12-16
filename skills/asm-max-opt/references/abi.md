# ABI-предусловия корректности

Открывать перед генерацией или аудитом ассемблера. Блокирующие пункты —
без выполнения код не выпускается.

## x86-64 System V (Linux, BSD, macOS)

- `%rsp` выровнен на **16 байт прямо перед `call`** (не после). Ошибка ->
  segfault на `movaps`/`movdqa` в callee.
- Красная зона 128 байт ниже `%rsp` — только Linux/BSD/macOS.
  **На Windows красной зоны нет.**
- Аргументы: `rdi, rsi, rdx, rcx, r8, r9`; возврат — `rax, rdx`.
- Callee-saved: `rbx, rbp, r12–r15`.
- `XMM0–XMM15` — caller-saved.
- Для AVX: `vmovaps`/`vmovapd`/`vmovdqa` требуют выравнивания на 32 B
  при 256-битном доступе и на 64 B при 512-битном (если поддерживается).
  У обычных VEX-операций с памятью (`vaddps ymm, ymm, m256`) требования
  к выравниванию нет; явно выровненные перемещения — исключение.

## x86-64 Windows

- **Shadow space 32 B** резервирует вызывающий (обязательно).
- Callee-saved: `rbx, rbp, rdi, rsi, r12–r15` (в отличие от SysV).
- **`XMM6–XMM15` — callee-saved** (в SysV — caller-saved).
- Аргументы: `rcx, rdx, r8, r9`; возврат — `rax`, `XMM0`.
- Красной зоны нет.
- `%rsp` выровнен на 16 B перед `call`.

## ARM64 AAPCS64 (базовый)

- Callee-saved: **`x19–x28`**; `x29` — frame pointer, `x30` — link register.
- Предпочитать `LDP/STP` одиночным `LDR/STR`.
- NEON: избегать частичных векторных записей; использовать `Q`-регистры.
- Apple M-series: кэш-линия **128 B** (не 64) — важно для padding.
- Базовый AAPCS64 сохраняет только младшие 64 бита `Z8–Z15`; все
  predicate-регистры (`P0–P15`) — caller-saved (могут быть затёрты).

## ARM64 SVE PCS (вариант AAPCS64 для SVE-функций)

Если функция принимает или возвращает в регистрах SVE-векторы или
predicate-аргументы/результаты, действует **SVE PCS** — вариант AAPCS64.
Само использование SVE внутри обычной функции не меняет её ABI.

- Callee-saved: **`Z8–Z23`** (полностью, на всю SVE-ширину) и **`P4–P15`**
  (все predicate-регистры в этом диапазоне). `P4–P11` — подмножество,
  не полный диапазон. Источник: [Arm AAPCS64, 2026Q3, §5.1.3–5.1.4][aapcs64].
- В базовом AAPCS64 сохраняются только младшие 64 бита `Z8–Z15`, а
  `P0–P15` могут быть затёрты. SVE PCS совместим с обычными функциями.
- SVE-регистры сохраняются по смещению, **зависящему от VL** (vector length),
  а обычные регистры — по константному смещению.
- `Z16–Z23` полностью затираются базовым AAPCS64; в историческом GCC-патче
  для них frame-информация не эмитится.
- Атрибут `aarch64_vector_pcs` **нельзя применять к самой SVE-функции**
  (GCC выдаёт ошибку). Это не означает несовместимость вызовов: GCC описывает
  SVE PCS как совместимый с обычным AAPCS64 и функциями с этим атрибутом.
- **Историческое расхождение:** [GCC commit `c600df9a`, 2019-10-29][gcc-sve]
  называет `P4–P11`, а [ранняя бета Arm, 2017-03-30, §5.1.4, с. 18][arm-sve-beta]
  уже указывает `P4–P15` (и `Z8–Z31`; в актуальном стандарте — `Z8–Z23`).
  Использовать актуальный AAPCS64; `P4–P11` из патча не считать исчерпывающим.
- Метки: `vendor-doc` (Arm AAPCS64 2026Q3, 2026-11-03; диапазоны
  `Z8–Z23`/`P4–P15`), `project-patch` (GCC, 2019-10-29; смещения и
  исторический диапазон).

## SVE/SVE2 — что важно для кода

- SVE vector length (VL) — **128–2048 бит, кратно 128**, определяется
  реализацией и известен только в рантайме. Код должен быть
  vector-length-agnostic (VLA): использовать `svcntb()`/`svcntw()` и
  predicate-регистры, а не хардкодить ширину.
- NEON — фиксированные 128 бит; SVE/SVE2 — масштабируемая ширина.
- **Apple M4:** [LLVM 19.1.0][llvm-apple] указывает `SME`/`SME2`, но явно
  отмечает, что ядро не поддерживает SVE; обычный SVE/SVE2 на M4 не доступен.
  `SME` и streaming SVE не означают поддержки обычного SVE/SVE2; не
  экстраполировать возможности M4 на «M4+». Для M1–M3 SVE также не указан
  в [возможностях LLVM][llvm-apple-features] и [алиасах M1–M3][llvm-apple-earlier];
  проверять возможности конкретной платформы и ОС. Метка: `project-patch`
  (LLVM 19.1.0, 2024-09-17).
- **Важно:** на Neoverse N2 (Azure Cobalt 100) и Graviton 4 (Neoverse V2)
  SVE2 реализован с **128-битными векторами** — той же шириной, что и NEON.
  Ценность SVE2 там не в ширине, а в новых инструкциях (`MATCH`, `BDEP/BEXT`
  — аналоги x86 BMI2 `PDEP/PEXT`, predicated operations, first-fault loads).
  Для Graviton 4 это подтверждает [документация AWS][aws-graviton]; для
  Azure Cobalt 100 значения приведены из присланного материала, отдельно
  не проверены. `BDEP/BEXT` требуют поддержки `SVE2-BitPerm`.
- Graviton 3 (Neoverse V1) — SVE без SVE2; Graviton 4 (Neoverse V2) —
  SVE2. Метка: `vendor-doc` ([AWS Graviton][aws-graviton]).
- Метки остальных архитектурных сведений: `vendor-doc` (Arm ARM, Arm IHI 0055B);
  `measured` для публичных замеров Lemire/simdjson на SVE2 `match` — атрибуция
  из присланного материала; точная публикация и стенд не проверены при добавлении.
  Перед использованием чисел в отчёте открыть источник или поставить
  `empirical-verify` (§13).

## Смешение VEX и legacy SSE

При переходе между VEX-кодированными AVX-инструкциями и legacy SSE
(не-VEX) на Intel возникает transition penalty. Вставлять `vzeroupper`
перед возвратом из AVX-функции, вызываемой из SSE-кода.

## Триггер аудита

Если код содержит любые из:
- `movaps`/`movdqa` с памятью,
- вызов внешней функции после изменения `%rsp`,
- AVX + SSE в одном модуле,
- обращение к красной зоне,
- NT-записи (`vmovntps`, `movnti`),
- SVE-инструкции (`sv*`) или predicate-регистры (`P0–P15`),

— открыть [checklists/asm_audit.md](../checklists/asm_audit.md) и пройти блок «КОРРЕКТНОСТЬ» полностью.

[aapcs64]: https://github.com/ARM-software/abi-aa/blob/2026Q3/aapcs64/aapcs64.rst#L931-L954
[gcc-sve]: https://github.com/gcc-mirror/gcc/commit/c600df9a4060da3c6121ff4d0b93f179eafd69d1
[arm-sve-beta]: https://github.com/ARM-software/abi-aa/blob/2026Q3/legacy-documents/aapcs64-sve/100986_0000/abi_sve_aapcs64_100986_0000_00_en.pdf
[llvm-apple]: https://github.com/llvm/llvm-project/blob/a4bf6cd7cfb1a1421ba92bca9d017b49936c55e4/llvm/lib/Target/AArch64/AArch64Processors.td#L898-L911
[llvm-apple-features]: https://github.com/llvm/llvm-project/blob/a4bf6cd7cfb1a1421ba92bca9d017b49936c55e4/llvm/lib/Target/AArch64/AArch64Processors.td#L865-L889
[llvm-apple-earlier]: https://github.com/llvm/llvm-project/blob/a4bf6cd7cfb1a1421ba92bca9d017b49936c55e4/llvm/lib/Target/AArch64/AArch64Processors.td#L1201-L1211
[aws-graviton]: https://github.com/aws/aws-graviton-getting-started/blob/40386a5d3aad596c7769028604dfd6fadf845ccb/README.md#L53-L66
