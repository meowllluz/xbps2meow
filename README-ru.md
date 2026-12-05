# xbps2meow

Переводит **базу пакетов Void Linux** (`/var/db/xbps`) в формат
[meow](https://github.com/meowllluz/meowpm). Позволяет переехать с xbps на meow на уже
установленной системе, ничего не переставляя.

English: [README.md](README.md)

## Что делает

Читает `/var/db/xbps/pkgdb-0.38.plist` и на каждый установленный пакет пишет:

- `/var/db/meow/<pkg>.json` — имя, версия, архитектура, описание, `run_depends`,
  `provides`, `conflicts`, список файлов с sha256 и флаг `automatic-install`;
- `/var/db/meow/installed.list` — индекс `name|version|date|auto`.

Списки файлов берутся из соседних `.pkgname-files.plist`, путь лежит в ключе `file`
(нормализуется к `/usr/...` с ведущим слэшем). Пакеты, которые уже есть в
`installed.list` у meow, пропускаются — запускать дважды безопасно.

`automatic-install` уходит в `Auto`; всё, что ставили руками, остаётся `Auto=false`,
поэтому `meow remove -R` не вычистит системные пакеты вроде glibc или coreutils.

```
# xbps2meow
pkgdb: 214 packages
converted: 214, skipped: 0, failed: 0
```

## Как пользоваться

От root, на том Void, который переносим:

```sh
go build -o xbps2meow .
sudo ./xbps2meow

# теперь ставим сам meow, см. github.com/meowllluz/meowpm
sudo meow sync
sudo meow list | head

# и только после этого убираем xbps
sudo meow remove -y xbps
```

`meow list`, `meow info` и `meow upgrade -n` должны показывать то же, что показывал
xbps до переноса. Проверь до удаления xbps.

- аргументов и флагов нет: всегда `/var/db/xbps` → `/var/db/meow`;
- за пределы этих двух каталогов не лезет, скрипты пакетов не запускает — только
  метаинформация;
- старая база xbps остаётся на месте, откатиться можно, пока не удалил её сам.

## Сборка

```sh
git clone https://github.com/meowllluz/xbps2meow.git
cd xbps2meow
go build -o xbps2meow .
```

Go 1.27+, одна зависимость: `howett.net/plist`.

## О проекте

Проект одного человека. Большую часть кода пишет ИИ-агент по текстовому описанию
того, как всё должно работать. Публикуется как есть; issue приветствуются.

*by AI agent

GNU GPL v2 — [LICENSE](LICENSE).
