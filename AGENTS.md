# AGENTS.md — Deepal HU Translate 3.2.0

Гид для AI-агентов, работающих в этом репо. Язык общения и доков — **русский**.

## Что это

Русский перевод ГУ Deepal/Changan S05 (fw 3.2.0) через **RRO-оверлеи**: APK,
«накладывающие» русские строки поверх китайских. Прошивка не меняется —
перевод снимается в любой момент. Пайплайн: декомпиляция APK прошивки →
извлечение строк → перевод (LLM) → валидация → сборка RRO-APK → установка.

## Инварианты (не ломать)

- **`targets.txt` (корень) — ЕДИНЫЙ источник** списков целей. Скрипты и Go
  списков внутри себя не несут (Go читает CWD/`DEEPL_TARGETS`; go:embed нет).
  Бэкап-копия `go/internal/groups/targets.txt` удалена — не создавать заново.
- **Релиз = НОВЫЙ тег** `v3.2.0-<N>` (аннотированный). Переиспользование
  тега запрещено, force-push запрещён, старые релизы/теги не трогать.
  `build_release.sh` жёстко проверяет существование тега на origin.
- Состав релизного zip: `apks_rro_min/`, `apks_rro_static/`, `deepl`/
  `deepl.exe`, `shot`/`shot.exe`, `targets.txt`, `README.md` (копия
  `RELEASE_README.md`). **.bat в релиз не кладутся** (legacy, в репо остаются).
- Бинарники `deepl`/`deepl.exe`/`shot`/`shot.exe` **не в git** (`.gitignore`):
  собираются `bash build_go.sh`; `build_release.sh` кладёт их в zip с диска.
- «Оригинальная локаль» = **zh-CN** (пункт меню `[9]` / CLI `locale-restore`).
- Префиксы пакетов: динамические `com.android.vendor.translate.rro.<app>`,
  статические `com.deepal.translate.rro.<app>` (имя APK в нижнем регистре,
  underscore сохраняется). В доках и коде не путать.
- Набор: **100 приложений** — 91 ставится `adb install` (динамические),
  9 AOSP-target (EXCLUDE9) — только статикой (`/vendor/overlay`); для
  static-менеджера EXCLUDE9 автоматически входят в GROUP1.
  `NO_OVERLAY_APPS` (WT_ThemeResources*) — оверлей **не собирается вообще**
  (RRO на темы ломает OEM-переключатель тем; детально в MEMORY.md).

## Пайплайн и гейты валидации

Порядок (полное — `WORKFLOW.md`):
`decompile_apks.py` → `extract_cjk.py` → `improve_translations.py` (LLM,
пишет в `ru`) → `validate.py` → `generate_overlays{,_static}.py` →
`create_rro_{min,static}.py` → `validate.py` (финал, включает aapt2-dump APK).

- **`python3 validate.py` — ОБЯЗАТЕЛЕН** до/после любых правок переводов,
  оверлеев или APK. Чистый ожидаемый результат: **0 ошибок / 9 известных
  WARN** (8 aapt2-limit + 1 ru-width). Новый WARN или ошибка = регрессия.
- `extract_cjk.py` **ОБНУЛЯЕТ поле `ru`** — повторный прогон без перевода
  теряет переводы.
- Регенерируемые данные gitignore'дены (не коммитить): `decompiled/`,
  `extracted/`, `original_apks/`, `overlays*/`, `overlay_build*/`,
  `apks_rro_*/`, `database/`, `logs/`.

## Go-тулзы (deepl, shot)

- `go/` — deepl (менеджер RRO, обе схемы, меню + CLI); `logshot/` — shot
  (logcat-охота за runtime-фразами).
- **TDD**: любое изменение поведения Go = сначала красный тест
  (mock `adb.Client` в `go/internal/app/app_test.go`), потом реализация.
- `bash build_go.sh` = gofmt + `go vet` + `go test` + сборка linux+win.
  Все пакеты должны быть зелёные, gofmt — чистый.
- `manage*.bat` — legacy-менеджеры (не в релизе); логика parity с Go,
  проверяются wine (`wine cmd`).

## Релиз

`bash build_release.sh <N>`: git-чеки → входы (APK/бинарники на диске) →
staging+zip → новый тег `v3.2.0-<N>` → GitHub Release + upload.
GitHub-токен — `~/.git-credentials` (gh CLI нет, публикация через curl/API).
Перед релизом: дерево чистое, `validate.py` зелёный, бинарники пересобраны
(`build_go.sh`), APK актуальны на диске.

## Доки (что где канон)

- `README.md` — для владельца (короткая установка). `RELEASE_README.md` —
  в релизе как README.md.
- `docs/INSTALL.md` — канон установки/снятия/локали + «частые проблемы».
- `WORKFLOW.md` — пайплайн. `MEMORY.md` — live-якоря проекта (обновляется по
  мере работы; история — `CHANGELOG.md`).
- В доках не смешивать регистры/скрипты внутри слова (кириллица+латиница в
  одном слове = ошибка).

## Состояние живого ГУ (live-контекст, см. также MEMORY.md)

- ГУ пользователя: `adb root` работает (патченный adbd, `ro.build.type=user`),
  bootloader разлочен (`ro.boot.verifiedbootstate=orange`), host `adb remount`
  на их adb не работает.
- **`/vendor` = `/dev/block/dm-1` — dm-verity (AVB)**; `avbctl` на устройстве
  НЕТ (user-сборка). Отсюда `Cannot remount /vendor as read-write` при
  установке статики.
- План разблокировки (минимальный риск): патч поля `flags` в разделе
  `vbmeta` с root-шелла — 4 байта (u32 big-endian) на позиции
  `vbmeta_offset+120`, `|= 0x03` (HASHTREE_DISABLED | VERIFICATION_DISABLED —
  штатное состояние «fastboot --disable-verity --disable-verification»).
  Layout подтверждён по AOSP (external/avb): footer 64 Б / структура 36 Б,
  magic "AVBf" (право-выравнивается, vbmeta_offset u64 BE @ +48); заголовок
  256 Б, magic "AVB0", flags u32 BE @ 120.
  Процедура: Этап 1 — read-only разведка (slot, dev, footer, magic, offset,
  текущие flags) → сверка; Этап 2 — бэкап vbmeta на хост → dd 4 байта →
  read-back → sync → reboot. Откат: `fastboot flash vbmeta` со стоковым.
- Статика на живом ГУ ещё не установлена (первый live-кейс 3.2.0);
  динамические 91/100 — live-проверены. После разблокировки обновить
  verity-hint в `go/internal/app/stat.go` (`printVerityHint` — сейчас про
  avbctl, на этом ГУ его нет) и секции «Если adb remount не проходит»
  в `docs/INSTALL.md`/`RELEASE_README.md` на реальную процедуру.

## Не трогать

- Соседнее репо `/home/user/projects/deepal-HU-translate` (fw 3.1.2) —
  только для сравнения исторической логики (там статика реально стояла).
- Старые теги и GitHub-релизы.
- `translations/*.json` — править только через пайплайн
  (`improve_translations.py` / вручную + обязательный `validate.py`).
