---
title: "Как помочь проекту?"
linkTitle: "Как помочь проекту"
date: 2023-03-13
weight: 6
description: >
    Вы можете помочь как с переводом на разные языки, так и своими знаниями программирования
---


## Поддержать финансово

- [Задонатить на LiberaPay](https://liberapay.com/SelfPrivacy.org)

Все донаты пойдут на развитие проекта и достойную оплату для [команды]({{< ref "team.md" >}}). Как и многие другие проекты с открытым исходным кодом, мы живём за счёт пожертвований.

Коммерческий путь накладывает свои ограничения:
- Ориентация на зарабатывание денег, а не на конфиденциальность;
- Готовность продаться мегакорпорации;
- Функциональность, диктуемая рынком, маркетингом, рекламными слоганами.

Чтобы мы могли этого избежать, помогите проекту — вносите пожертвования *регулярно*, хотя бы 100 рублей в месяц.

> С 2019 года я вкладываю в проект заметную часть семейного бюджета и времени. Потому что я уверен в необходимости SelfPrivacy.
>
> — *Кирилл Жолнай (основатель)*

## Помочь с кодом

Представьтесь в любом из наших чатов:
- [Telegram: @selfprivacy_dev](https://t.me/selfprivacy_dev)
- [Matrix: @dev:selfprivacy.org](https//matrix.to/#/%23dev:selfprivacy.org)

Мы не можем одобрить значительные изменения без согласования с основными разработчиками. Если вы хотите чтобы ваши изменения одобрили, сначала обсудите их в одном из чатов проекта.

### Фронтенд

- [Репозиторий приложения](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app)

Приложение написано на [Dart](https://dart.dev/) и[Flutter](https://flutter.dev/).

Начните с [задач, помеченных тегом "Contributions welcome"](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues?q=&type=all&state=open&labels=118).

Также вы можете помочь, [сообщив о багах](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/new?template=.gitea%2fISSUE_TEMPLATE%2fbug.yaml) или [предложив свою идею](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/new?template=.gitea%2fISSUE_TEMPLATE%2ffeature.yaml).


### Бекенд

Серверная часть SelfPrivacy использует дистрибутив [NixOS](https://nixos.org/) и программу-демон [SelfPrivacy API](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api), написанную на [Python](https://www.python.org/). Демон обеспечивает связь между вашим сервером и приложением SelfPrivacy.

- [SelfPrivacy API Contributing Guide](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api/src/branch/master/CONTRIBUTING.md)

Также вы можете улучшить другие наши NixOS компоненты:
- [NixOS config](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-config)
- [NixOS infect](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-infect)

## Переводить приложение

Вы можете помочь перевести проект на ваш родной язык или улучшить существующий перевод.

Для этого создайте аккаунт на [нашем инстансе Weblate](https://weblate.selfprivacy.org/projects/selfprivacy/selfprivacy-app/).


## Помочь улучшить сайт

- [Репозиторий сайта](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org)

Сайт написан на статическом генераторе сайтов [Hugo](https://gohugo.io/) и использует изменённую [тему Docsy](https://docsy.dev/).

Вы можете улучшить [документацию](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/src/branch/master/content/en/docs) на Markdown.

Также вы можете помочь исправить [существующие проблемы](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/issues) или [сообщить о новых](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/issues/new).