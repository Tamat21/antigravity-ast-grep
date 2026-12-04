# antigravity-ast-grep

**Русский** | [English](./README.en.md)

[![Google Antigravity](https://img.shields.io/badge/Google%20Antigravity-Skill%20%26%20Plugin-4285F4?style=flat-square)](https://github.com/Tamat21/antigravity-ast-grep)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](./LICENSE)
[![CI](https://github.com/Tamat21/antigravity-ast-grep/actions/workflows/ci.yml/badge.svg)](https://github.com/Tamat21/antigravity-ast-grep/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Tamat21/antigravity-ast-grep?style=flat-square)](https://github.com/Tamat21/antigravity-ast-grep/releases/latest)
[![CLI](https://img.shields.io/badge/ast--grep%20CLI-%3E%3D%200.51-0ea5e9?style=flat-square)](https://ast-grep.github.io/)
[![Экономия токенов](https://img.shields.io/badge/7%20%D0%B4%D0%BD%D0%B5%D0%B9--8--15M%20%D0%BA%D1%8D%D1%88%D0%B0%20%7C%2016--30%20%D0%BC%D0%B8%D0%BD-1A7F37?style=flat-square)](#реальные-показатели-экономии)

Плагин и объединённый CLI-скилл `ast-grep` для экономии токенов и времени при работе с кодом в Google Antigravity. Собирает в один компактный навык все три режима Tree-sitter `ast-grep` (`outline`, `run` и `scan`), без постоянной загрузки MCP-схем и с готовым экранированием под Windows PowerShell.

## Зачем нужен скилл

Когда агент разбирает незнакомый репозиторий или переносит API на десятках файлов, контекст и время уходят на три типовые потери: чтение файлов целиком без карты символов, ложные совпадения `rg` в комментариях и строках, а также генерацию длинных ручных диффов на однотипных заменах.

`antigravity-ast-grep` закрывает все три сценария через локальный CLI без постоянного налога на MCP:

1. **Двухшаговое чтение (`ast-grep outline`)**. Сначала агент получает карту экспортов, импортов, классов и номеров строк по всей папке или крупному файлу, а потом открывает только нужные строки через `read_file`. Работает на настоящем Tree-sitter AST, включая C, C++, CUDA, C#, Kotlin, Swift, PHP и Ruby.
2. **Структурный поиск и пакетные правки (`ast-grep run`)**. Поиск по синтаксическим шаблонам отсекает комментарии и строки, а связка `--rewrite` (сначала dry-run, затем `--update-all`) переписывает десятки файлов за один запуск вместо генерации длинных диффов моделью.
3. **Сложные правила по требованию (`ast-grep scan`)**. Составные YAML-правила с `has`, `inside`, `not` и `stopBy: end` вынесены в отдельный справочник `references/rule_reference.md`, который читается только при необходимости.
4. **Безопасный синтаксис для Windows PowerShell**. Вместо сломанного в `pwsh` экранирования `"\$VAR"` используются одинарные кавычки `'...'` и блочный YAML внутри Here-String `@' ... '@`.

## Реальные показатели экономии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/savings-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/savings-light.svg">
  <img alt="График экономии токенов и времени antigravity-ast-grep для Google Antigravity (token-saving skill)" src="./assets/savings-dark.svg" width="100%">
</picture>

Оценка выполнена по реальным логам работы за 7 дней (`74` основные сессии, `2 780` ходов, `335` чтений кода, `139` повторных перечитываний, `200` правок в `.rs`, `.ts`, `.tsx`, `.py`, `.cpp`, `.h`, `.cu`, `.cs`). Заметный выигрыш пришёлся на `17` кодовых сессий с разведкой больших директорий и многофайловыми правками.

| Сценарий | Типовая экономия токенов | Ускорение |
| :--- | :--- | :--- |
| Разведка незнакомой папки (`outline --items exports` вместо чтения целиком) | `−70–85%` входных токенов | `3–5×` быстрее (`−20–45 с`) |
| Структурный поиск (`run` / `scan` без мусора в комментариях и строках) | `−75–90%` токенов поиска | `3–4×` быстрее (`−15–35 с`) |
| Массовый рефакторинг API (`--rewrite` на 20–50 файлах вместо ручных диффов) | `−85–95%` (главным образом выходных) | `6–12×` быстрее (`−1–3.5 мин`) |
| Крупные файлы на C/C++/CUDA/C#/Kotlin/Swift/PHP (`outline --view expanded`) | `−65–80%` входных токенов | `3–4×` быстрее (`−15–35 с`) |
| **Сводка за 7 реальных дней (17 целевых сессий из 74)** | **`~8–15M` кэша, `~1.6–2.8M` входных, `~120–220k` выходных** | **`~16–30 мин` (`−35–60` ходов)** |

Описание одного объединённого навыка занимает `341` символ (`~0.2M` кэш-токенов за неделю) — против `~1.5–2.5k` токенов на каждый ход у постоянного MCP-сервера. На мелких задачах (1–2 файла или текстовый поиск) навык не мешает и уступает `rg` и `read_file`.

## Структура репозитория

```text
antigravity-ast-grep/
├── plugin.json                              # Манифест плагина Antigravity
├── LICENSE                                  # Лицензия MIT (с указанием upstream)
├── README.md                                # Документация и инструкция по установке (RU)
├── README.en.md                             # Документация на английском (EN)
├── CHANGELOG.md                             # История версий
├── assets/
│   ├── savings-dark.svg                     # График экономии для тёмной темы GitHub
│   └── savings-light.svg                    # График экономии для светлой темы GitHub
├── rules/
│   └── AGENTS.md                            # Компактное правило маршрутизации (5 строк)
└── skills/
    └── ast-grep/
        ├── SKILL.md                         # Объединённый навык: outline + run + scan
        └── references/
            └── rule_reference.md            # Справочник YAML-правил и метапеременных
```

## Требования и установка

Сначала установите локальный CLI `ast-grep` версии `>= 0.51` (в этой ветке появилась подкоманда `outline`):

```powershell
# Любым удобным способом
npm install -g @ast-grep/cli
# или winget install ast-grep.ast-grep
# или cargo install ast-grep

ast-grep --version
```

### Способ 1: глобальный плагин (правило + навык)

Подключает короткое правило маршрутизации `rules/AGENTS.md` и навык `ast-grep` во всех проектах.

Windows (PowerShell):

```powershell
$pluginsDir = Join-Path $HOME ".gemini\config\plugins"
New-Item -ItemType Directory -Force -Path $pluginsDir | Out-Null
git clone https://github.com/Tamat21/antigravity-ast-grep.git (Join-Path $pluginsDir "ast-grep")
```

macOS и Linux:

```bash
mkdir -p ~/.gemini/config/plugins
git clone https://github.com/Tamat21/antigravity-ast-grep.git ~/.gemini/config/plugins/ast-grep
```

### Способ 2: только навык (минимум токенов в базовом промпте)

Если постоянное правило в системном промпте не нужно и вы хотите подключать `ast-grep` только по требованию, скопируйте папку `skills/ast-grep`:

Windows (PowerShell):

```powershell
git clone --depth 1 https://github.com/Tamat21/antigravity-ast-grep.git "$env:TEMP\agy-ast-grep"
Copy-Item -Recurse -Force "$env:TEMP\agy-ast-grep\skills\ast-grep" "$HOME\.gemini\config\skills\ast-grep"
Remove-Item -Recurse -Force "$env:TEMP\agy-ast-grep"
```

macOS и Linux:

```bash
tmp_dir=$(mktemp -d)
git clone --depth 1 https://github.com/Tamat21/antigravity-ast-grep.git "$tmp_dir"
mkdir -p ~/.gemini/config/skills
cp -R "$tmp_dir/skills/ast-grep" ~/.gemini/config/skills/ast-grep
rm -rf "$tmp_dir"
```

Для одного проекта можно положить плагин в `.agents/plugins/ast-grep` или навык в `.agents/skills/ast-grep`.

## Проверка, обновление и удаление

Откройте новую сессию в Antigravity и проверьте список на странице `Customizations`: появится плагин или навык `ast-grep`. Быстрая проверка CLI в PowerShell:

```powershell
ast-grep outline src/ --items exports
'const x = oldApi(1, 2);' | ast-grep run -p 'oldApi($A, $B)' -r 'newApi({ first: $A, second: $B })' -l ts --stdin
```

Обновление плагина:

```bash
cd ~/.gemini/config/plugins/ast-grep
git pull
```

Чтобы отключить без удаления файлов, выключите `ast-grep` в `Customizations`. Для полного удаления удалите папку `plugins/ast-grep` (или `skills/ast-grep`).

## Серия скиллов экономии токенов для Google Antigravity

| Репозиторий | Задача | Подтверждённый эффект |
| :--- | :--- | :--- |
| [antigravity-codemode](https://github.com/Tamat21/antigravity-codemode) | QuickJS WASM REPL и ленивый MCP-шлюз | `−24.9%` ходов, `−12.6%` квоты, `~2.7–4.1 ч` за 10 дней |
| [antigravity-lean-coding](https://github.com/Tamat21/antigravity-lean-coding) | Минимальные полные правки без лишних чтений | `−18.6%` стоимости, `−20.5%` времени, `−32.7%` кода и тестов |
| [antigravity-read-guard-lite](https://github.com/Tamat21/antigravity-read-guard-lite) | Тихий `PreToolUse`-хук на `read_file` и правила контекста | `−5–8%` квоты и `~1–1.5 ч` авто (`−10–15%` с `/compact`) |
| [antigravity-ast-grep](https://github.com/Tamat21/antigravity-ast-grep) | Tree-sitter `outline`, AST-поиск и пакетные codemod без MCP | `−35–60` ходов, `~8–15M` кэша и `~16–30 мин` за 7 дней |
| [antigravity-lean-review](https://github.com/Tamat21/antigravity-lean-review) | On-demand ревью diff, аудит репо (поломки вне diff) и учёт `shortcut:` | `100%` багов вне diff (vs `78%`), `~5–15 мин/нед`, 0 правил в `AGENTS.md` |
| [antigravity-cache-shield](https://github.com/Tamat21/antigravity-cache-shield) | Защита Prompt Cache: Plan Mode `>=80K`, картинки `>=150K`, баннер TTL | `−5.4–7.6%` квоты авто (до `−10.1%` с TTL-подсказками) |
| [antigravity-token-audit](https://github.com/Tamat21/antigravity-token-audit) | On-demand профайлер сессий, MCP-диета и замер «до / после» | Read-only аудит за 2 с, `0` правил в `AGENTS.md`, `0` хуков |

Для заметного эффекта лучше поставить серию целиком: `antigravity-codemode` схлопывает многошаговые цепочки, `antigravity-lean-coding` режет лишнюю генерацию и переделки, `antigravity-read-guard-lite` защищает контекст от гигантских файлов, `antigravity-ast-grep` заменяет слепое чтение папок и массовые диффы локальным Tree-sitter CLI, а `antigravity-lean-review` подключается по запросу для жёсткого ревью и аудита.

## Частые вопросы (FAQ)

**Почему CLI-навык, а не `ast-grep` MCP-сервер?**
MCP-сервер добавляет описания своих инструментов в системный промпт на каждом ходе, даже когда вы не трогаете код. Объединённый CLI-навык стоит одно короткое описание (`341` символ), а справочник `rule_reference.md` читается только при написании сложных правил `scan`.

**Заменяет ли `ast-grep` обычный поиск `rg` или проверку типов?**
Нет. `ast-grep` работает по синтаксическому дереву одного файла: он не выводит типы и не ходит по цепочкам реэкспортов. Обычный текст и логи быстрее искать через `rg`, а после каждого `--rewrite` нужно прогонять тайпчекер и тесты проекта.

**Почему в примерах везде `ast-grep`, а не короткий `sg`?**
На части систем имя `sg` занято сторонними утилитами или алиасами оболочки. Вызов полного имени `ast-grep` работает предсказуемо на Windows, macOS и Linux.

## Благодарности и лицензия

Адаптировано на основе [ast-grep/agent-skill](https://github.com/ast-grep/agent-skill) (MIT © Herrington Darkholme) и [Chasen-Liao/Chasen-Skills](https://github.com/Chasen-Liao/Chasen-Skills) (MIT) с объединением `outline`, `run` и `scan` в один навык под Google Antigravity.

Проект распространяется под лицензией [MIT](LICENSE).
