# Курсы валют

**Официальный плагин [YaJarvis](https://github.com/newfpv/YaJarvis)** · Lua · v1.1.0

Курс ЦБ РФ или Нацбанка Беларуси и пересчёт суммы — голосом, без открытия приложений.

[![release](https://img.shields.io/github/v/release/newfpv/yajarvis-plugin-currency?color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-currency/releases/latest)
[![build](https://img.shields.io/github/actions/workflow/status/newfpv/yajarvis-plugin-currency/release.yml?label=build&color=23232e&labelColor=14141b&style=flat-square)](https://github.com/newfpv/yajarvis-plugin-currency/actions)
[![license](https://img.shields.io/badge/license-MIT-23232e?color=23232e&labelColor=14141b&style=flat-square)](LICENSE)

## Что умеет

- Официальный курс любой валюты к рублю: ЦБ РФ или НБ РБ.
- Пересчёт суммы: «сколько 100 евро».
- Быстрые фразы «курс доллара», «какой курс евро», «сколько стоит юань» работают без нейросети.
- Ассистент сам берёт курс, когда он нужен в разговоре.

## Примеры

| Скажите | Что будет |
|---|---|
| «Джарвис, курс доллара» | Официальный курс на сегодня |
| «Сколько 100 евро?» | Сумма в рублях по курсу |
| «Сколько стоит юань?» | Курс к рублю |

## Установка

1. Откройте панель колонки с YaJarvis.
2. **Плагины → Каталог → Курсы валют → Установить.**

Колонка скачает архив из [последнего релиза](https://github.com/newfpv/yajarvis-plugin-currency/releases/latest), сверит `SHA256SUMS` и дальше будет обновлять плагин сама.

## Настройки

| Настройка | Что делает | По умолчанию |
|---|---|---|
| Чей курс | — | ЦБ РФ |

## Доступ

- Права: `tools` — инструменты для ИИ, `commands` — быстрые фразы без ИИ, `network` — доступ в интернет, `storage` — своё хранилище.
- Сеть только к: `api.nbrb.by`, `www.cbr-xml-daily.ru`.

## Как устроен

```
plugin.json      манифест: id, версия, права, настройки
main.lua         код плагина (Lua 5.4)
.github/         сборка и релиз по тегу
```

## Разработка

```sh
luac -p main.lua   # проверить синтаксис (Lua 5.4)
```

**Выпуск версии.** Поднимите `version` в `plugin.json` и отправьте тег:

```sh
git tag v1.2.3 && git push origin v1.2.3
```

GitHub Actions соберёт архив и `SHA256SUMS` и опубликует релиз. Версию в каталоге обновите в
[`plugins/index.json`](https://github.com/newfpv/YaJarvis/blob/main/plugins/index.json) ядра.

Свой плагин можно начать с этого репозитория — как писать плагины, рассказано в [PLUGIN-AGENT.md](https://github.com/newfpv/YaJarvis/blob/main/docs/PLUGIN-AGENT.md).

## Лицензия

MIT
