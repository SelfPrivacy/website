---
title: "Contributing"
linkTitle: "Contributing"
weight: 7
date: 2026-04-23
description: >
  SelfPrivacy welcomes contributions from people with different skills and interests.
---

SelfPrivacy is an open-source project focused on **digital autonomy, privacy, and user-controlled infrastructure**.

The project is built by a [small distributed team](https://selfprivacy.org/docs/about-us/team), and contributions from the community are essential for its growth.

## Ways to Contribute

You can help by contributing to:

- Code development
- Translations
- Documentation
- Testing and bug reports
- Community outreach

All contributions are valuable and help improve the project for users around the world.

## Code development

To contribute code you need an account on [our Forgejo instance](https://git.selfprivacy.org/). Registration is **manual** to prevent spam bots and avoid moderation overhead.

1. Join the contributor chat in Matrix `@dev:selfprivacy.org` or [Telegram](https://t.me/selfprivacy_dev)
2. Tell us what you would like to work on
3. A [team](https://selfprivacy.org/about-us/team) member will create an account for you
4. You will receive login credentials by email

[Guide for Contributors](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api/src/branch/master/CONTRIBUTING.md)
If you are unsure where to start, check the [open issues](https://git.selfprivacy.org/org/SelfPrivacy/issues) in the repositories.


### Technology stack designed for reliability and reproducibility

#### NixOS

SelfPrivacy servers run on [NixOS](https://nixos.org/).

NixOS allows us to describe infrastructure declaratively, which makes deployments reproducible and predictable. 
This approach simplifies maintenance and makes automated server configuration possible.

#### Flutter / Dart

The SelfPrivacy application is written in [Flutter](https://flutter.dev/), allowing us to maintain a single codebase across multiple platforms.

#### Material You

The interface follows [Material You](https://m3.material.io/) design principles to provide a modern and consistent user experience.

#### Forgejo

We host our code on [our own Forgejo instance](https://git.selfprivacy.org/). A Forgejo account is required not only for contributing code, but also for many other types of contributions.

With a Forgejo account you can:

- contribute code through pull requests
- report bugs and technical issues
- suggest new features
- propose changes to documentation
- submit edits to the website
- participate in technical discussions
- review other contributions
- comment on issues and pull requests

## Translations

Translations help make SelfPrivacy accessible to users around the world.

We use [**Weblate**](https://weblate.selfprivacy.org/projects/selfprivacy/selfprivacy-app/) to manage localization.

### New to Weblate?

[Weblate user documentation for translation contributors](https://docs.weblate.org/en/latest/user/basic.html) explains how to create suggestions, review translations, and work with translation components.

- translate interface strings
- improve existing translations
- review translations
- suggest terminology improvements

Even small corrections can significantly improve usability for speakers of your language.

## Documentation

Good [documentation](https://selfprivacy.org/docs/) makes SelfPrivacy accessible to more people.

- write tutorials
- improve guides
- fix grammar and clarity
- update outdated documentation
- explain technical concepts

Documentation is stored in [our website repository](https://git.selfprivacy.org/SelfPrivacy/selfprivacy.org) and updated through Forgejo pull requests.

## Testing and QA

Help us improve stability and detect problems early!

- test new releases
- report bugs
- reproduce reported issues
- suggest usability improvements

Bug reports can be submitted through the Forgejo issue tracker.

Clear steps to reproduce issues are extremely helpful.

## Community and Outreach

Open-source projects grow when people share them.

You can support SelfPrivacy by:

- writing articles or reviews
- posting about the project on social media
- sharing updates in the Fediverse
- creating tutorials or videos
- recommending SelfPrivacy to friends and communities

Even simple reposts help more people discover the project.

## Communication

SelfPrivacy is maintained by a [distributed team](http://selfprivacy.org/about-us/team).

Most communication happens through:

- project chats
- issue discussions
- pull requests

Code reviews are usually handled by core developers.

If you are unsure who should review your work, simply ask in the contributor chat.

## Using AI Tools

AI tools can be useful for brainstorming, exploring ideas, and creating early prototypes.
However, the SelfPrivacy project values **clarity, maintainability, and human understanding** of all contributions.

Use AI tools **responsibly and with care**. All submitted work must be:

- **fully reviewed by the contributor**
- **understood by the contributor**
- follow the project's existing architecture and coding standards
- **maintainable by human developeryours**

We occasionally receive contributions that contain large amounts of unreviewed AI-generated code or documentation. This often introduces unnecessary complexity, incorrect assumptions, or security risks. Unrefined AI-generated content will be ignored.

### Indicate AI use in commit messages, pull requests, or documentation when relevant

We support transparency around the use of generative AI tools in open-source development. Our approach is broadly aligned with the principles described in the [NLnet Foundation generative AI policy](https://nlnet.nl/foundation/policies/generativeAI/).

Our goal is not to discourage experimentation, but to ensure that the project remains **reliable, understandable, and maintainable for the long term**.

---

Thank You for your contributions!