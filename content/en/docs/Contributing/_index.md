---
title: "How to contribute"
linkTitle: "Contributing"
date: 2023-03-13
weight: 7
description: >
    You can help us with translations and programming
---

## Donate!

- [Support us on LiberaPay](https://liberapay.com/SelfPrivacy.org)

All donations will go to the development of the project and a decent pay for the [team]({{< ref "team.md" >}}). We, like many other open source projects, live off donations.

Going commercial would impose several limitations:

- Focus on making money, not privacy
- Willingness to sell out to a mega-corporation
- Functionality dictated by market, marketing, buzzwords

To help us avoid these limitations, consider making a *regular* donation. At least $1 a month.

> As of 2019, I'm investing a noticeable chunk of my family budget and time into the project. Because I am confident in the necessity of SelfPrivacy.
>
> — *Kirill Zholnay (Founder)*


## Help us with code

Say hello in any of our chats:
- [Telegram: @selfprivacy_dev](https://t.me/selfprivacy_dev)
- [Matrix: @dev:selfprivacy.org](https/matrix.to/#/%23dev:selfprivacy.org)

We cannot approve major changes without the approval of the core developers. If you want to get approval, please discuss the proposed changes in one of the project chats first.


### Frontend

- [App repository](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app)

The app is made using [Dart](https://dart.dev/) and [Flutter](https://flutter.dev/).

You can start by helping us close [issues which are marked with the "Contributions welcome" tag](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues?q=&type=all&state=open&labels=118).

You can also help by [reporting a bug](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/new?template=.gitea%2fISSUE_TEMPLATE%2fbug.yaml) or [requesting a new feature](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org.app/issues/new?template=.gitea%2fISSUE_TEMPLATE%2ffeature.yaml).


### Backend

The server side of SelfPrivacy uses the [NixOS](https://nixos.org/) distribution, and a daemon program written in [Python](https://www.python.org/) called [SelfPrivacy API](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api). The daemon works to provide a link between your server and SelfPrivacy app.

- [SelfPrivacy API Contributing Guide](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api/src/branch/master/CONTRIBUTING.md)

You can also improve other components:
- [NixOS config](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-config)
- [NixOS infect](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-nixos-infect)


## Translate the app

You can help us translate the project into your native language or improve existing translations.

Make an account on [our own Weblate instance](https://weblate.selfprivacy.org/projects/selfprivacy/selfprivacy-app/) to collaborate.


## Improve this website

- [Website repository](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org)

This website is statically generated using [Hugo](https://gohugo.io/) and uses a customised version of the [Docsy theme](https://docsy.dev/).

You can help us improve the [content of documentation pages](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/src/branch/master/content/en/docs) written in Markdown.

You can also help by fixing [existing issues](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/issues) or [reporting new ones](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org/issues/new).