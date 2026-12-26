# SynHub — Слова (расширенный словарь)

Пересобранная версия скрипта **SynHub** для Roblox-игры [Word Game / Слова](https://www.roblox.com/games/71106427459865) с намного более полным русским словарём.

Оригинальный код: [SyneXl/SynHub](https://github.com/SyneXl/SynHub) (автор — SyneX).

## Запуск

```luau
loadstring(game:HttpGet("https://raw.githubusercontent.com/14245-asdde/slova-synhub/main/loader.luau", false))()
```

Загрузчик сам определяет последний коммит ветки `main` (через GitHub API / Atom-ленту) и тянет файлы с него, поэтому обновления подхватываются без изменения лоадстринга.

## Что изменилось относительно оригинала

- **Словарь увеличен с 39 920 до 1 478 155 слов** (в ~37 раз).
- Словарь нормализован: только строчные буквы `а–я`, `ё` заменена на `е`, длина 2–24 символа, без дублей.
- Порядок слов: сначала исходный частотный список SynHub, затем остальные слова по частотности (Hingston 100k, LITC, Hagen, RNC, `freqrnc2011`), затем редкие словоформы (сначала короткие).
- `core.luau` адаптирован под большой словарь: вместо таблицы-объекта на каждое слово хранятся только строки, сгруппированные по первой букве, а общее количество подходящих слов считается по заранее посчитанным счётчикам. Это ускоряет загрузку и обновление интерфейса и снижает расход памяти.
- `loader.luau` переадресован на этот репозиторий; поддержка других игр из SynHub убрана.
- Игровая логика, интерфейс, драйвер ввода и настройки не менялись.

## Источники словаря

| Источник | Уникальных слов |
|---|---|
| Исходный `games/slova/words.txt` из SynHub | 39 896 |
| [danakt/russian-words](https://github.com/danakt/russian-words) (полный морфологический словарь) | 1 453 990 |
| [hingston/russian](https://github.com/hingston/russian) (100k частотных слов) | 87 094 |
| LITC word frequency list | 162 127 |
| Hagen frequency list | 31 217 |
| RNC frequency list (`freqrnc2011`) | 50 616 |
| **Объединение (уникальных)** | **1 478 155** |

## Структура

```
loader.luau
theme.luau
vendor/WindUI.luau
games/slova/main.luau
games/slova/core.luau
games/slova/config.luau
games/slova/driver.luau
games/slova/interface.luau
games/slova/scope.luau
games/slova/storage.luau
games/slova/words.txt
```
