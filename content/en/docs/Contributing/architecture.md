---
title: "Project architecture"
linkTitle: "Architecture"
weight: 5
date: 2022-01-09
draft: true
description: >
  How the project is organized and how it works
---

Yes, you could use kubernetes. But why when immutability is ensured by NixOS?

**User app:** [Flutter](https://flutter.dev/)/[Dart](https://dart.dev/) was chosen because of the speed and smoothness of the UI and cross-platform.

**Server side (backend):** [NixOS](https://nixos.org/) + [Python](https://www.python.org/). NixOS was chosen because of its reproducibility, python because of its versatility and popularity.