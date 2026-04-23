---
title: "Contributing to SelfPrivacy"
linkTitle: "Contributing"
weight: 7
date: 2026-04-23
description: >
  You do not need to be a developer to help the project. 
  There are many ways to contribute.
---

SelfPrivacy is an open-source project focused on **digital autonomy, privacy, and user-controlled infrastructure**.

We believe the internet should not require users to trust centralized platforms with their data. Instead, people should be able to run and control their own services.

The project is built by a [small distributed team](https://selfprivacy.org/docs/about-us/team), and contributions from the community are essential for its growth.

## Ways to Contribute

SelfPrivacy welcomes contributions from people with different skills and interests.

You can help by contributing to:

- Code development
- Translations
- Documentation
- Testing and bug reports
- Community outreach

All contributions are valuable and help improve the project for users around the world.

## Technologies We Use

SelfPrivacy uses a small but carefully chosen technology stack designed for reliability and reproducibility.

### NixOS

SelfPrivacy servers run on [NixOS](https://nixos.org/).

NixOS allows us to describe infrastructure declaratively, which makes deployments reproducible and predictable. 
This approach simplifies maintenance and makes automated server configuration possible.

### Flutter

The SelfPrivacy application is written in [Flutter](https://flutter.dev/), allowing us to maintain a single codebase across multiple platforms.

### Material You

The interface follows [Material You](https://m3.material.io/) design principles to provide a modern and consistent user experience.

### Forgejo

We host our code on our own [Forgejo](https://forgejo.org/) instance. A Forgejo account is required not only for contributing code, but also for many other types of contributions.

With a Forgejo account you can:

- contribute code through pull requests
- report bugs and technical issues
- suggest new features
- propose changes to documentation
- submit edits to the website
- participate in technical discussions
- review other contributions
- comment on issues and pull requests

## How to Start Contributing Code

To contribute code you need an account on [our Forgejo instance](https://git.selfprivacy.org/). Registration is **manual** to prevent spam bots and avoid moderation overhead.

1. Join the contributor chat in Matrix `@dev:selfprivacy.org` or [Telegram](https://t.me/selfprivacy_dev)
2. Tell us what you would like to work on
3. A [team](https://selfprivacy.org/about-us/team) member will create an account for you
4. You will receive login credentials by email

[Guide for Contributors](https://git.selfprivacy.org/SelfPrivacy/selfprivacy-rest-api/src/branch/master/CONTRIBUTING.md)

After that you can:

- fork [repositories](https://git.selfprivacy.org/explore/repos)
- open pull requests
- submit issues
- propose documentation changes
- participate in discussions

If you are unsure where to start, check the [open issues](https://git.selfprivacy.org/issues) in the repositories.

## How to Start Contributing Translations

Translations help make SelfPrivacy accessible to users around the world.

We use [**Weblate**](https://weblate.selfprivacy.org/projects/selfprivacy/selfprivacy-app/) to manage localization.

### New to Weblate?

If you are new to the platform, the guide [Weblate user documentation for translation contributors](https://docs.weblate.org/en/latest/user/basic.html) explains how to create suggestions, review translations, and work with translation components.

You can contribute by:

- translating interface strings
- improving existing translations
- reviewing translations
- suggesting terminology improvements

Even small corrections can significantly improve usability for speakers of your language.

## How to Start Contributing Documentation

Good [documentation](https://selfprivacy.org/docs/theory/) makes SelfPrivacy accessible to more people.

You can help by:

- writing tutorials
- improving guides
- fixing grammar and clarity
- updating outdated documentation
- explaining technical concepts

Documentation is stored in our repositories and updated through Forgejo pull requests.

## How to Start Contributing Testing and QA

Testing helps us improve stability and detect problems early.

You can contribute by:

- testing new releases
- reporting bugs
- reproducing reported issues
- suggesting usability improvements

Bug reports can be submitted through the Forgejo issue tracker.

Clear steps to reproduce issues are extremely helpful.

## How to Start Contributing to Community and Outreach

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

We occasionally receive contributions that contain large amounts of unreviewed AI-generated code or documentation. This often introduces unnecessary complexity, incorrect assumptions, or security risks.

For this reason, we ask contributors to use AI tools **responsibly and with care**.

### Acceptable Uses

AI tools may be used for:

- exploring ideas and possible approaches
- prototyping concepts
- improving wording or explanations
- drafting documentation that will later be reviewed and edited

### Requirements for Contributions

All submitted work must:

- be **fully reviewed by the contributor**
- be **understood by the contributor**
- follow the project's existing architecture and coding standards
- be **maintainable by human developers**

Contributors should avoid submitting large blocks of AI-generated content without careful review and refinement.

### Transparency

We support transparency around the use of generative AI tools in open-source development. Our approach is broadly aligned with the principles described in the [NLnet Foundation generative AI policy](https://nlnet.nl/foundation/policies/generativeAI/).

When AI tools are used in a contribution, contributors are encouraged to clearly indicate this in commit messages, pull requests, or documentation when relevant.

Our goal is not to discourage experimentation, but to ensure that the project remains **reliable, understandable, and maintainable for the long term**.

## Thank You

SelfPrivacy exists thanks to the work of contributors around the world. By contributing you help build tools that give people **control over their own digital infrastructure**.